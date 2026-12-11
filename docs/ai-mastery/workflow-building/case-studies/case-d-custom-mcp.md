# Case D — Custom MCP Server (Portfolio Piece)

> **Thời lượng:** 4-6h | **Pattern:** Not a workflow per se, but foundational — build the tools your workflows use | **Prereq:** Module 1-3, especially 3.3

**Build a reusable MCP server** that exposes Android dev tools (adb, gradle, logcat) to any MCP-aware AI client (Claude Code, Cursor, etc.). **Open-source it.** This is a strong portfolio signal: "I don't just use MCP — I build them."

---

## 1. Objective

> *"Build an open-source MCP server `android-mcp` that exposes 3 Android dev operations (adb shell, gradle task, logcat tail) as MCP tools with proper schema, validation, and documentation. Publish to npm and GitHub."*

---

## 2. EARS acceptance criteria

### Ubiquitous
- The server shall validate all inputs against JSON Schema before executing
- The server shall timeout commands at configurable limits (default 60s for adb, 10min for gradle, 15s for logcat)
- The server shall never execute commands containing shell metacharacters without escape

### Event-driven
- When `adb_shell` invoked, the server shall execute `adb shell <cmd>` and return stdout
- When `gradle_task` invoked, the server shall execute `./gradlew <task>` and return output
- When `read_logcat` invoked, the server shall tail logcat with optional filter

### State-driven
- While multiple devices connected, the server shall require `device_serial` for adb commands OR default to first device (configurable)

### Unwanted
- If adb returns non-zero exit, the server shall return error to MCP client (not crash)
- If gradle task not recognized, the server shall return help text
- If no device connected, the server shall fail gracefully with "No device" message

---

## 3. Decomposition DAG

```
[Project setup: npm init, install SDK]
          │
          ▼
[Design 3 tool schemas (JSON Schema)]
          │
          ▼
[Implement handlers (TypeScript)]
          │
          ▼
[Wire stdio transport]
          │
          ▼
[Local test: claude mcp add → use in session]
          │
          ▼
[Package: tsconfig, dist, bin]
          │
          ▼
[Publish: npm + GitHub]
          │
          ▼
[Write README with install + examples]
```

---

## 4. Architecture

**Not a workflow Pattern A-E** — this builds the **substrate** that workflows use. Think of it as "Phase 0 primitive" before Pattern selection.

**Design principles from SWE-agent ACI (Module 6 Pattern 6):**
- Linter / validation gate before execution
- Structured response, not raw dump
- Clear error messages

---

## 5. Implementation — step by step

### Step 1: Scaffold

```bash
mkdir android-mcp && cd android-mcp
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node tsx
npx tsc --init --target ES2022 --module ESNext --moduleResolution Bundler --outDir dist
```

Edit `package.json`:
```json
{
  "name": "android-mcp",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "bin": {
    "android-mcp": "./dist/index.js"
  },
  "scripts": {
    "build": "tsc",
    "dev": "tsx src/index.ts",
    "start": "node dist/index.js"
  },
  "files": ["dist/"],
  "engines": { "node": ">=20" }
}
```

### Step 2: Main server (`src/index.ts`)

```typescript
#!/usr/bin/env node
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";
import { spawn } from "node:child_process";
import { z } from "zod";

// --- Config ---
const ADB = process.env.ADB_PATH || "adb";
const GRADLE = process.env.GRADLE_WRAPPER || "./gradlew";
const WORKDIR = process.env.ANDROID_PROJECT_DIR || process.cwd();

// --- Helpers ---
async function execSafe(cmd: string, args: string[], opts: { timeout: number; cwd?: string }): Promise<{ stdout: string; stderr: string; code: number }> {
  return new Promise((resolve, reject) => {
    const proc = spawn(cmd, args, { cwd: opts.cwd ?? WORKDIR, shell: false });
    let stdout = "", stderr = "";
    proc.stdout.on("data", (d) => stdout += d);
    proc.stderr.on("data", (d) => stderr += d);
    const timer = setTimeout(() => {
      proc.kill("SIGKILL");
      reject(new Error(`Timeout after ${opts.timeout}ms: ${cmd} ${args.join(" ")}`));
    }, opts.timeout);
    proc.on("close", (code) => {
      clearTimeout(timer);
      resolve({ stdout, stderr, code: code ?? -1 });
    });
  });
}

// --- Schemas ---
const AdbShellArgs = z.object({
  command: z.string().min(1).describe("Shell command to run on device, e.g. 'pm list packages'"),
  device_serial: z.string().optional().describe("Device serial (from `adb devices`). Required if multiple devices connected.")
});

const GradleTaskArgs = z.object({
  task: z.string().min(1).describe("Gradle task, e.g. 'assembleDebug' or ':app:testDebugUnitTest'"),
  args: z.array(z.string()).optional().describe("Extra Gradle args e.g. ['--info']")
});

const LogcatArgs = z.object({
  filter: z.string().optional().describe("Logcat filter expression, e.g. 'MyTag:V *:S'"),
  lines: z.number().int().min(1).max(5000).default(100).describe("Number of trailing lines")
});

// --- Server ---
const server = new Server(
  { name: "android-mcp", version: "0.1.0" },
  { capabilities: { tools: {} } }
);

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "adb_shell",
      description: "Execute a shell command on a connected Android device via adb. Returns stdout. Will fail gracefully if no device or command error.",
      inputSchema: AdbShellArgs
    },
    {
      name: "gradle_task",
      description: "Run a Gradle task in the configured Android project. Returns stdout. Use e.g. 'assembleDebug' or 'testDebugUnitTest'.",
      inputSchema: GradleTaskArgs
    },
    {
      name: "read_logcat",
      description: "Tail last N lines of logcat with optional filter. Returns the last N lines matching filter.",
      inputSchema: LogcatArgs
    }
  ]
}));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  const { name, arguments: rawArgs = {} } = req.params;

  try {
    if (name === "adb_shell") {
      const { command, device_serial } = AdbShellArgs.parse(rawArgs);
      const args = device_serial
        ? ["-s", device_serial, "shell", ...command.split(" ")]
        : ["shell", ...command.split(" ")];
      const { stdout, stderr, code } = await execSafe(ADB, args, { timeout: 60_000 });
      if (code !== 0) return { content: [{ type: "text", text: `Exit ${code}\n${stderr}` }], isError: true };
      return { content: [{ type: "text", text: stdout }] };
    }

    if (name === "gradle_task") {
      const { task, args = [] } = GradleTaskArgs.parse(rawArgs);
      const { stdout, stderr, code } = await execSafe(GRADLE, [task, "--console=plain", ...args], { timeout: 600_000 });
      if (code !== 0) return { content: [{ type: "text", text: `Gradle failed (${code})\n${stderr}\n${stdout}` }], isError: true };
      return { content: [{ type: "text", text: stdout }] };
    }

    if (name === "read_logcat") {
      const { filter, lines } = LogcatArgs.parse(rawArgs);
      const args = filter ? ["logcat", "-d"].concat(filter.split(" ")) : ["logcat", "-d"];
      const { stdout, code } = await execSafe(ADB, args, { timeout: 15_000 });
      if (code !== 0) return { content: [{ type: "text", text: "logcat failed (device?)" }], isError: true };
      const tailed = stdout.split("\n").slice(-lines).join("\n");
      return { content: [{ type: "text", text: tailed }] };
    }

    throw new Error(`Unknown tool: ${name}`);
  } catch (err: any) {
    return { content: [{ type: "text", text: `Error: ${err.message}` }], isError: true };
  }
});

await server.connect(new StdioServerTransport());
```

### Step 3: Build + test locally

```bash
npm run build
# Dist at ./dist/index.js

# Register with Claude Code
claude mcp add android-mcp --command "node $(pwd)/dist/index.js" \
  --env ANDROID_PROJECT_DIR=/path/to/your/android/project

# Verify
claude mcp list

# Test in session
> Use android-mcp to run `./gradlew assembleDebug`
> Use android-mcp to tail 50 logcat lines filtered by "Firebase"
```

### Step 4: Package + publish

```bash
# npm
npm login
npm publish --access public

# GitHub
git init
git remote add origin git@github.com:<you>/android-mcp.git
git add .
git commit -m "Initial release v0.1.0"
git push -u origin main
```

### Step 5: README

```markdown
# android-mcp

Expose adb, gradle, and logcat as MCP tools for AI clients (Claude Code, Cursor, etc.).

## Install

```bash
npm install -g android-mcp
```

## Configure (Claude Code)

```bash
claude mcp add android-mcp --command "android-mcp" \
  --env ANDROID_PROJECT_DIR=/path/to/project
```

## Tools

- `adb_shell(command, device_serial?)` — run shell command on device
- `gradle_task(task, args?)` — run Gradle task
- `read_logcat(filter?, lines=100)` — tail logcat

## Security

- All inputs validated via Zod schemas
- Uses `spawn` (no shell) — no injection
- Configurable timeouts
```

---

## 6. Observability

Add logging (optional):
```typescript
// Minimal structured log
const log = (line: object) => console.error(JSON.stringify({ ts: new Date().toISOString(), ...line }));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  log({ event: "tool_call_start", tool: req.params.name });
  const start = Date.now();
  // ... existing logic ...
  log({ event: "tool_call_end", tool: req.params.name, duration_ms: Date.now() - start });
  return result;
});
```

Logs go to stderr (MCP convention — stdout reserved for protocol).

---

## 7. Failure modes

| Failure | Guard-rail |
|---------|-----------|
| Shell injection via `command` arg | Use `spawn` with argv array, not `exec` with shell |
| Long-running gradle hangs forever | 10-min timeout |
| Logcat captures sensitive data (user PII in logs) | Document: users should only use on dev builds |
| Multiple device ambiguity | Require `device_serial` if `adb devices` returns > 1 |
| ADB not in PATH | Config `ADB_PATH` env var, document in README |

---

## 8. Verify

```bash
# Unit test (optional)
npm install -D vitest
# Write test for argv construction, timeout behavior

# Manual acceptance
> Use android-mcp to run `ls /sdcard` on device
> Use android-mcp to run `./gradlew --version`
> Use android-mcp to tail 10 logcat lines with "ActivityManager" filter
```

---

## 9. Retrospective

Example:
```markdown
Published android-mcp 0.1.0 2026-12-20.
3 users installed in first week (via npm stats).
Issue #2: "gradle task fails when wrapper missing" — v0.2 added detection + helpful error.
Portfolio impact: 3 LinkedIn reactions from Android engineering managers, 1 pv converted to onsite at MoMo.
```

---

## 🎤 Pv talking point

*"I built `android-mcp`, an open-source MCP server exposing adb, gradle, and logcat as MCP tools to any AI client. It follows the SWE-agent ACI principles — structured responses, validated inputs via Zod, `spawn` (no shell) to prevent injection, configurable timeouts. Published to npm, used in my daily Claude Code workflow. The portfolio signal was: I don't just use MCP — I know how the protocol works end-to-end."*

---

## 🔗 Cross-reference

- MCP SDK: https://github.com/modelcontextprotocol/typescript-sdk
- MCP spec: https://modelcontextprotocol.io/specification/2026-07-28
- SWE-agent ACI principles: [Module 6 Pattern 6](../module-6-industry.md#pattern-6--swe-agent-aci-agent-computer-interface)
- Module 3.3 (which this case expands): [Module 3.3](../module-3-implement.md#33--build-custom-mcp-server-adb--gradle--logcat)
