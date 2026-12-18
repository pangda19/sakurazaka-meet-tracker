# sakurazaka-meet-tracker
Sakurazaka46 Online Meet &amp; Greet Tracker for Buddies

เว็บช่วยจัดตารางออนไลน์มีต คำนวณค่าใช้จ่าย และเขียน Meet Report (ไทย / English / 日本語)

- เว็บจริง (GitHub Pages): https://pangda19.github.io/sakurazaka-meet-tracker/
- Repository: https://github.com/pangda19/sakurazaka-meet-tracker
- Branch ทดสอบ: https://github.com/pangda19/sakurazaka-meet-tracker/tree/v2-development
- เวอร์ชันใน branch ทดสอบ: **v2.7** — 16th Single『愛MUST BE』

## 1. แผนการพัฒนาและเผยแพร่

| Branch / Environment | ใช้ทำอะไร |
| --- | --- |
| `main` + GitHub Pages | เว็บจริงสำหรับผู้ใช้ |
| `v2-development` + Vercel Preview | แก้ไขและทดสอบก่อนเผยแพร่จริง |

**อย่าเปลี่ยน GitHub Pages publishing source เป็น `v2-development`.** คงการเผยแพร่เว็บจริงจาก `main` ไว้ ไม่ต้องย้ายโดเมนเว็บจริงไป Vercel

Branch ทดสอบเก็บ v2.7 ซึ่งยังเป็น HTML แบบไฟล์เดียวที่ทดสอบฟังก์ชันแล้ว ก่อน Merge ควรทดสอบบนมือถือและ Desktop จริง (ดูข้อ 4) และตรวจการย้ายข้อมูลจากเวอร์ชันเดิม

## 2. ตั้งค่า Vercel เพื่อเปิดเว็บทดสอบบนมือถือ (ทำครั้งแรก)

1. เปิด https://vercel.com/new แล้วเข้าสู่ระบบด้วย GitHub
2. เลือก **Add New → Project** / Import Git Repository
3. เลือก repository `pangda19/sakurazaka-meet-tracker` แล้วกด **Import** หากไม่เห็น repository ให้ติดตั้ง/อนุญาต Vercel GitHub App เฉพาะ repository นี้ก่อน
4. ตั้งค่า Project ดังนี้

   | Setting | Value |
   | --- | --- |
   | Project Name | sakurazaka-meet-tracker (หรือชื่อทดสอบที่ Vercel อนุญาต) |
   | Framework Preset | Other |
   | Root Directory | `./` |
   | Build Command | เปิด Override และเว้นว่าง (ไม่ต้อง build) |
   | Output Directory | `.` หรือค่าเริ่มต้นของ Other (root) |
   | Install Command | ไม่ต้องกำหนด (ไม่มี package.json / dependencies) |
   | Environment Variables | ไม่มี |

5. กด **Deploy** การ deploy ครั้งแรกของโปรเจกต์อาจเป็น `main` บนโดเมน Vercel ของโปรเจกต์เอง ไม่ได้เปลี่ยนเว็บ GitHub Pages
6. ไปที่ **Deployments** ของโปรเจกต์ สร้าง deployment จาก Git reference `v2-development` (ถ้า branch ยังไม่ปรากฏ ให้ใช้เมนูสร้าง Deployment จาก Git reference หรือ Push commit ใหม่เข้า branch หลังเชื่อม GitHub แล้ว) โดยให้ branch นี้เป็น Preview ไม่ใช่ Production Branch
7. เมื่อ Deployment เป็น **Ready** ให้เปิดลิงก์ของ Branch Preview (ไม่ใช่ลิงก์ GitHub tree หรือ URL ของ main) บนมือถือ
8. หาก Preview ต้องล็อกอิน ให้ใช้บัญชี Vercel ที่มีสิทธิ์เข้าถึงโปรเจกต์บนมือถือ หรือปรับ Deployment Protection ตามความต้องการอย่างระมัดระวัง โดยไม่จำเป็นต้องเปิด Preview ให้ทุกคน

ตัวอย่างรูปแบบของ URL: `<project>-git-v2-development-<account>.vercel.app` (URL จริงต้องดูจาก Vercel หลัง Deploy แล้ว) URL แบบ branch จะตาม commit ล่าสุดของ branch ขณะที่ URL แบบ commit จะคงอยู่กับ commit นั้น

เอกสารทางการ:
- [Vercel: Deploying Git repositories](https://vercel.com/docs/git)
- [Vercel: Build settings for static projects](https://vercel.com/docs/builds/configure-a-build#skip-build-step)
- [Vercel: Deployments / manual Git reference](https://vercel.com/docs/deployments)
- [Vercel: Generated branch and commit URLs](https://vercel.com/docs/deployments/generated-urls)
- [GitHub Pages: Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 3. วิธีอัปเดตครั้งต่อไป

### ผ่าน GitHub / ผู้ช่วยเขียนโค้ด

1. แก้ไฟล์บน `v2-development` เท่านั้น แล้ว Commit/Push
2. Vercel จะสร้าง Preview ใหม่จาก commit นั้น หากเชื่อม GitHub เรียบร้อย
3. เปิด **branch preview URL เดิม** บนมือถือและทดสอบ
4. เมื่อทดสอบผ่าน ให้สร้าง Pull Request จาก `v2-development` ไป `main`
5. ตรวจ diff ว่าไม่มีข้อมูลส่วนตัวหรือไฟล์ที่ไม่ต้องการ แล้ว Merge ด้วยตัวเอง
6. GitHub Pages จะเผยแพร่เวอร์ชันใหม่ตามการตั้งค่าเดิม รอ deploy เสร็จก่อนเปิดเว็บจริง
7. ก่อนเริ่มงานรอบถัดไป ให้ sync branch ทดสอบกับ main (อย่า force push)

ถ้าใช้ Git ในเครื่อง:

```bash
git clone https://github.com/pangda19/sakurazaka-meet-tracker.git
cd sakurazaka-meet-tracker
git switch v2-development
git pull --ff-only origin v2-development
# แก้ไฟล์ที่เกี่ยวข้อง แล้วตรวจ git diff
git add index.html README.md translations.csv
git commit -m "Update meet tracker"
git push origin v2-development
```

## 4. Checklist ก่อน Merge

- [ ] เปิดบน iPhone Safari, Android Chrome, Desktop และเช็ก Light/Dark Mode
- [ ] กรอกใบสมัครแล้ว refresh / ปิดแท็บ / เปิด URL เดิมอีกครั้ง ข้อมูลยังอยู่
- [ ] ทดสอบแถวรอผล, ได้ทั้งหมด, ไม่ได้ทั้งหมด, ได้บางส่วน และการเพิ่มหลายรอบ
- [ ] ตรวจรอบ 1 จำกัด 3 ใบ, รอบ 2 จำกัด 9 ใบ, รอบ 3 ขึ้นไปจำกัด 15 ใบต่อเมมเบอร์/บุ; ยอดรวม 45/135/225 ใบเตือนเมื่อเกินโดยไม่ลบข้อมูล
- [ ] ตารางแนวนอน/แนวตั้ง, ซ่อนวันและบุ, ค่าเริ่มต้นตามผลที่กรอก, เวลาตามภาษา
- [ ] ค่า CD ปกติคูณใบที่ได้จริง; Type A–D คูณจำนวนที่สมัครแม้ไม่ได้ใบ; ราคา 1200/2000 เยนแก้ได้ รวมค่าจัดส่งและแปลงสกุลเงิน
- [ ] ทดสอบการแก้ชื่อเมมเบอร์/Emoji Picker, PNG ภาษาไทย/ญี่ปุ่น/อังกฤษ และการบันทึกหรือแชร์ภาพบนโทรศัพท์
- [ ] ทดสอบข้อมูล localStorage จากเวอร์ชันเดิมบน origin ทดสอบด้วยข้อมูลจำลอง และเช็กว่า booking เก่าไม่ได้ถูกเปลี่ยนวันหรือหาย
- [ ] ตรวจคำแปล 3 ภาษา รวมถึงชื่อเมมเบอร์และตารางวันมีต

### ข้อควรระวังเรื่องข้อมูล

ข้อมูลการลงมีตเก็บใน `localStorage` ของเบราว์เซอร์ ไม่ได้อยู่บน Server; Vercel และ GitHub Pages เป็น origin ต่างกัน จึงไม่ใช้ข้อมูลร่วมกัน (การทดสอบ Preview จะเริ่มจากข้อมูลของ Preview เอง) ให้ใช้ **URL แบบ branch เดิม** หากต้องการทดสอบการเก็บข้อมูลข้าม deploy; URL แบบ commit ที่เปลี่ยน hostname อาจไม่เห็นข้อมูลเดิม

เมื่อปล่อยเว็บจริง ให้คง URL GitHub Pages และคง compatibility ของ storage เดิม `sakura_miit_storage_16th`, `sakura_miit_storage_v2`, `sakura_miit_storage_v3`, `sakura_miit_storage_v4`. ห้ามเปลี่ยน key/ล้างข้อมูลโดยไม่มี migration และอย่าใช้ browser storage ของผู้ใช้จริงทดสอบแบบทำลายข้อมูล. Report เป็นฉบับชั่วคราว ไม่เก็บข้อความและรูป Report เมื่อ refresh.

## 5. เมื่อซิงเกิลใหม่ประกาศ

**v2.7 ยังใช้ข้อมูลซิงเกิลที่ 16 ใน index.html; ยังไม่ได้แยกเป็น singles.json หรือ members.json.** ห้ามเปลี่ยนวันที่/ชื่อซิงเกิลเดิมทับข้อมูลที่ User บันทึกไว้ก่อนจัดการ migration.

สิ่งที่ต้องอัปเดตหลังประกาศอย่างเป็นทางการ:

| ข้อมูล | ตำแหน่งปัจจุบันใน v2.7 / สิ่งที่ต้องทำ |
| --- | --- |
| ชื่อ/เลขซิงเกิล | `COPY["base.appSubtitle"]`, `TRANSLATIONS.*.appSubtitle`, HTML fallback และ meta OG/Twitter |
| วันมีตปกติ | `TRANSLATIONS.*.defaultDates` (มีทั้ง 3 ภาษา) กำหนดวันที่ ISO `YYYY-MM-DD` ให้ตรงกัน |
| วัน Type A–D | ปัจจุบันผู้ใช้กรอกเองใน `specialDay.date`; ตั้งวันเริ่มต้นจาก config เมื่อทราบประกาศ |
| เวลา/จำนวนบุ | `BOO_TIMES`, `TYPE_TIMES` (โค้ดเดิมเก็บเป็นเวลาไทยและแปลง JST เมื่อแสดงผล) |
| เมมเบอร์/สี | `MEMBERS`, `memberColors` (อย่าลบความสามารถในการแสดง booking เดิมของผู้ที่แกรด) |
| ราคา/ข้อจำกัดรอบ | `normalizeData` default ราคา, `roundLimit`, `costTotals`; ตรวจประกาศใหม่ก่อนเปลี่ยน |
| รูปโปรไฟล์ | ยังไม่มีรูป Default; เตรียม `assets/members/` เช่น `ishimori-rika.webp` ขนาดประมาณ 400×400 ใช้รูปที่ได้รับอนุญาต แล้วเพิ่ม mapping และ fallback รูป |
| คำแปล | `translations.csv` เป็นตารางสำหรับแก้ไข 150 ข้อความ; ต้องนำค่ากลับเข้า `const COPY` ใน `index.html` (ไม่ได้โหลด CSV อัตโนมัติ) เก็บ key และตัวแปร `{n}`, `{day}` ฯลฯ ไว้ |
| OG image | `og-image.png` และ meta og/twitter — ตรวจให้ตรงกับซิงเกิลและลิงก์เว็บจริง |

### งานที่ควรทำก่อนซิงเกิลที่ 17

- [ ] แยกข้อมูลซิงเกิลเป็น config เช่น `data/singles.json` (ID คงที่, title, วันมีต 6 วัน, วัน Type A–D, ราคา/เงื่อนไข)
- [ ] แยก CSS/JS, รายชื่อ/สี/รูปเมมเบอร์ และคำแปลออกจาก HTML เมื่อพร้อม
- [ ] จัดระบบเก็บ/สลับซิงเกิลโดยใช้ ID ของซิงเกิล และย้ายข้อมูลเดิมไปเป็น 16th โดยไม่เขียนทับวันที่, จำนวนใบ, ชื่อซิงเกิล หรือค่าใช้จ่ายเดิม (ปัจจุบัน `normalizeData`, `newSingle`, `setLang` ยังอ้างอิงชื่อ/วันของ 16th)
- [ ] เพิ่มซิงเกิลใหม่โดยให้ User ย้อนกลับไปดูซิงเกิลเก่าได้
- [ ] อัปเดตจากประกาศทางการเท่านั้น แล้วทดสอบบน Vercel Preview ก่อน Merge

## 6. ไฟล์ใน repository

- `index.html` — เว็บ static เวอร์ชันที่กำลังทดสอบ (HTML / CSS / JS อยู่ในไฟล์เดียว)
- `translations.csv` — คำศัพท์ไทย อังกฤษ ญี่ปุ่นสำหรับผู้ดูแลเว็บ
- `og-image.png` — ภาพแชร์ลิงก์เดิม
- `README.md` — คู่มือการดูแลและเผยแพร่

ไม่ต้องติดตั้ง dependency เพื่อเปิดหน้าเว็บ สามารถเปิดผ่านเว็บเซิร์ฟเวอร์ local เช่น `python3 -m http.server 8000` แล้วไปที่ http://localhost:8000/ (ข้อมูลบน localhost จะไม่แชร์กับเว็บจริง)
