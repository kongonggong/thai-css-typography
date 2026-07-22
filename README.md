# Thai CSS Typography

คู่มือ CSS และ Tailwind สำหรับแสดงผลข้อความภาษาไทยในเว็บที่สร้างด้วย AI ให้สระและวรรณยุกต์ซ้อนกันอย่างถูกต้อง พร้อมลดปัญหาตัวอักษรลอย ระยะห่างผิดปกติ และข้อความถูกตัดกลางพยางค์

## ไฟล์ในโปรเจกต์

- `AGENTS.md` — กฎสำหรับ coding agent เช่น Codex, Cursor, Windsurf และ Cline
- `thai-typography/SKILL.md` — กฎชุดเดียวกันในรูปแบบ Claude Skills

## วิธีใช้กับ Codex, Cursor, Windsurf และ Cline

1. คัดลอก `AGENTS.md` ไปไว้ที่ root ของโปรเจกต์เว็บ
2. เปิดโปรเจกต์นั้นด้วย coding agent ที่ใช้งาน
3. สั่งให้ agent สร้างหรือแก้หน้าเว็บที่มีภาษาไทย โดยระบุ `lang="th"` ให้กับหน้าเว็บหรือ element ที่เกี่ยวข้อง
4. ก่อนส่งงาน ให้ agent ตรวจ CSS/Tailwind ตาม checklist ใน `AGENTS.md`

ตัวอย่าง prompt:

```text
สร้าง hero section ภาษาไทยด้วย Tailwind และตรวจ typography ตาม AGENTS.md
ห้ามให้สระหรือวรรณยุกต์แยกจากพยัญชนะ และต้องรองรับหน้าจอมือถือ
```

## วิธีใช้เป็น Claude Skill

คัดลอกโฟลเดอร์ `thai-typography` ไปยังตำแหน่ง Skills ที่ Claude รองรับ โดยคงชื่อไฟล์ `SKILL.md` ไว้ จากนั้นเรียกใช้เมื่อสร้าง ตรวจ หรือแก้ CSS/Tailwind ที่มีข้อความภาษาไทย

ตัวอย่าง prompt:

```text
ตรวจ component นี้ด้วย skill thai-typography และแก้ Tailwind class
ที่ทำให้ข้อความภาษาไทยแสดงผลผิดปกติ
```

## Before / After

### Before — รูปแบบที่มักเกิดจากการใช้กฎของภาษาอังกฤษกับข้อความไทย

```html
<h1 class="hero-title">เริ่มต้นสิ่งใหม่วันนี้</h1>
<p class="article">ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ</p>
```

```css
.hero-title,
.article {
  font-family: "Inter", sans-serif; /* ไม่มีฟอนต์ไทยที่ระบุชัดเจน */
  letter-spacing: -0.03em;          /* สระและวรรณยุกต์อาจดูหลุด */
  line-height: 1.1;                 /* พื้นที่แนวตั้งแคบเกินไป */
  text-align: justify;              /* ช่องว่างอาจถูกยืดผิดปกติ */
  word-break: break-all;            /* อาจตัดกลางกลุ่มอักษรไทย */
}
```

ผลที่อาจพบ: สระหรือวรรณยุกต์ดูแยกจากพยัญชนะ บรรทัดชิดกันเกินไป และช่องว่างในย่อหน้าไม่สม่ำเสมอ

### After — กำหนดกฎสำหรับภาษาไทยโดยตรง

```html
<h1 lang="th" class="hero-title">เริ่มต้นสิ่งใหม่วันนี้</h1>
<p lang="th" class="article">ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ</p>
```

```css
:lang(th) {
  font-family: "IBM Plex Sans Thai", "Noto Sans Thai", sans-serif;
  letter-spacing: normal;
  word-spacing: normal;
  text-align: left;
  word-break: normal;
  overflow-wrap: break-word;
  line-height: 1.7;
}

h1:lang(th) {
  line-height: 1.4;
}
```

ผลลัพธ์: สระและวรรณยุกต์วางตำแหน่งสัมพันธ์กับพยัญชนะได้ดีขึ้น มีพื้นที่ระหว่างบรรทัดเพียงพอ และตัดบรรทัดได้เหมาะสมกว่า

### Before / After สำหรับ Tailwind

```html
<!-- Before -->
<h1 class="font-sans text-5xl font-bold tracking-tight leading-none">
  เริ่มต้นสิ่งใหม่วันนี้
</h1>

<!-- After -->
<h1
  lang="th"
  class="font-thai text-5xl font-bold tracking-normal leading-[1.4]"
>
  เริ่มต้นสิ่งใหม่วันนี้
</h1>
```

## ตัวอย่าง CSS

```css
:root {
  --font-latin: "Inter", system-ui, sans-serif;
  --font-thai: "IBM Plex Sans Thai", "Noto Sans Thai", sans-serif;
}

:lang(th) {
  font-family: var(--font-thai);
  letter-spacing: normal;
  word-spacing: normal;
  word-break: normal;
  overflow-wrap: break-word;
  line-height: 1.7;
}

h1:lang(th),
h2:lang(th),
h3:lang(th) {
  line-height: 1.4;
}
```

```html
<html lang="th">
  <body>
    <h1>ออกแบบประสบการณ์ที่อ่านง่ายสำหรับทุกคน</h1>
    <p>ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ</p>
  </body>
</html>
```

## ตัวอย่าง Tailwind

อย่าใส่ `tracking-tight`, `tracking-wide` หรือ `tracking-widest` ให้ element ที่มีข้อความไทย

```html
<!-- ไม่ควรใช้: tracking-tight อาจรบกวนสระและวรรณยุกต์ -->
<h1 lang="th" class="text-5xl font-bold tracking-tight leading-tight">
  เริ่มต้นสิ่งใหม่วันนี้
</h1>

<!-- ควรใช้: ระยะตัวอักษรปกติและ line-height ที่มีพื้นที่เพียงพอ -->
<h1
  lang="th"
  class="font-thai text-5xl font-bold tracking-normal leading-[1.4]"
>
  เริ่มต้นสิ่งใหม่วันนี้
</h1>

<p lang="th" class="font-thai tracking-normal leading-[1.7] break-words">
  เนื้อหาภาษาไทยควรอ่านง่ายและไม่ตัดสระหรือวรรณยุกต์ออกจากพยัญชนะ
</p>
```

ตัวอย่างตั้งค่า font ใน `tailwind.config.js`:

```js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        thai: ['"IBM Plex Sans Thai"', '"Noto Sans Thai"', "sans-serif"],
      },
    },
  },
};
```

## Checklist ก่อนส่งงาน

- ตั้ง `lang="th"` บน `<html>` หรือ element ที่มีข้อความไทย
- ไม่ใช้ `letter-spacing` หรือ Tailwind `tracking-*` กับข้อความไทย ยกเว้น `tracking-normal`
- ใช้ `line-height` อย่างน้อยประมาณ `1.4` สำหรับหัวข้อ และ `1.6–1.8` สำหรับเนื้อหา
- ระบุฟอนต์ที่รองรับภาษาไทย เช่น IBM Plex Sans Thai, Noto Sans Thai, Sarabun, Prompt หรือ Kanit
- ไม่ใช้ `text-align: justify`, `word-spacing` หรือ `word-break: break-all`
- ใช้ `overflow-wrap: break-word` หรือ Tailwind `break-words` เมื่อจำเป็น

ข้อความสำหรับทดสอบการซ้อนสระและวรรณยุกต์:

```text
ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ
```
