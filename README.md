# NeonHands iPad Standalone Version

ไม่ต้อง build ไม่ต้อง npm install เปิดบน iPad ได้เลย!

## 🚀 วิธีใช้บน iPad (3 วิธี)

### วิธีที่ 1: Netlify Drop (ง่ายที่สุด)
1. เปิด Safari บน iPad → ไปที่ [netlify.com](https://netlify.com)
2. ลงชื่อเข้าใช้ (ใช้ Google/Email ฟรี)
3. ลากไฟล์ `index.html` ไปวางในช่อง "Drag and drop your site folder here"
4. ได้ URL ทันที (เช่น `https://neonhands-abc123.netlify.app`)
5. เปิด URL บน iPad Safari → Allow Camera → เล่นได้เลย

### วิธีที่ 2: GitHub Pages
1. สร้าง GitHub repo ใหม่บน Safari iPad (github.com)
2. Upload `index.html` เข้า repo
3. ไปที่ Settings → Pages → Source: main branch
4. ได้ URL `https://yourname.github.io/repo-name`
5. เปิด URL บน iPad

### วิธีที่ 3: รันบนเครื่องใกล้เคียง
ถ้ามี Mac/PC เครื่องอื่นในบ้าน:
```bash
# บน Mac/PC
cd neon-hands-ipad
python3 -m http.server 8000
```
แล้วบน iPad เปิด `http://[ip-address]:8000`

## ⚠️ สิ่งสำคัญบน iPad Safari

1. **ต้องใช้ HTTPS** — กล้องจะไม่ทำงานบน HTTP ธรรมดา (ยกเว้น localhost)
   - Netlify/GitHub Pages ให้ HTTPS ฟรี ✅

2. **อนุญาตกล้อง** — เมื่อเปิดครั้งแรก Safari จะถามให้ Allow Camera
   - ถ้าบล็อกไปแล้ว: ไปที่ Settings → Safari → Camera → Allow

3. **เปิดเสียง** — แตะปุ่ม "TAP TO START" ก่อน (iOS ต้องการ user gesture ก่อนเล่นเสียง)

4. **Add to Home Screen** (แนะนำ):
   - แตะ Share button → "Add to Home Screen"
   - จะเปิดแบบ fullscreen ไม่มี address bar

## 🎮 วิธีเล่น

| ท่า | ทำยังไง | เสียง |
|-----|---------|-------|
| 👊 **Kick** | กำมือ แล้วต่อยลง | Kick drum |
| ☝️ **Hihat** | ชี้นิ้วชี้ แล้วตบลง | Hihat |
| 🙂 **Bass** | พยักหน้าลงเร็ว ๆ | Bass |

- ทำท่าให้เห็นชัดในกล้อง
- ระบบจะ detect มือ + หน้าพร้อมกัน
- Cooldown 150ms ต่อท่า (ป้องกัน spam)

## 🔧 ถ้าไม่ทำงาน

| ปัญหา | แก้ไข |
|-------|--------|
| กล้องไม่ติด | เช็ค Settings → Safari → Camera → Allow |
| ไม่มีเสียง | แตะหน้าจออีกครั้ง / เช็ค silent switch iPad |
| Tracking ไม่ติด | ถอยหลังให้เห็นมือทั้ง 2 ข้าง + หน้า |
| Lag | ปิดแอปอื่น ลดแสงสว่างช่วย tracking |

## 📝 ข้อแตกต่างจาก React Version

| Feature | iPad Standalone | React Version |
|---------|-----------------|-----------------|
| Build | ไม่ต้อง | ต้อง npm install |
| Audio | Synthesized (Tone.js) | WAV files |
| Visual | Canvas 2D | PixiJS |
| PWA | ใช้ได้ผ่าน Add to Home Screen | vite-plugin-pwa |
| Phase | MVP 1-3 | MVP 1-3 (พร้อมต่อ Phase 4-5) |

## 🎯 ถ้าอยากต่อยอด

เมื่อมี Desktop แล้ว ให้ใช้ **React version** (`neon-hands-mvp.zip`) ต่อใน Codex:
- Phase 4: PixiJS visual FX
- Phase 5: Record/Export
- Phase 6: เพิ่ม gesture อื่น ๆ
