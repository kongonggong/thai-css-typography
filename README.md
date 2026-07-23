<div align="center">

# 🇹🇭 Thai-Vibes (Thai CSS Typography)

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
| Claude Code — แก้ปัญหา typography ภาษาไทยในไฟล์โดยตรง | [`thai-typography-fix/SKILL.md`](thai-typography-fix/SKILL.md) |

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

###  ติดตั้งง่าย สำหรับคนขี้เกียจ 🥱

คัดลอก prompt นี้ไปวางใน Codex หรือ Claude Code ได้เลย:

```text
Install Thai CSS Typography from
https://github.com/kongonggong/thai-css-typography in this project.

- Codex: install the skill at .agents/skills/thai-typography-fix/SKILL.md
  and merge the source AGENTS.md rules into the project-root AGENTS.md.
- Claude Code: install the skill at
  .claude/skills/thai-typography-fix/SKILL.md.
- Preserve existing files: back them up and merge; never overwrite them wholesale.
- Do not modify application source code during installation.
- Verify skill discovery and summarize all added or changed files.
```

เมื่อติดตั้งเสร็จ ใช้ prompt นี้ให้ agent ตรวจและเสนอแผนแก้ก่อนรออนุมัติ:

```text
Use thai-typography-fix to audit Thai typography across this project.
Propose a numbered fix plan, then wait for my explicit approval before editing.
```

### Codex

รันคำสั่งนี้ที่ root ของโปรเจกต์เว็บ:

```bash
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/AGENTS.md -o AGENTS.md

mkdir -p .agents/skills/thai-typography-fix
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/thai-typography-fix/SKILL.md \
  -o .agents/skills/thai-typography-fix/SKILL.md
```

หากโปรเจกต์มี `AGENTS.md` อยู่แล้ว ให้นำเนื้อหาจากไฟล์ใน repository นี้ไปรวมกับกฎเดิมแทนการเขียนทับ

จากนั้นเรียก skill โดยระบุชื่อใน prompt:

```text
Use $thai-typography-fix to audit Thai CSS in src/components.
Propose fixes and wait for my approval before editing.
```

### Cursor, Windsurf และ Cline

คัดลอก `AGENTS.md` ไปไว้ที่ root ของโปรเจกต์ แล้วสั่ง agent เช่น:

```text
Build a Thai Tailwind hero section and follow AGENTS.md typography rules.
Keep vowels and tone marks attached to consonants and support mobile screens.
```

### Claude Skill

Skill นี้ตรวจปัญหาเชิงกล เช่น `tracking-*`, line-height ที่แคบ, `justify`, `break-all`, `lang="th"` ที่หายไป และ underline ที่ไม่มี offset จากนั้นจะแสดงแผนแก้และรอให้ผู้ใช้ approve ก่อนแตะไฟล์เสมอ ส่วนการเลือกฟอนต์หรือการยืนยันว่ามีไฟล์น้ำหนัก bold จริงจะถูกเสนอเป็น `TODO` ให้ตรวจเอง

#### ติดตั้งเฉพาะโปรเจกต์

รันที่ root ของโปรเจกต์ที่ต้องการใช้:

```bash
mkdir -p .claude/skills/thai-typography-fix
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/thai-typography-fix/SKILL.md \
  -o .claude/skills/thai-typography-fix/SKILL.md
```

เหมาะสำหรับแชร์ skill ให้ทุกคนในทีมผ่าน Git โดย commit โฟลเดอร์ `.claude/skills/thai-typography-fix` เข้า repository ของโปรเจกต์

#### ติดตั้งสำหรับผู้ใช้

ใช้ได้กับทุกโปรเจกต์บนเครื่องของผู้ใช้คนปัจจุบัน:

```bash
mkdir -p ~/.claude/skills/thai-typography-fix
curl -fsSL https://raw.githubusercontent.com/kongonggong/thai-css-typography/main/thai-typography-fix/SKILL.md \
  -o ~/.claude/skills/thai-typography-fix/SKILL.md
```

#### วิธีเรียกใช้

เรียกตรวจทั้งโปรเจกต์:

```text
/thai-typography-fix
```

ระบุไฟล์หรือ path ที่ต้องการแก้:

```text
/thai-typography-fix src/components/Hero.tsx
/thai-typography-fix "src/**/*.{tsx,css}"
```

หรือสั่งด้วยภาษาธรรมชาติให้ Claude เรียก skill อัตโนมัติ:

```text
Audit Thai CSS in src/components. Propose fixes for correct vowel and tone-mark
rendering, then wait for my explicit approval before editing any file.
```

หลังตรวจเสร็จ skill จะแสดงรายการแก้แบบมีหมายเลข สามารถตอบ `Approve all proposed changes.` หรืออนุมัติเฉพาะบางหมายเลขได้ เมื่อแก้เสร็จจึงจะสรุปว่าแก้อะไรในไฟล์ใด และรายการใดถูก flag ไว้ให้ตรวจด้วยตนเอง

## กฎสำคัญ

| หัวข้อ | ไม่ควรใช้ | ควรใช้ |
|---|---|---|
| ระยะตัวอักษร | `letter-spacing`, `tracking-tight`, `tracking-wide` | `letter-spacing: normal`, `tracking-normal` |
| ระยะบรรทัด | ค่าแบบหัวข้อ Latin `1.0–1.2` | หัวข้อ `1.4+`, เนื้อหา `1.6–1.8` |
| ฟอนต์ | ฟอนต์ Latin เพียงตัวเดียว | IBM Plex Sans Thai, Noto Sans Thai หรือฟอนต์ไทยอื่น |
| การโหลดฟอนต์ | มีชื่อฟอนต์ไทยใน stack แต่ไม่ได้โหลดไฟล์หรือน้ำหนักที่ใช้ | โหลด family และน้ำหนัก `400`/`500`/`600`/`700` ตามที่ UI เรียกใช้จริง |
| Semantic elements | reset เฉพาะ `p`, `span`, heading | ตรวจ `dt`, `dd`, caption, label, table และ custom component ด้วย |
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

## Troubleshooting

### แก้ tracking แล้ว แต่ข้อความไทยยังห่างผิดปกติ

ตรวจ element จริงใน DevTools อย่าดูเฉพาะ heading หรือ paragraph เพราะ semantic element อื่นอาจไม่อยู่ใน Thai reset:

```html
<!-- Regression example: tracking-widest survives when dt is missing from the reset -->
<dt class="tracking-widest">สรุปผลลัพธ์</dt>
```

```css
/* Baseline only — inspect every text-bearing element in the project */
html:lang(th) :where(dt, dd, figcaption, caption, blockquote) {
  letter-spacing: normal;
  word-spacing: normal;
}
```

Selector list นี้ไม่ใช่รายการที่ครบทุกกรณี ต้องตรวจ computed `letter-spacing` ของ element หรือ component ที่แสดงข้อความไทยจริง

### ระยะห่างถูกแล้ว แต่รูปทรงฟอนต์ยังดูแปลก

ตรวจว่า browser โหลดฟอนต์ไทยจริง ไม่ได้ fallback ไปฟอนต์ของระบบ และโหลดน้ำหนักที่ class ใช้อยู่ เช่น `font-semibold` ต้องมีน้ำหนัก `600`, `font-bold` ต้องมี `700`

ตัวอย่างการจับคู่โดยรักษาบทบาทของฟอนต์ Latin เดิม:

```css
--font-body: "IBM Plex Sans", "IBM Plex Sans Thai", sans-serif;
--font-heading: "Newsreader", "Noto Serif Thai", serif;
```

การเลือกคู่ฟอนต์เป็น design decision ให้ agent เสนอทางเลือกและรอ approve ก่อนเปลี่ยน

## Checklist ก่อนส่งงาน

- [ ] ตั้ง `lang="th"` บนหน้าเว็บหรือ element ที่มีข้อความไทย
- [ ] ไม่ใช้ `tracking-tight`, `tracking-wide` หรือ `tracking-widest`
- [ ] ใช้ line-height อย่างน้อย `1.4` สำหรับหัวข้อ และ `1.6–1.8` สำหรับเนื้อหา
- [ ] ระบุฟอนต์ที่รองรับภาษาไทยอย่างชัดเจน
- [ ] โหลดไฟล์ฟอนต์ไทยและน้ำหนักที่ UI ใช้จริง
- [ ] ตรวจ semantic elements เช่น `dt`, `dd`, `figcaption`, `caption` และ custom components
- [ ] ไม่ใช้ `text-align: justify`, `word-spacing` หรือ `word-break: break-all`
- [ ] ทดสอบทั้งหน้าจอ desktop และ mobile

## ข้อความสำหรับทดสอบ

```text
ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ
```

หากสระ `ั` `ึ` `ื` หรือวรรณยุกต์ `่` `้` ดูแยกจากพยัญชนะ ให้ตรวจ `tracking-*` หรือ `letter-spacing` ก่อน จากนั้นตรวจ `line-height` และ `font-family`

---

## Project policies

[README](README.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) · [MIT License](LICENSE) · [Security](SECURITY.md)
