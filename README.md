<div align="center">

<img src="icon.png" width="88" height="88" alt="NTAPI" />

# NTAPI

**โปรแกรมเดสก์ท็อปสำหรับใช้ AI หลายค่ายในหน้าต่างเดียว — ฟรี ไม่มีค่าสมัคร**

สร้างโดยคนไทย เพื่อการเรียนรู้และแบ่งปัน 🤝

[![Version](https://img.shields.io/github/v/release/Cheumklang/NTAPI-releases?style=for-the-badge&label=version&color=46d39a)](https://github.com/Cheumklang/NTAPI-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Cheumklang/NTAPI-releases/total?style=for-the-badge&color=7c5cff)](https://github.com/Cheumklang/NTAPI-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-ดาวน์โหลดและติดตั้ง)
[![Made in Thailand](https://img.shields.io/badge/made%20in-Thailand-ED1C24?style=for-the-badge)](#-ผู้จัดทำ)

[⬇️ **ดาวน์โหลดเวอร์ชันล่าสุด**](https://github.com/Cheumklang/NTAPI-releases/releases/latest) · [🐞 แจ้งบั๊ก](mailto:cheumklang@gmail.com) · [🔐 ความเป็นส่วนตัว](PRIVACY.md) · [📄 ข้อกำหนดการใช้งาน](TERMS.md)

</div>

![หน้าจอ NTAPI — แชท เลือกโมเดลจากหลายค่าย และเลือกโฟลเดอร์งาน](screens/app.png)

---

## ✨ NTAPI คืออะไร

โปรแกรมเดสก์ท็อปที่รวม **AI หลายบริษัท** ไว้ในหน้าต่างเดียว ใช้ **คีย์ API ของคุณเอง**
แต่ละค่ายมีโควตาฟรีรายวัน/รายสัปดาห์ให้ใช้ตามเงื่อนไขของเขา และสลับไปค่ายที่เสียเงิน
เมื่ออยากได้โมเดลแรงขึ้น

หลายค่ายให้ใช้ผ่าน Terminal หรือ API ดิบ ซึ่งมือใหม่มักติดตรงนี้ NTAPI เปลี่ยนให้เป็น
หน้าจอแบบโปรแกรมทั่วไป — เลือกโมเดล กดส่ง ดูว่า AI กำลังคิดและทำอะไรทีละขั้น

> NTAPI ไม่ได้ขายบริการ ไม่ได้ขายต่อโควตา และไม่ได้เก็บส่วนต่างจากค่า Token
> ถ้าคุณพอใจค่ายไหนก็เติมเงินกับค่ายนั้นได้โดยตรง โปรแกรมยังใช้คีย์เดิมต่อได้

## 🚀 จุดเด่น

|  | ฟีเจอร์ | รายละเอียด |
| --- | --- | --- |
| 🧩 | **หลายค่าย หลายโมเดล** | สลับผู้ให้บริการ/โมเดลได้ทันที มีตัวกรอง "เฉพาะฟรี" และรายการโปรด |
| 💬 | **ลงมือทำจริงในโปรเจกต์** | อ่าน/เขียนไฟล์ ค้นหา รันคำสั่ง แล้วเล่าให้ดูทีละขั้น |
| 🗂️ | **แชทแยกตามโฟลเดอร์งาน** | ประวัติแยกตามโปรเจกต์ ค้นหา เปลี่ยนชื่อ ปักหมุด และใส่สีได้ |
| 🌐 | **เบราว์เซอร์ในตัว** | มีแถบที่อยู่และปุ่มย้อนกลับในโปรแกรม ให้ AI เปิดและอ่านเว็บได้ หรือเลือกใช้ส่วนขยายใน Chrome/Vivaldi ที่คุณล็อกอินไว้ |
| 👥 | **หลายผู้ใช้ในเครื่องเดียว** | แต่ละคนมีแชท คีย์ และการล็อกอินแยกกัน สลับคนด้วยการล็อกหน้าจอ |
| 🧠 | **เลือก "ระดับความคิด" ได้** | เปิด/ปิดการคิดก่อนตอบ และปรับความละเอียดได้ตามงาน |
| 🖼️ | **แนบรูปและไฟล์ได้** | ลากวาง แปะ หรือเลือกไฟล์ — เปิดดูรูปในโปรแกรมได้ด้วย |
| ⏳ | **คิวข้อความ** | พิมพ์ต่อระหว่าง AI ทำงาน: Enter = แทรกเข้าเทิร์นนี้, Ctrl+Enter = ต่อคิว (แก้ไข/สลับลำดับได้) |
| 🔒 | **อนุมัติก่อนรันคำสั่ง** | เลือกได้ว่าจะถามทุกครั้ง / อนุญาต / ห้าม |
| 🧰 | **MCP และสกิล** | ต่อ MCP server เพิ่มเครื่องมือ และเรียกสกิลด้วย `@ชื่อสกิล` |
| ⌨️ | **คำสั่งลัด** | `/compact` `/undo` `/redo` `/export` `/files` `/thinking` `/usage` ฯลฯ |
| 💰 | **เห็นค่าใช้จ่ายจริง** | แผงโทเคนแสดงต้นทุนต่อเทิร์นเป็น ฿ หรือ $ ตามภาษา |
| 🌏 | **สองภาษาเต็มรูปแบบ** | หน้าจอและคำอธิบายไทย/อังกฤษ สลับได้ทันที |
| 🔔 | **แจ้งเตือนเมื่อเสร็จ** | เสียงและ toast มุมขวาล่าง ไม่รบกวนขณะใช้งาน |
| ⬆️ | **อัปเดตอัตโนมัติ** | ตรวจ/ดาวน์โหลด/ติดตั้งได้จากในโปรแกรม |

## 🆕 ใหม่ล่าสุด (เวอร์ชัน 0.9.36)

- **เบราว์เซอร์ในตัวพร้อมแถบที่อยู่** — พิมพ์ที่อยู่หรือคำค้นหาได้จากในโปรแกรม และเลือกได้ว่าจะให้ AI ใช้เบราว์เซอร์ในตัวหรือส่วนขยายบน Chrome/Vivaldi
- **ดึงแชทกลับมาได้เมื่อเลือกโฟลเดอร์งาน** — ถ้าโฟลเดอร์นั้นเคยมีแชทที่บันทึกไว้ โปรแกรมจะดึงประวัติกลับมาให้ แม้จะเปลี่ยนผู้ใช้หรือติดตั้งใหม่
- **ลบโปรไฟล์ได้ในตั้งค่า** — ลบโปรไฟล์ที่ล็อกอินอยู่ได้จาก ตั้งค่า → ผู้ใช้และการล็อก
- **FreePi แยกตามผู้ใช้** — การล็อกอิน FreePi ของแต่ละคนแยกจากกัน

รายละเอียดทุกรุ่นอยู่ที่หน้า [Releases](https://github.com/Cheumklang/NTAPI-releases/releases)

## 👥 ผู้ใช้หลายคนในเครื่องเดียว

แต่ละคนมีโปรไฟล์ของตัวเอง ตั้งรหัสผ่านได้ และสลับคนด้วยปุ่ม **ล็อกหน้าจอ / เปลี่ยนผู้ใช้**
ในหน้า **ตั้งค่า → ผู้ใช้และการล็อก** มีปุ่ม **ลบโปรไฟล์** สำหรับลบโปรไฟล์ที่ล็อกอินอยู่
ถ้าโปรไฟล์มีรหัสผ่านต้องใส่รหัสก่อน — ข้อมูลในโปรไฟล์นั้นจะหายถาวร

![ตั้งค่า > ผู้ใช้และการล็อก](screens/settings-users.png)

## 🔌 ผู้ให้บริการที่รองรับ

| บริการ | เว็บไซต์ | ลักษณะการใช้งาน |
| --- | --- | --- |
| **FreePi** | https://freepi.ai | ฟรี (มีพื้นที่ผู้สนับสนุนในหน้าจอ) |
| **Coarena** | https://coarena.ai | มีโควตาฟรี + เติมเครดิตได้ |
| **Zro** | https://zro.moonmath.ai | มีโมเดลฟรีรายวัน + แพ็กเครดิต |
| **NVIDIA build** | https://build.nvidia.com | โควตาทดลองฟรี |
| **Token Harbor** | https://tokenharbor.ai | สายฟรี + สายเสียเงิน |
| **LLM7.io** | https://llm7.io | โทเคนฟรีรายวัน + สาย Pro |
| **DeepSeek** | https://platform.deepseek.com | เสียเงินตามโทเคน (เติมเครดิต) |
| **Claude** | https://platform.claude.com | เสียเงินตามโทเคน (เติมเครดิต) |
| **Gemini** | https://aistudio.google.com | มีโควตาฟรี + เสียเงินตามโทเคน |
| **ChatGPT (OpenAI)** | https://platform.openai.com | เสียเงินตามโทเคน (เติมเครดิต) |
| **Grok (xAI)** | https://console.x.ai | เสียเงินตามโทเคน (เติมเครดิต) |
| **Mistral** | https://console.mistral.ai | มีโควตาฟรี + แพ็กเครดิต |
| **Pollinations** | https://pollinations.ai | ฟรี (จำกัดอัตราการเรียก) |
| **OpenRouter** | https://openrouter.ai | มีโมเดลฟรี + รวมหลายค่ายไว้ที่เดียว |
| **z.ai** | https://z.ai | มีโมเดลฟรี + แพ็กเครดิต |
| **Kilo** | https://app.kilo.ai | เครดิตฟรีให้เริ่ม + เติมได้ |
| **TokenRouter** | api.tokenrouter.com | ดูค่าใช้จ่ายที่ผู้ให้บริการ |
| **Cloudflare** | https://dash.cloudflare.com | Workers AI มีโควตาฟรีรายวัน |

> เพิ่มคีย์ของค่ายไหนใน **ตั้งค่า** แล้วโมเดลของค่ายนั้นจะขึ้นในรายการเอง
> ถ้าค่ายนั้นเปลี่ยนชื่อ/เลิกให้บริการโมเดลใด โปรแกรมจะตัดโมเดลนั้นออกให้อัตโนมัติ

**NTAPI ไม่มีส่วนเกี่ยวข้อง ไม่ได้เป็นตัวแทน และไม่ได้รับการรับรองจากบริษัทเหล่านี้**
ชื่อและโลโก้ใช้เพียงเพื่อบอกว่าโปรแกรมเชื่อมต่อกับบริการใดได้
บริการเหล่านี้อาจเปลี่ยนเงื่อนไข ลดโควตาฟรี หรือปิดให้บริการได้ทุกเมื่อ
โปรดปฏิบัติตามข้อกำหนดการใช้งานของแต่ละบริษัท รวมถึง **ไม่สร้างหลายบัญชีเพื่อ
หลีกเลี่ยงโควตาฟรี** เพราะอาจทำให้บัญชีของคุณถูกระงับถาวร

## 📥 ดาวน์โหลดและติดตั้ง

1. ไปที่แท็บ **[Releases](https://github.com/Cheumklang/NTAPI-releases/releases)** แล้วเลือกเวอร์ชันล่าสุด
2. ดาวน์โหลดไฟล์ **`NTAPI-Setup-x.y.z.exe`** (Windows 10/11 64-bit)
3. เปิดไฟล์ที่ดาวน์โหลด แล้วทำตามขั้นตอนติดตั้ง
4. เปิดโปรแกรม อ่านข้อกำหนดการใช้งานและประกาศความเป็นส่วนตัวในหน้าแรก แล้วกดเริ่มใช้งาน
5. ไปที่ **ตั้งค่า** → เลือกผู้ให้บริการ → ใส่ API key ของคุณ
6. จากนั้นเลือกโมเดลที่มุมขวาบนของหน้าต่าง แล้วเริ่มแชทได้เลย

> [!NOTE]
> หน้า Releases เก็บเฉพาะรุ่นล่าสุด ถ้าติดตั้งรุ่นเก่าอยู่ ให้อัปเดตจากในโปรแกรมได้เลย

> [!WARNING]
> ไฟล์ติดตั้งยังไม่ได้ลงชื่อดิจิทัล (code signing) Windows อาจขึ้นหน้าต่าง SmartScreen
> ให้กด **More info → Run anyway**
> ดาวน์โหลดจาก `github.com/Cheumklang/NTAPI-releases` เท่านั้น และเทียบค่า **SHA256**
> ที่ระบุอยู่ในหน้า Release ก่อนติดตั้ง

### ตรวจสอบไฟล์ก่อนติดตั้ง (ไม่บังคับ แต่แนะนำ)

เปิด PowerShell แล้วรัน:

```powershell
Get-FileHash .\NTAPI-Setup-x.y.z.exe -Algorithm SHA256
```

นำค่าที่ได้ไปเทียบกับ SHA256 ในหน้า Release รุ่นนั้น ถ้าไม่ตรง **อย่าติดตั้ง**

## 💡 ทำไมถึงสร้างโปรแกรมนี้

ผมสร้าง NTAPI เพื่อ **การศึกษา** และอยากแบ่งปันให้คนที่งบน้อยได้มีโอกาสลองใช้
และศึกษาการทำงานของ AI — ทั้งคนที่อยากทำโปรแกรม ทำวิดีโอ ทำเกม หรือแค่อยากรู้ว่า
AI ทำงานอย่างไร

เครื่องมือดี ๆ หลายตัวมีค่าใช้จ่ายรายเดือนที่สูงสำหรับหลายคน ผมจึงอยากให้มีทางเลือก
หนึ่งที่คนทั่วไปเข้าถึงได้ ลองใช้จริง ลองผิดลองถูก และเรียนรู้ไปพร้อมกัน

ถ้าโปรแกรมนี้มีประโยชน์กับคุณ ผมดีใจมาก 🙏

## 🧠 ข้อมูลของคุณอยู่ที่ไหน

- **ประวัติแชท การตั้งค่า และคีย์ API อยู่ในเครื่องคุณเท่านั้น** (`C:\NTAPI`) แยกตามผู้ใช้แต่ละคน
- **สำเนาประวัติแชท** ถูกเก็บไว้ในโฟลเดอร์งานที่คุณเลือก (โฟลเดอร์ `.ntapi-history` ภายในโฟลเดอร์ `chat-…`) เพื่อให้ดึงแชทกลับมาได้ ถ้าโฟลเดอร์นั้นซิงก์กับ OneDrive หรือ Google Drive สำเนาจะถูกซิงก์ไปด้วย
- คีย์ API ถูกเข้ารหัสด้วย Windows DPAPI — โปรแกรมแสดงเพียง 4 ตัวท้าย
- **ไม่มีการส่งเนื้อหาแชทกลับมาที่ผู้พัฒนา** ไม่มี analytics ไม่มี SDK โฆษณา
- คำขอของคุณส่งตรงไปยังบริษัท AI ที่คุณเลือก ด้วยคีย์ของคุณเอง
- การเชื่อมต่ออัตโนมัติอื่นมีเพียง รหัสสุ่มเพื่อนับจำนวนคนออนไลน์ การเช็กอัปเดตและสื่อผู้สนับสนุนจาก GitHub/jsDelivr และอัตราแลกเปลี่ยน USD→THB (รายละเอียดใน [PRIVACY.md](PRIVACY.md))

**ลบข้อมูลทั้งหมด:** ถอนการติดตั้ง → ลบโฟลเดอร์ `C:\NTAPI` และ `%APPDATA%\NTAPI` และลบโฟลเดอร์ `.ntapi-history` ในโฟลเดอร์งานที่เคยเลือก
**ลบโปรไฟล์เดียว:** ตั้งค่า → ผู้ใช้และการล็อก → ลบโปรไฟล์ (สำเนาในโฟลเดอร์งานต้องลบเอง)

## ❓ คำถามที่พบบ่อย

**ต้องมี API key ไหม?**
ต้องมีครับ — ขอฟรีได้จากเว็บของผู้ให้บริการแต่ละราย (บางรายให้ใช้โดยไม่ต้องใส่บัตร)
โปรแกรมไม่แถมคีย์และไม่แชร์คีย์ให้ใคร

**ฟรีจริงไหม ตรงไหนมีเงิน?**
ตัวโปรแกรมฟรีครับ รายได้มีจากพื้นที่ผู้สนับสนุน (มีป้ายกำกับชัดเจน) และ QR บริจาค
โดยสมัครใจ — ไม่มีการขายข้อมูล ไม่มีการขายต่อโควตา

**ทำไม AI ตอบช้า / ใช้ไม่ได้บางช่วง?**
โควตาฟรีของแต่ละค่ายจำกัดและอาจเต็ม บางบริการล่มหรือเปลี่ยนเงื่อนไขได้ตลอด
ลองสลับโมเดลหรือรอรอบโควตาถัดไป

**AI เปิดเว็บหรือกดปุ่มในเว็บได้ไหม?**
ได้ ผ่านเบราว์เซอร์ในตัวของโปรแกรม หรือส่วนขยายบน Chrome/Vivaldi ที่คุณติดตั้งเอง
ควรดูหน้าจอและตรวจผลลัพธ์ทุกครั้ง โดยเฉพาะงานที่เกี่ยวกับการชำระเงินหรือการแก้ไขข้อมูลสำคัญ

**ใช้กับงานจริงได้ไหม?**
ได้ แต่ AI ยังตอบผิดได้ ควรตรวจสอบโค้ดและข้อมูลทุกครั้งก่อนนำไปใช้ และสำรองข้อมูลไว้

**มีเวอร์ชัน macOS / Linux ไหม?**
ยังไม่มีครับ ตอนนี้รองรับ Windows 10/11 (64-bit) เท่านั้น

**เจอบั๊ก / อยากให้เพิ่มค่ายไหน?**
ส่งอีเมลมาที่ cheumklang@gmail.com ครับ ทุกข้อความผมอ่านเอง

## 🔐 ความปลอดภัย

พบช่องโหว่ กรุณาอย่าเปิด Issue สาธารณะ — ส่งอีเมลหัวข้อ `[SECURITY]` มาที่
cheumklang@gmail.com ดูขอบเขตและข้อจำกัดที่ทราบแล้วใน [SECURITY.md](SECURITY.md)

## ☕ สนับสนุน

ในโปรแกรมมี QR สนับสนุนค่ากาแฟอยู่ที่ **ตั้งค่า → เกี่ยวกับ** — ไม่บังคับเลยครับ
แค่คุณได้ลองใช้และได้เรียนรู้อะไรจากมัน ก็เป็นกำลังใจให้ผมมากแล้ว ❤️

## 👨‍💻 ผู้จัดทำ

|  |  |
| --- | --- |
| 🪪 **ชื่อ** | ชนาธิป เชื่อมกลาง (Chanathip Cheumklang) |
| 🐣 **ชื่อเล่น** | นนท์ (Nont) |
| 📧 **อีเมล** | [cheumklang@gmail.com](mailto:cheumklang@gmail.com) |

## 📦 เกี่ยวกับ repo นี้

repo นี้เก็บ **ไฟล์ติดตั้งที่ build แล้ว** สำหรับระบบอัปเดตอัตโนมัติของโปรแกรม

- 🔒 โค้ดต้นฉบับอยู่ที่ repo ส่วนตัว `Cheumklang/NTAPI`
- 📁 repo นี้เก็บเฉพาะ `NTAPI-Setup-*.exe`, `.blockmap`, `latest.yml` และเอกสารสิทธิ์
- 📌 หน้า Releases เก็บเฉพาะรุ่นล่าสุด
- 🔄 โปรแกรมอ่าน `latest.yml` เพื่อตรวจหาอัปเดตและติดตั้งให้เอง

**ลิขสิทธิ์:** โปรแกรมเป็นลิขสิทธิ์ของผู้พัฒนา (all rights reserved) — ดู [LICENSE](LICENSE)
· การใช้งานอยู่ภายใต้ [TERMS.md](TERMS.md) · [PRIVACY.md](PRIVACY.md)

---

## 🇬🇧 English

**NTAPI** is a free Windows desktop app that puts several AI providers in one
window. You bring **your own API key** for each provider (many offer a free
daily/weekly quota).

It also works as an agent: it reads project files, writes code, runs commands and
shows each step. It has a built-in browser with an address bar, or it can drive
your Chrome/Vivaldi tab through an extension. It attaches images, queues messages
mid-turn, asks before running commands, lets several people on one computer keep
separate profiles, and speaks Thai or English. Updates install from inside the app.

**Providers:** FreePi, Coarena, Zro, NVIDIA build, Token Harbor, LLM7.io,
DeepSeek, Claude (Anthropic), Gemini (Google), ChatGPT (OpenAI), Grok (xAI),
Mistral, Pollinations, OpenRouter, z.ai, Kilo, TokenRouter and Cloudflare —
each with its own key.

**Install:** open [Releases](https://github.com/Cheumklang/NTAPI-releases/releases),
download `NTAPI-Setup-x.y.z.exe` (Windows 10/11 64-bit), run it, then go to
**Settings** to add a provider key and pick a model. Only the latest release is kept.

> [!WARNING]
> The installer is unsigned, so Windows SmartScreen may ask you to confirm —
> choose **More info → Run anyway**. Download only from this repository and
> compare the SHA256 listed on the release page.

**Privacy:** chat history, settings and API keys stay on your machine
(`C:\NTAPI`, keys encrypted with Windows DPAPI). Copies of chat history are also
kept in the project folder you pick (`.ntapi-history`) so they can be recovered.
Automatic outbound connections are: an anonymous per-launch id used to count
online users, update checks and sponsor media from GitHub/jsDelivr, and a
USD→THB exchange rate. No analytics, no ad SDKs. See [PRIVACY.md](PRIVACY.md) and
[TERMS.md](TERMS.md).

**Not affiliated** with, endorsed by, or sponsored by any AI provider.

**Created by** Chanathip Cheumklang (Nont) — cheumklang@gmail.com.

---

**ทำด้วยความตั้งใจ เพื่อให้ทุกคนได้เข้าถึง AI 🇹🇭**
