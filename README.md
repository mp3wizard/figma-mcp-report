# Figma MCP Servers — Interactive Comparison 2026

รายงานเชิงโต้ตอบ (interactive HTML report) เปรียบเทียบ **Figma MCP servers** สำหรับใช้งานร่วมกับ Claude / AI coding agents — รวมตารางเปรียบเทียบแบบ filter/sort, เจาะลึกรายตัว, decision tree และกราฟสรุปในไฟล์ HTML ไฟล์เดียว

> ภาษา: ไทย · อัปเดตข้อมูล: ปี 2026

## MCP ที่เปรียบเทียบ

| MCP Server | ผู้พัฒนา / repo |
|---|---|
| **Figma Official MCP** | Figma (Dev Mode MCP) |
| **Framelink** | GLips/Figma-Context-MCP |
| **Figma Console MCP** | Southleft |
| **Sunnyside Figma Context** | Sunnyside Software |
| **Claude Talk to Figma** | community (WebSocket-based) |

## เนื้อหาในรายงาน

- **ตารางเปรียบเทียบ** — filter + sort ได้ ตามความสามารถแต่ละด้าน
- **เจาะลึกแต่ละ MCP** — จุดเด่น/จุดด้อย, การติดตั้ง, community signals
- **เปรียบเทียบ Commands** — รวม command ของทุก MCP แบบ grouped
- **Decision tree** — ช่วยเลือก MCP ที่เหมาะกับงานภายใน ~30 วินาที
- **กราฟสรุป** — Capability Radar (6 มิติ) และ Bar chart เปรียบเทียบเชิงภาพ

## วิธีเปิดดู

**Local** — เปิดไฟล์ `figma-mcp-comparison-2026.html` ในเบราว์เซอร์ได้เลย

**GitHub Pages** — เปิด Pages บน branch `main` แล้วเข้าผ่าน URL ที่ได้
(ไฟล์ไม่ได้ชื่อ `index.html` ดังนั้นต้องต่อท้าย path: `…/figma-mcp-comparison-2026.html`)

## หมายเหตุ

ตัวรายงานเป็นไฟล์ HTML ไฟล์เดียว เนื้อหา/ข้อมูลฝังอยู่ภายในทั้งหมด แต่ส่วนกราฟและฟอนต์เรียกใช้ผ่าน CDN จึงต้องต่ออินเทอร์เน็ตเพื่อให้แสดงผลครบ:

- [Chart.js 4.4.1](https://www.jsdelivr.com/) (jsDelivr) — สำหรับ radar & bar charts
- Google Fonts — สำหรับ typography

ข้อมูลในรายงานสะท้อนสถานะ ณ ช่วงเวลาที่จัดทำ (2026) — ความสามารถของแต่ละ MCP อาจเปลี่ยนแปลงได้ โปรดตรวจสอบกับ repo ต้นทางก่อนตัดสินใจใช้งานจริง

## Changelog

### อัปเดต 21 ต.ค. 2026 — Official 40 → 42 tools (+ generate_image, send_code_to_figma); Console ไม่มี release ใหม่

**Figma Official MCP — 40 → 42 tools** (นับจาก remote connector จริง 21 ต.ค.; guide repo v2.2.126 → v2.2.163)
- `generate_image`: สร้างภาพ AI วางลงไฟล์ Design/FigJam/Slides (3 model, กิน Figma AI credits)
- `send_code_to_figma`: นำเข้าโปรเจกต์โค้ดเข้า Figma Code (Make) หรือ code layer ใน Design (flow 2 ขั้น upload → import)
- Skills ใหม่: `figma-spec` (Figma Specs, ต้อง `whoami` ยืนยัน `specs_enabled`) และ `figma-code-workflows`; เพิ่ม plugin Antigravity ใน guide repo
- ที่มา: schema ของ connector + guide repo + Figma release notes (Config India, 15 ต.ค.) — ยังไม่ได้ทดสอบเรียก tool จริง

**Figma Console MCP — ยัง v1.40.9 / 121 tools** (upstream ไม่มี release หลัง 2 ต.ค.). PR เปิดอยู่ยังไม่ merge: #139 `figma_get_comments` แบบ threaded/compact + paging, #138 รายงานผล `figma_execute` ที่มาหลัง timeout

**เช็คซ้ำ MCP/CLI ที่เหลือ (21 ต.ค.) และแก้ข้อมูลผิดของรอบก่อน**
- Framelink: **v0.12.0 → v0.13.2** (18 มิ.ย.) ยัง 2 tools — รอบ 4 ก.ค. เขียนว่า "ยัง v0.12.0" ซึ่งผิด. v0.13.0: tree output เป็นค่าเริ่มต้น + dedup ลด payload ~49-64%, รองรับ grid auto-layout, root width แบบ contextual, outlined/inset stroke, bearer token ต่อ request. stars 16,033; npm ~55.6K/สัปดาห์ (จาก ~105K)
- Claude Talk to Figma: ไม่เปลี่ยน (v1.0.0 / 93 tools, stars 672)
- Sunnyside: 27 tools เท่าเดิม แต่ version จริง **0.4.2** (รอบก่อนเขียน 0.4.4 ผิด); commit 19 เม.ย. เขียน Dev Mode bridge ใหม่บน Streamable HTTP
- figma-cli: ยัง v2.2.5 (tag); มี fix ยังไม่ release (21 ต.ค.) เชื่อมต่อไฟล์ Figma Slides ได้ + เคารพ `FIGMA_FILE`; npm `figma-ds-cli` ล่าสุด 2.2.1

### อัปเดต 3 ต.ค. 2026 — Official 25 → 40 tools + Slides presenter notes + Console v1.40.9

**Figma Slides — presenter notes เขียนได้เฉพาะ Official**
`use_figma` + skill `/figma-use-slides` อ่าน/เขียน `slide.speakerNotes` (markdown: bullet, numbered, bold/italic, strikethrough) ได้ ส่วน Console ทำไม่ได้: ไม่มี Slides tool ตัวไหนแตะ notes และ `speakerNotes` ไม่อยู่ใน public `@figma/plugin-typings` 1.140.0 (feature request บน Figma forum ยังเปิดอยู่). เพิ่มแถว "Speaker / presenter notes" ใน Commands matrix → Slides

**Figma Official MCP — 25 → 40 tools** (นับจาก remote connector ที่เชื่อมต่อจริง 3 ต.ค.; guide repo v2.2.78 → v2.2.126)
- Generative plugins 4 ตัว: agent เขียน Figma plugin ลง account library ของทีม
- Weave 9 ตัว: รัน Weave workflow / AI model จาก agent (กิน credits, ต้อง approve ราคาก่อนทุกครั้ง)
- Shaders: 4 tool เดิมรวมเป็น `list_shaders` / `get_shader` และเพิ่ม `create_shader` / `update_shader` / `list_file_shaders`
- `get_figma_skill`, ส่วน `generate_figma_design` / `generate_deck` / `html_to_figma` ยังไม่โผล่ใน connector นี้ (gated/rollout)

**figma-cli — v2.1.0 → v2.2.5 (+ fix 3 ต.ค.)**
อ่านจาก `mcp-sources/figma-cli` หลัง merge upstream 8 commits: v2.1.1/2.1.2 (12 ส.ค.) ปล่อย Browser Mode (`connect --browser`, ไม่ patch Figma Desktop) + Claude Code plugin; v2.2.0–2.2.5 (25–26 ก.ย.) เน้นให้ agent ทำงานจบในคำสั่งน้อยลง — `render --page/--file`, `render-batch --variant-set`, `<Instance component variant text>`, รูปจาก URL, helper ใน `eval`, daemon restart เองเมื่อเก่ากว่า CLI. ไม่มี top-level command ใหม่ (Commands matrix เพิ่ม render mapping ใน 4 แถว)

**Figma Console MCP — v1.40.0 → v1.40.9 (114 → 121 tools, Cloud 96)**
อ่านจาก local repo ที่ routine `check-figma-console-mcp` sync ไว้: v1.40.0 เพิ่ม 7 tool `figma_ds_*` (Design System Extraction), v1.40.1–v1.40.9 ไม่มี tool ใหม่ แต่แก้ data loss ใน `figma_export_tokens`, รองรับ extended collections และ composed colors, min/max sizing ครบทุกเส้นทาง extract และ component doc แม่นขึ้น. แก้ label การ์ดเดิมจาก "v1.40.1" → v1.40.0 (เลข fork ชนกับ upstream) และระบุว่า stored-XSS fix เป็นของ fork `@mp3wizard`

### อัปเดต 17 มิ.ย. 2026 — Figma Official ขยายข้าม surface + motion/video/shader

เช็กซ้ำจาก MCP ที่เชื่อมต่อจริง (Official 18 · Console 108 · Sunnyside 27 ตรงกับตาราง):

**Figma Official MCP — 18 → 24 tools**
เพิ่ม 6 tool ที่ **ไม่มี server อื่นในตารางทำได้**:
- `get_motion_context` — ดึง keyframe/easing ของ animation แล้ว pre-compute เป็น CSS `@keyframes` + motion.dev snippet (ใช้ต่อจาก `get_design_context` สำหรับ motion-aware code gen)
- `export_video` — render timeline node เป็น MP4 ฝั่ง server แบบ async (presigned URL, poll ด้วย jobId)
- shader library 4 ตัว — `list/get_shader_effects` (post-effect sample raster) + `list/get_shader_fills` (generate pixel ตรง ๆ) อ่าน source จาก account library

ขยับ Official จาก design-to-code ล้วน → ครอบ **motion + video + shader**

**Figma Official MCP — use_figma รองรับ Figma Slides แล้ว**
ตาม [Figma blog (16 มิ.ย. 2026)](https://www.figma.com/blog/4-ways-were-using-our-mcp-server-at-figma/) ตัว MCP ทำงานข้าม **Figma Slides, FigJam, Figma Make และ Figma agent** ผ่าน `use_figma` + skill ใหม่ `/figma-use-slides` — สร้าง/รีเฟรชเด็คจาก prompt ได้ พร้อม custom-font support

**Figma Console MCP — v1.31.0 → v1.31.1**
maintenance patch ไม่มี tool ใหม่ (ยัง 108) — headline ยังเป็น self-healing Desktop Bridge ของ v1.31.0

### อัปเดต 11 มิ.ย. 2026 — รอบนี้เปลี่ยนอะไรบ้าง

เช็กซ้ำจาก MCP ที่เชื่อมต่อจริง + GitHub repo ต้นทาง (เทียบกับ snapshot 4 มิ.ย.):

**Figma Official MCP — 17 → 18 tools**
เพิ่ม `download_assets` — ดาวน์โหลด asset (รูป/ไอคอน) จากไฟล์ Figma ออกมาเป็นไฟล์แบบ batch จากเดิมที่มีแต่ `upload_assets` ขาเข้า ตอนนี้ asset ไหลครบสองทาง — ตรงกับงาน design-to-code handoff ที่ต้องดึง icon set เข้า repo

**Figma Console MCP — v1.29.0 → v1.31.0 (tools คงที่ 108)**
ไม่มี tool ใหม่ แต่แก้ pain point อันดับหนึ่งของ Desktop Bridge: อาการ "connection หลุดแล้วต้อง restart plugin / Claude / kill port เอง"
- Self-healing connection — กำจัด zombie MCP process อัตโนมัติ (SIGTERM → SIGKILL + กวาด port range ทุก 5 นาที)
- Plugin auto-reconnect — probe ทุก 12 วินาที ต่อกลับเองทันทีที่ server โผล่ ไม่ต้องเปิด plugin ใหม่
- Plugin UI ใหม่ — ปุ่ม Pause / Resume / Reconnect ตาม state + badge นับจำนวน server ที่ต่ออยู่
- ⚠️ ต้อง re-import plugin manifest ใน Figma Desktop ถึงจะได้ UI ใหม่

**ที่เหลือ — ไม่มีฟีเจอร์ใหม่**
- Framelink ยัง v0.12.0 / 2 tools (stars ~14,800 → ~14,984)
- Claude Talk to Figma ยัง v1.0.0 / 93 tools (stars 561 → 595, ไม่มี release ใหม่ตั้งแต่ 18 เม.ย.)
- Sunnyside ยัง 27 tools ไม่มี commit ใหม่ (stars 37 → 35)

เพิ่ม section **"What's new"** ในตัว report (หลัง hero) สรุป diff รอบล่าสุดไว้ในหน้าเดียวกัน + เพิ่มแถว "Download assets (batch)" ใน Commands matrix

### อัปเดต 4 มิ.ย. 2026 — มีอะไรเพิ่มเข้ามาให้ Designer บ้าง

รอบนี้เช็ก tool ที่มีจริง ๆ จาก MCP ที่ต่ออยู่ + ดึง source จาก GitHub มาเทียบ ทำให้ตัวเลขและรายการ command ตรงกับของจริงมากขึ้น สรุปแบบเข้าใจง่าย:

**Figma Official MCP — 13 → 17 tools**
ตอนนี้คุยกับ Design System ได้ฉลาดขึ้น เพิ่มความสามารถ "ค้นหา component/token ใน design system", "ดึง library ที่ผูกไว้", และ Code Connect ที่ช่วย *แนะนำ* ให้เองว่า component ใน Figma ควรจับคู่กับไฟล์ code ตัวไหน (ลดงานแมตช์มือ) — เหมาะกับงาน Figma-to-code handoff โดยตรง

**Figma Console MCP — 106 → 108 tools (ตัวที่ครบที่สุด)**
ของเด่นที่เพิ่มเข้ามาและมีประโยชน์กับ DesignOps:
- **ทำงานกับ Figma Slides ได้เต็มรูปแบบ** — สร้าง/ลบ/เรียงสไลด์, ใส่ข้อความ/รูปทรง, ตั้ง transition (gen เด็คจาก outline ได้)
- **Annotation สำหรับ handoff** — แปะ spec ติดกับ node เช่น "ช่องนี้ required, ไม่เกิน 50 ตัวอักษร"
- **Blame node** — ดูว่าใครแก้ layer นี้ล่าสุด คล้าย git blame (ตามรอยเวลาสีปุ่มเพี้ยน)
- **Generate changelog** — สรุปว่าตั้งแต่ส่ง dev รอบก่อน ดีไซน์เปลี่ยนอะไรไปบ้าง
- **Component-set analysis** — ตรวจว่า component ขาด variant ไหน (เช่น Button ลืม state Disabled)

**Claude Talk to Figma — v0.9.2 → v1.0.0 · 54 → 93 tools (เพิ่มเยอะสุด)**
เวอร์ชันเสถียรตัวจริง ขยายฝั่ง "สั่งแก้ดีไซน์ด้วยภาษาธรรมชาติ" ให้ครอบคลุมขึ้นมาก:
- จัดการ **paint / text / effect styles** เป็นชิ้น ๆ ได้ (สร้าง style แล้ว apply)
- **Image filters & transform** — ปรับรูปบน canvas ได้โดยไม่ต้องออกไปแก้ที่อื่น
- **Component set + variant + detach** — ทำงานกับระบบ component ได้ลึกขึ้น
- **Variable modes** — สลับ/ผูก variable mode (เช่น Light/Dark) ได้
- **`set_auto_layout` ตัวเดียวจบ** — เดิมต้องเรียก 5 คำสั่งแยก (mode, padding, align, sizing, gap) ตอนนี้รวมเป็นคำสั่งเดียว สั่งทีเดียวจัด layout ครบ

**Framelink — v0.11.0 → v0.12.0**
ยังคง 2 tools เท่าเดิม (อ่านอย่างเดียว, เน้น token efficiency) — แค่อัปเวอร์ชัน ไม่มีฟีเจอร์ใหม่

**Sunnyside Figma Context — ปรับชื่อ tool ให้ตรงของจริง**
แก้ command ในรายงานที่ชื่อไม่ตรงกับ tool ปัจจุบัน และเพิ่มของที่มีจริง: ดึง **CSS ทุก layer / Basic CSS / raw JSON** ออกมาตรง ๆ, วิเคราะห์โครงหน้า (page structure), และชุด **token simulation** ที่ลองเปลี่ยน token แบบ preview แล้ว apply/rollback ได้

> **หมายเหตุ:** ตัวเลข tool ของ Official / Console / Sunnyside ยึดจาก MCP ที่เชื่อมต่อจริง ส่วน Framelink / ClaudeTalk ยึดจาก source code ใน GitHub repo (`package.json` + tool registration) ณ 4 มิ.ย. 2026
