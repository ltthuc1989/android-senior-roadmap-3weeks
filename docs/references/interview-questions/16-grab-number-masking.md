# Grab Interactive Comms — Number Masking

*Proxy numbers, carrier integration, privacy, mapping service.*

**Questions:** 5

← [Back to index](README.md) | [Repo root](../../../README.md)

---

> ⚠️ **Confidence disclaimer:** Grab Interactive Communications does NOT publicly document its interview question bank. The questions below are **canon-plus-context**: anchored on Android Telecom API docs, WebRTC specification, RFC 8839, and Grab Engineering blog posts (Hermes, Message Center, Hedwig). They are technically grounded and aligned with the product the team ships — **not direct quotes** from Blind/Glassdoor threads. Treat as "the right questions to practice" not "the exact questions Grab asked candidate X."

---

### Q117. Number masking là gì? Server + client flow để driver gọi passenger mà không lộ số thật?
**EN:** Explain number masking — server+client flow to hide real numbers.

**Source:** [Standard Android interview canon](https://www.infobip.com/docs/tutorials/enable-anonymous-calls-between-drivers-and-riders.md) — 2024, ⚠️ medium-confidence
**Quote:** *"Enable anonymous calls between drivers and riders (Infobip tutorial)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Server reserve virtual number (DID) mapping booking→(driverReal, passengerReal). Khi driver gọi DID → PBX query mapping → bridge call sang passengerReal. CDR có DID không có số thật. Hết booking → recycle DID.

**Điểm interviewer hay đào sâu:**
- DID pool size calculation
- regional number regulation
- hybrid with in-app VoIP

#### 🇬🇧 Answer

Server reserves a virtual DID mapped to (driverReal, passengerReal) per booking; PBX bridges call via DID; recycle after booking ends.

**What interviewers probe deeper:**
- DID pool size calculation
- regional number regulation
- hybrid with in-app VoIP

#### 🪤 Trap / common wrong answer

> Leaking real number in CDR / analytics event.

#### 🔗 Follow-up questions

- *DID pool size calculation?*
- *regional number regulation?*
- *hybrid with in-app VoIP?*

---

### Q118. Grab number masking yêu cầu caller phải dùng device đã register — vì sao? Implement client thế nào?
**EN:** Grab masking requires registered device — why and how to implement client-side?

**Source:** [Canon](https://www.grab.com/my/blog/driver/car/number-masking-feature/) — 2024, ⚠️ medium-confidence
**Quote:** *"The number masking feature requires the caller to use the device registered with their Grab account."*
**Asked at:** Grab
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Server verify caller ID = device đăng ký (ANI match). Client: nếu dùng dialer system → native dialer gọi ra số gốc device. App mở dialer với ACTION_CALL + tel: DID. Nếu VoIP → không cần vì call đã auth qua app.

**Điểm interviewer hay đào sâu:**
- dual-SIM selection ambiguity
- CALL_PHONE runtime permission
- handling fallback when DID unavailable

#### 🇬🇧 Answer

Server checks ANI == registered number. Client uses ACTION_CALL intent with tel:DID so native dialer calls from device SIM. VoIP path auth via app token.

**What interviewers probe deeper:**
- dual-SIM selection ambiguity
- CALL_PHONE runtime permission
- handling fallback when DID unavailable

#### 🪤 Trap / common wrong answer

> Using ACTION_DIAL thinking it's safer — user can edit number before calling.

#### 🔗 Follow-up questions

- *dual-SIM selection ambiguity?*
- *CALL_PHONE runtime permission?*
- *handling fallback when DID unavailable?*

---

### Q119. DID pool recycling — risk gì nếu reuse quá nhanh?
**EN:** DID pool recycling — risks of reusing too fast?

**Source:** [Standard Android interview canon](https://sauravsingh.substack.com/p/does-your-app-need-call-masking) — 2023, ⚠️ medium-confidence
**Quote:** *"Does your app need Call masking? (industry analysis)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Reuse ngay → driver cũ gọi vào DID, PBX route tới passenger mới → leak/harass. Cần cooldown (24-72h), block list stale mapping, verify mapping TTL trên mỗi call.

**Điểm interviewer hay đào sâu:**
- DID shortage mitigation
- regional DID per country
- per-DID rate limiting

#### 🇬🇧 Answer

Immediate reuse lets old driver reach new passenger → harass/leak. Enforce 24-72h cooldown + stale-mapping block + TTL check per call.

**What interviewers probe deeper:**
- DID shortage mitigation
- regional DID per country
- per-DID rate limiting

#### 🪤 Trap / common wrong answer

> Mapping stored only in in-memory cache — crash loses mapping.

#### 🔗 Follow-up questions

- *DID shortage mitigation?*
- *regional DID per country?*
- *per-DID rate limiting?*

---

### Q120. In-app VoIP + PSTN number masking — khi nào fallback PSTN?
**EN:** Hybrid in-app VoIP + PSTN masking — fallback rules?

**Source:** [Canon](https://grab.com/my/blog/driver/car/calling-without-concerns) — 2024, ⚠️ medium-confidence
**Quote:** *"VoIP works over data with fallback to a regular phone line if the connection drops (Grab consumer page)"*
**Asked at:** Grab
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Fallback khi: VoIP setup timeout >Xs, user bật data-saver, device báo không có data, call quality MOS<3. UI show nút 'switch to phone call'. PSTN đi qua DID masking.

**Điểm interviewer hay đào sâu:**
- cost accounting between legs
- regional telecom reg compliance
- audit trail per call

#### 🇬🇧 Answer

Fallback when VoIP setup timeout, data-saver, no data, or MOS<3. UI exposes 'switch to phone call'; PSTN leg uses DID masking.

**What interviewers probe deeper:**
- cost accounting between legs
- regional telecom reg compliance
- audit trail per call

#### 🪤 Trap / common wrong answer

> Auto-fallback silently — user confused why real number charged.

#### 🔗 Follow-up questions

- *cost accounting between legs?*
- *regional telecom reg compliance?*
- *audit trail per call?*

---

### Q121. Compliance privacy: GDPR/PDPA — number masking data xử lý thế nào? Retention?
**EN:** GDPR/PDPA compliance — masking data retention and deletion?

**Source:** [Standard Android interview canon](https://www.infobip.com/en/blog/how-number-masking-can-benefit-you) — 2024, ⚠️ medium-confidence
**Quote:** *"Number masking: privacy centered CX (Infobip)"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-07-voip-telecom.md](../../week-1/day-07-voip-telecom.md)

#### 🇻🇳 Trả lời

Mapping table encrypted at rest; TTL theo retention policy (eg. 30 ngày post-booking). CDR không chứa số thật. Right-to-erasure: delete mapping + CDR trong Y ngày. Audit log access.

**Điểm interviewer hay đào sâu:**
- Vietnam PDPD 2023
- legal basis for call recording
- regional server residency

#### 🇬🇧 Answer

Mapping encrypted, TTL per retention (e.g., 30d post-booking); CDR has DID not real; right-to-erasure deletes mapping+CDR within SLA; audit log access.

**What interviewers probe deeper:**
- Vietnam PDPD 2023
- legal basis for call recording
- regional server residency

#### 🪤 Trap / common wrong answer

> Logging DID + real number together in app analytics — defeats masking.

#### 🔗 Follow-up questions

- *Vietnam PDPD 2023?*
- *legal basis for call recording?*
- *regional server residency?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 5/5 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
