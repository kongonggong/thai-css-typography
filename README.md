<div align="center">

# Thai CSS Typography

**ให้ AI สร้างเว็บภาษาไทยโดยไม่ทำสระและวรรณยุกต์ลอย**

กฎ CSS และ Tailwind สำหรับ coding agent เพื่อให้ข้อความไทยอ่านง่าย ระยะบรรทัดพอดี และตัดคำอย่างเหมาะสม

![Thai typography](https://img.shields.io/badge/Thai-typography-2563eb)
![CSS and Tailwind](https://img.shields.io/badge/CSS%20%2B%20Tailwind-ready-06b6d4)
![Coding agents](https://img.shields.io/badge/Coding%20agents-ready-22c55e)

[Before / After](#before--after) · [ติดตั้ง](#ติดตั้ง) · [กฎสำคัญ](#กฎสำคัญ) · [ตัวอย่าง](#ตัวอย่างใช้งาน) · [ทดสอบ](#ข้อความสำหรับทดสอบ)

</div>

---

AI มักนำ typography pattern ของภาษาอังกฤษมาใช้กับภาษาไทย เช่น `tracking-tight`, line-height ที่แคบ, `text-align: justify` หรือ `word-break: break-all` ซึ่งอาจทำให้สระและวรรณยุกต์ดูผิดตำแหน่ง บรรทัดชนกัน หรือเกิดช่องว่างไม่สม่ำเสมอ

Repository นี้มีคำแนะนำสองรูปแบบ:

| ใช้กับ | ไฟล์ |
|---|---|
| Codex, Cursor, Windsurf, Cline และ coding agent ที่อ่านกฎโปรเจกต์ | [`AGENTS.md`](AGENTS.md) |
| Claude Skills | [`thai-typography/SKILL.md`](thai-typography/SKILL.md) |

## Before / After

### Before

รูปแบบที่มักเกิดจากการนำกฎของภาษาอังกฤษมาใช้กับข้อความไทยโดยตรง:

```html
<h1 class="hero-title">เริ่มต้นสิ่งใหม่วันนี้</h1>
<p class="article">ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ</p>
```

```css
.hero-title,
.article {
  font-family: "Inter", sans-serif;
  letter-spacing: -0.03em;
  line-height: 1.1;
  text-align: justify;
  word-break: break-all;
}
```

ผลที่อาจพบ:

- สระหรือวรรณยุกต์ดูแยกจากพยัญชนะ
- หัวบรรทัดและท้ายบรรทัดชนกัน
- ช่องว่างในย่อหน้าไม่สม่ำเสมอ
- ข้อความอาจถูกตัดกลางกลุ่มอักษรไทย

### After

ระบุภาษา ฟอนต์ และกฎการจัดบรรทัดสำหรับข้อความไทยโดยตรง:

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

ผลลัพธ์: สระและวรรณยุกต์สัมพันธ์กับพยัญชนะได้ดีขึ้น มีพื้นที่ระหว่างบรรทัดเพียงพอ และตัดบรรทัดได้เหมาะสมกว่า

## ติดตั้ง

### Codex, Cursor, Windsurf และ Cline

รันคำสั่งนี้ที่ root ของโปรเจกต์เว็บ:

```bash
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/AGENTS.md -o AGENTS.md
```

หากโปรเจกต์มี `AGENTS.md` อยู่แล้ว ให้นำเนื้อหาจากไฟล์ใน repository นี้ไปรวมกับกฎเดิมแทนการเขียนทับ

จากนั้นสั่ง agent เช่น:

```text
สร้าง hero section ภาษาไทยด้วย Tailwind และตรวจ typography ตาม AGENTS.md
ห้ามให้สระหรือวรรณยุกต์แยกจากพยัญชนะ และต้องรองรับหน้าจอมือถือ
```

### Claude Skill

คัดลอกโฟลเดอร์ `thai-typography` ไปยังตำแหน่ง Skills ที่ Claude รองรับ โดยคงชื่อ `SKILL.md` ไว้ หรือดาวน์โหลดไฟล์ด้วยคำสั่ง:

```bash
mkdir -p thai-typography
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/thai-typography/SKILL.md \
  -o thai-typography/SKILL.md
```

ตัวอย่าง prompt:

```text
ตรวจ component นี้ด้วย skill thai-typography และแก้ Tailwind class
ที่ทำให้ข้อความภาษาไทยแสดงผลผิดปกติ
```

## กฎสำคัญ

| หัวข้อ | ไม่ควรใช้ | ควรใช้ |
|---|---|---|
| ระยะตัวอักษร | `letter-spacing`, `tracking-tight`, `tracking-wide` | `letter-spacing: normal`, `tracking-normal` |
| ระยะบรรทัด | ค่าแบบหัวข้อ Latin `1.0–1.2` | หัวข้อ `1.4+`, เนื้อหา `1.6–1.8` |
| ฟอนต์ | ฟอนต์ Latin เพียงตัวเดียว | IBM Plex Sans Thai, Noto Sans Thai หรือฟอนต์ไทยอื่น |
| การจัดย่อหน้า | `text-align: justify` | `text-align: left` |
| การตัดบรรทัด | `word-break: break-all` | `overflow-wrap: break-word` |

ตั้ง `lang="th"` บน `<html>` หรือ element ที่มีข้อความไทยเสมอ ไม่เช่นนั้น selector `:lang(th)` จะไม่ทำงาน

## ตัวอย่างใช้งาน

### CSS เริ่มต้น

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

### Tailwind Before / After

```html
<!-- Before: tracking และ line-height แคบเกินไปสำหรับภาษาไทย -->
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

<p lang="th" class="font-thai tracking-normal leading-[1.7] break-words">
  เนื้อหาภาษาไทยควรอ่านง่ายและไม่ตัดสระหรือวรรณยุกต์ออกจากพยัญชนะ
</p>
```

ตั้งค่า `font-thai` ใน `tailwind.config.js`:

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

- [ ] ตั้ง `lang="th"` บนหน้าเว็บหรือ element ที่มีข้อความไทย
- [ ] ไม่ใช้ `tracking-tight`, `tracking-wide` หรือ `tracking-widest`
- [ ] ใช้ line-height อย่างน้อย `1.4` สำหรับหัวข้อ และ `1.6–1.8` สำหรับเนื้อหา
- [ ] ระบุฟอนต์ที่รองรับภาษาไทยอย่างชัดเจน
- [ ] ไม่ใช้ `text-align: justify`, `word-spacing` หรือ `word-break: break-all`
- [ ] ทดสอบทั้งหน้าจอ desktop และ mobile

## ข้อความสำหรับทดสอบ

```text
ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ
```

หากสระ `ั` `ึ` `ื` หรือวรรณยุกต์ `่` `้` ดูแยกจากพยัญชนะ ให้ตรวจ `tracking-*` หรือ `letter-spacing` ก่อน จากนั้นตรวจ `line-height` และ `font-family`
