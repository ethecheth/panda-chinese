# แพนด้าพาพูดจีน (panda-chinese)

เกมฝึกภาษาจีนกลางสำหรับทั้งครอบครัว: เรียนคำศัพท์และประโยคพร้อมพินอิน ความหมายภาษาไทย เสียงอ่าน การฝึกพูด และภารกิจประจำวัน

Family Chinese practice game: learn Mandarin words and sentences with pinyin, Thai meanings, audio, speaking practice and daily missions.

---

## ภาษาไทย

### มีอะไรบ้าง
- 12 ด่าน 99 คำศัพท์ 48 ประโยค (อักษรจีนตัวย่อ พินอิน และความหมายภาษาไทย)
- โหมดเรียนก่อนเล่น: บัตรคำศัพท์และบัตรประโยคที่แยกคำพร้อมพินอินและความหมาย
- เกม: บัตรคำ, ควิซคำศัพท์ 3 แบบ, เรียงคำเป็นประโยค, ฝึกพูด
- ภารกิจประจำวัน, streak, XP, ดาว และปลดล็อกด่านถัดไปเมื่อทำควิซได้ 70% ขึ้นไป
- โปรไฟล์ของสมาชิกแต่ละคนในครอบครัว และอันดับ XP ประจำสัปดาห์
- ตั้งค่าแสดง/ซ่อนพินอิน, เสียงอ่านช้า, เปิดทุกด่าน

### วิธีเปิดใช้
แอปเป็นไฟล์เดียวคือ `index.html` ไม่ต้อง build หรือติดตั้งอะไร
- เปิดไฟล์ `index.html` ในเบราว์เซอร์ได้ทันที หรือ
- เปิด GitHub Pages: ไปที่ Settings > Pages ของ repo นี้ เลือก Deploy from a branch, branch `main`, โฟลเดอร์ `/ (root)` แล้วเปิดลิงก์ที่ GitHub ให้มาบนมือถือ

### สิ่งที่ทำงานต่างจากตอนเปิดใน claude.ai
แอปนี้สร้างเป็น artifact บน claude.ai และใช้ความสามารถบางอย่างของ claude.ai (`window.claude`) ถ้ามี เมื่อเปิดนอก claude.ai โค้ดจะสลับไปใช้ทางสำรองเอง:
- **ซิงก์ข้อมูลกับบัญชี:** ไม่มี ความคืบหน้าเก็บใน `localStorage` ของเบราว์เซอร์เครื่องนั้นเท่านั้น (ล้างข้อมูลเบราว์เซอร์แล้วจะหาย และแต่ละเครื่องแยกกัน)
- **เสียงอ่านของ Claude:** ไม่มี ใช้เสียงภาษาจีนของเครื่องแทน ถ้าเครื่องไม่มีเสียงภาษาจีน (zh-CN) อาจอ่านไม่ได้หรือออกเสียงไม่ถูก
- **ไมค์ฟังเสียงพูด (dictation):** ไม่มี โหมดฝึกพูดจะให้ฟังแล้วพูดตาม จากนั้นให้คะแนนตัวเอง
- ฟอนต์ Mitr และ Noto Sans SC โหลดจาก Google Fonts ต้องต่ออินเทอร์เน็ต

---

## English

### Features
- 12 levels, 99 words, 48 sentences (simplified Chinese, pinyin, Thai meanings)
- Learn-first mode: word cards and sentence cards with per-word pinyin and meanings
- Games: flashcards, 3 kinds of word quiz, sentence tile ordering, speaking practice
- Daily mission, streak, XP, stars; the next level unlocks at 70% or more on the quiz
- A profile for each family member, plus a weekly XP ranking
- Settings: show/hide pinyin, slow voice, open all levels

### How to run
The whole app is one file, `index.html`, with no build step or dependencies.
- Open `index.html` in a browser, or
- Use GitHub Pages: in this repo's Settings > Pages, choose Deploy from a branch, branch `main`, folder `/ (root)`, then open the URL on your phone.

### Differences outside claude.ai
The app was built as a claude.ai artifact and uses claude.ai runtime features (`window.claude`) when they are there. Outside claude.ai the code falls back on its own:
- **Account sync:** not available. Progress is kept in the browser's `localStorage` on that device only.
- **Claude voice:** not available. The device's Chinese (zh-CN) speech voice is used; if the device has none, read-aloud may be silent or wrong.
- **Microphone dictation:** not available. Speaking practice becomes listen, repeat, then rate yourself.
- The Mitr and Noto Sans SC fonts load from Google Fonts, so an internet connection is needed for them.
