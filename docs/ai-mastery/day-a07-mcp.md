# Day A07 — MCP + Custom Skills + Hooks

> **Thời lượng:** 1.5h | **Mục tiêu:** Extend AI capability bằng MCP + hooks | **Link ngày:** Day 4 Session 1

## 🎯 Mục tiêu học được

- Hiểu MCP protocol (Model Context Protocol) cơ bản
- Dùng 3 MCP server có sẵn (filesystem, GitHub, context7)
- Viết **1 custom MCP server** cho Android (gradle + adb)
- Thiết lập **hooks** tự động chạy test/lint sau edit

## 🆕 What's new 2026 (SPEC 2026-07-28)

- **Current spec:** [2026-07-28](https://modelcontextprotocol.io) — **stateless** sessions, **OAuth 2.0** authentication
- **Ecosystem:** 9,400+ servers published (official + community)
- Tất cả Claude Code, Cursor, Windsurf, Claude Desktop, Cline hỗ trợ MCP
- **Marketplaces**: [smithery.ai](https://smithery.ai), [mcp.so](https://mcp.so)
- **Transports (2026):**
  - **stdio** — primary cho local dev (unchanged)
  - **HTTP streaming** — primary cho remote (2026)
  - **WebSocket** — bidirectional streaming
  - ⚠️ **SSE is LEGACY** (deprecated trong spec 2026-07-28) — không build mới trên SSE
- **MCP + auth**: OAuth 2.0 flow cho remote servers (standardized)

## 📚 Lý thuyết (30-45p)

### Đọc
- [MCP official spec](https://modelcontextprotocol.io/)
- [Claude Code MCP integration](https://docs.claude.com/en/docs/claude-code/mcp)
- [Build MCP server guide](https://modelcontextprotocol.io/quickstart/server)

### MCP là gì?

```
┌─────────┐    MCP     ┌────────────┐
│ Claude  │ ←────────→ │ MCP Server │
│  Code   │  JSON-RPC  │ (your app) │
└─────────┘            └────────────┘
                              ↓
                       exposes: tools,
                       resources, prompts
```

- **Tools**: function AI gọi được (e.g. `run_gradle_test`)
- **Resources**: file/data AI đọc được (e.g. `logcat://device/com.app`)
- **Prompts**: template prompt AI inject vào context

### MCP có sẵn hữu ích

| Server | Dùng | Install |
|--------|------|---------|
| `filesystem` | Read/write files ngoài workspace | `claude mcp add filesystem` |
| `github` | Query issue, PR, search code | `claude mcp add github` |
| `puppeteer` | Automate browser | `claude mcp add puppeteer` |
| `context7` | Fetch latest library docs | `claude mcp add context7` |
| `sqlite` | Query DB | `claude mcp add sqlite` |
| `android-mcp` (community) | adb, gradle | `claude mcp add android-mcp` |

## 💻 Thực chiến (45-60p)

### Bài 1 — Setup 3 MCP có sẵn (15p)

```bash
# Install
claude mcp add context7
claude mcp add github
claude mcp add filesystem

# Verify
claude
> /mcp
# Should show 3 connected servers
```

Thử trong session:
```
Can you fetch the latest Jetpack Compose docs via context7 for `rememberSaveable`?
```

### Bài 2 — Custom MCP server cho Android (30p)

Tạo `android-mcp-server/` với TypeScript:

```typescript
// src/index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import { execSync } from "child_process";

const server = new McpServer({ name: "android-mcp", version: "1.0.0" });

server.tool(
  "gradle_test",
  "Run unit tests for a specific module",
  { module: z.string(), test_filter: z.string().optional() },
  async ({ module, test_filter }) => {
    const cmd = `./gradlew :${module}:testDebugUnitTest ${
      test_filter ? `--tests ${test_filter}` : ""
    }`;
    try {
      const output = execSync(cmd, { encoding: "utf-8" });
      return { content: [{ type: "text", text: output }] };
    } catch (e: any) {
      return { content: [{ type: "text", text: `FAIL:\n${e.stdout}\n${e.stderr}` }] };
    }
  }
);

server.tool(
  "adb_logcat",
  "Get last N lines of logcat for a package",
  { package_name: z.string(), lines: z.number().default(100) },
  async ({ package_name, lines }) => {
    const pid = execSync(`adb shell pidof ${package_name}`).toString().trim();
    const output = execSync(`adb logcat -d --pid=${pid} -t ${lines}`).toString();
    return { content: [{ type: "text", text: output }] };
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

Register:
```bash
claude mcp add-json android-mcp '{"type":"stdio","command":"node","args":["./android-mcp-server/dist/index.js"]}'
```

Dùng:
```
> Run tests for the :feature:conversation module and show failures
# Claude calls gradle_test tool via MCP
```

### Bài 3 — Hook auto-test sau edit (15p)

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT_file_path\" | grep -qE 'ViewModel\\.kt$'; then cd $CLAUDE_PROJECT_DIR && ./gradlew testDebugUnitTest --tests \"*$(basename $CLAUDE_TOOL_INPUT_file_path .kt)Test*\" 2>&1 | tail -30; fi"
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Reminder: Prefer StateFlow over LiveData for new code.'"
          }
        ]
      }
    ]
  }
}
```

→ Mỗi khi edit ViewModel, test tự chạy; trước mỗi prompt reminder convention.

## 🧪 Bài tập đóng cửa (15-20p)

1. MCP tools vs resources — khác gì?
2. stdio vs SSE transport — chọn khi nào?
3. Security: MCP server đọc được file nào? Giới hạn thế nào?
4. Hook block Edit khi lint fail — code nó thế nào?
5. Thiết kế MCP tool cho "release pipeline Android" (list ít nhất 3 tools).

## ✅ Checkpoint

- [ ] 3 MCP server có sẵn đã install + verified
- [ ] 1 custom MCP tool chạy được (gradle hoặc adb)
- [ ] Hook chạy test tự động sau edit
- [ ] Phân biệt stdio vs SSE + security implications

## 🔗 Resources

- [MCP spec](https://modelcontextprotocol.io/)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Smithery MCP registry](https://smithery.ai)
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- [context7](https://context7.com/) — docs for latest libraries
