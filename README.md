<div align="center">

# 🗳️ Voter Extractor

### বাংলা ভোটার PDF → `voters.json` 📄➡️🧾

Android ফোনের **Termux** দিয়েই চলবে 📱 — কম্পিউটার লাগবে না 💻❌

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Termux](https://img.shields.io/badge/Termux-Android-black?logo=android&logoColor=green)
![Output](https://img.shields.io/badge/Output-JSON-orange)

</div>

---

## ✨ এই টুল কী করে?

`voters.zip`-এর ভেতরের বাংলা ভোটার PDF পড়ে 📖 সব রেকর্ড একটি `voters.json` ফাইলে সাজিয়ে দেয় ✅

---

## ⚡ দ্রুত শুরু (শুধু কপি-পেস্ট)

> প্রথমবার সেটআপের জন্য Termux-এ নিচের **৩টি ব্লক** একটার পর একটা চালান 👇

**1️⃣ Storage Permission + প্যাকেজ ইনস্টল**

```bash
termux-setup-storage
pkg update -y && pkg upgrade -y
pkg install python git unzip -y
```

**2️⃣ কোড ডাউনলোড**

```bash
cd ~
git clone https://github.com/jsfahad700-collab/pdf-ocr-tools-.git
cd ~/pdf-ocr-tools-
```

**3️⃣ লাইব্রেরি ইনস্টল**

```bash
python -m pip install pypdf
python -m pip install rapidfuzz
```

> 💡 `rapidfuzz` ইনস্টল না হলেও সমস্যা নেই — টুল সেটা ছাড়াই চলবে।

---

## 📂 ZIP ফাইল কোথায় রাখবেন?

ফোনের Internal Storage-এ **Votar** নামে একটি ফোল্ডার বানান, তারপর ফাইলটি ওই ফোল্ডারে রাখুন এবং নাম দিন ঠিক:

```text
voters.zip
```

```text
📱 Internal storage/
└── 📁 Votar/
    └── 📦 voters.zip
```

ফাইল ঠিক জায়গায় আছে কি না দেখুন 🔍

```bash
ls -lh ~/storage/shared/Votar/voters.zip
```

ফাইলের নাম দেখালে ✅ ঠিক আছে। না দেখালে ❌ নিচের **সমস্যা সমাধান** অংশ দেখুন।

---

## ▶️ টুল চালান

```bash
cd ~/pdf-ocr-tools- && python voter_extractor.py
```

⏳ কাজ শেষ না হওয়া পর্যন্ত অপেক্ষা করুন। স্ক্রিন বন্ধ করবেন না এবং Termux ব্যাকগ্রাউন্ডে পাঠাবেন না।

> 🔋 **টিপস:** বড় ফাইল হলে চার্জে রাখুন এবং Termux খোলা রাখুন।
### 🚀 আরও দ্রুত চালাতে (গুরুত্বপূর্ণ)

| | করণীয় |
|---|---|
| 🔌 | ফোন **চার্জে** রাখুন, **Battery Saver বন্ধ** করুন (চালু থাকলে Android CPU ধীর করে দেয়) |
| 🔒 | স্ক্রিপ্ট নিজে থেকেই `termux-wake-lock` নেয়, তাই Termux ব্যাকগ্রাউন্ডে গেলেও ধীর হয় না। তবুও Termux খোলা রাখুন |
| 🧵 | ডিফল্টে ৬টি Core ব্যবহার হয় (ফোনে ৬টির কম থাকলে যতটা আছে) |
| 🔥 | ফোন বেশি গরম বা হ্যাং হলে Core কমান: `WORKERS=4 python voter_extractor.py` |
| ⚡ | বেশি Core চালাতে চাইলে: `WORKERS=8 python voter_extractor.py` |
| 6️⃣ | স্বাভাবিক চালালে সবসময় ৬টিই থাকবে: `python voter_extractor.py` |

> 💡 কোন সংখ্যায় সবচেয়ে দ্রুত হয় তা ফোনভেদে আলাদা। `4`, `6`, `8` দিয়ে একবার করে দেখে নিন।

---

## 📊 লাইভ ড্যাশবোর্ড

চলার সময় Termux-এ একটি স্থির (স্ক্রিনে এক জায়গায় থাকা) ড্যাশবোর্ড দেখাবে 👇

```text
╔═══════════════════════════════════════════╗
║ VOTER EXTRACTOR          6 CORE 06:40 [|] ║
╠═══════════════════════════════════════════╣
║ PDF 175/683 (25%)  Unique 106,481         ║
║ Speed 0.4/s ETA 18:51 Failed 0            ║
╠═══════════════════════════════════════════╣
║ > 882084_com_1338_female_75_...       77% ║
║ > 882084_com_1380_male_78_...         75% ║
║ + 882085_com_353_male_20_...         100% ║
╠═══════════════════════════════════════════╣
║ Done: 882085_com_326_female_19... (+326)  ║
╚═══════════════════════════════════════════╝
```

- 📈 মোট অগ্রগতির শতাংশ
- 📄 কতটি PDF শেষ, মোট ইউনিক ভোটার, গতি, ETA ও Failed সংখ্যা
- ⚙️ চলমান প্রতিটি PDF-এর লাইভ ০→১০০%
- 📱 ফোনের স্ক্রিনের মাপ অনুযায়ী ড্যাশবোর্ড নিজে থেকে ছোট-বড় হয়, তাই লাইন ভেঙে এলোমেলো হয় না

> 💡 ভালো দেখতে Termux-এর ফন্ট সাইজ একটু ছোট রাখুন (স্ক্রিনে দুই আঙুল দিয়ে চিমটি কাটুন) বা ফোন আড়াআড়ি (landscape) করুন।

---

## 🗂️ একাধিক ফোল্ডার (জেলা/এলাকা) একসাথে

`voters.zip`-এর ভেতরে যত খুশি ফোল্ডার রাখতে পারেন (২টা, ৩টা বা আরও বেশি) — **প্রতিটি ফোল্ডারের জন্য আলাদা JSON** তৈরি হবে, নাম হবে **ফোল্ডারের নামেই** 👇

```text
📦 voters.zip
├── 📁 কক্সবাজার-২/   → 🧾 কক্সবাজার-২.json   (ভেতরে সাব-ফোল্ডার থাকলেও একটাই)
├── 📁 কক্সবাজার-৩/   → 🧾 কক্সবাজার-৩.json
└── 📄 (ফোল্ডারের বাইরের PDF)  → 🧾 voters.json
```

- 🔒 প্রতিটি ফোল্ডারের ডুপ্লিকেট হিসাব **আলাদা** — এক ফোল্ডারের ভোটার অন্য ফোল্ডারের JSON-এ কমে যায় না
- 📝 সব ফোল্ডারের সন্দেহজনক লেখা **একটাই** `suspect_report.txt`-এ আসে (প্রতি লাইনে `ফোল্ডার/ফাইল.pdf`, পেজ ও ক্রম লেখা থাকে)
- 📦 ফোল্ডারের জায়গায় ZIP-এর ভেতরে আরেকটা ZIP (যেমন `কক্সবাজার-২.zip`) রাখলেও একইভাবে আলাদা JSON হয়
- 🚫 ফাঁকা ফোল্ডারের (কোনো PDF নেই) জন্য JSON তৈরি হয় না

### 🗃️ সাব-ফোল্ডার (ওয়ার্ড) থাকলে প্রতিটির জন্য আলাদা JSON

একটি টপ-ফোল্ডারের (যেমন `UTTARA PASHCHIM`) ভেতরে যদি আরও সাব-ফোল্ডার থাকে (যেমন `WARD NO-01 (PART)`, `WARD NO-51(PART)`), তাহলে **প্রতিটি সাব-ফোল্ডারের জন্য আলাদা JSON** তৈরি হবে, নাম হবে **টপ-ফোল্ডারের নাম + ক্রম-সংখ্যা (বাংলায়)** — সাব-ফোল্ডারের নিজের নাম (যেমন `WARD NO-01`) ব্যবহার হয় না, শুধু ক্রম অনুযায়ী ১, ২, ৩... বসে:

```text
📦 voters.zip
└── 📁 UTTARA PASHCHIM/
    ├── 📁 WARD NO-01 (PART)/   → 🧾 UTTARA PASHCHIM ১.json
    └── 📁 WARD NO-51(PART)/    → 🧾 UTTARA PASHCHIM ২.json
```

- 🔢 ক্রম ঠিক হয় সাব-ফোল্ডারের নামের স্বাভাবিক ক্রম (natural order, যেমন নাম্বার অনুযায়ী ছোট থেকে বড়) অনুযায়ী
- 🔒 প্রতিটি সাব-ফোল্ডারের (ওয়ার্ডের) ডুপ্লিকেট হিসাবও **আলাদা** — এক ওয়ার্ডের ভোটার অন্য ওয়ার্ডের JSON থেকে বাদ যায় না
- 📁 টপ-ফোল্ডারে যদি সাব-ফোল্ডার **না থাকে** (শুধু সরাসরি PDF), তাহলে আগের মতোই **একটাই** `<টপ-ফোল্ডারের নাম>.json` হবে — এই নিয়মে কিছু বদলায় না
- 🗃️ সাব-ফোল্ডারের আরও ভেতরে (তৃতীয় লেভেলে) ফোল্ডার থাকলেও সেগুলো তার দ্বিতীয়-লেভেল (ওয়ার্ড) ফোল্ডারের JSON-এর সাথেই যোগ হয়

---

## 📤 ফলাফল কোথায় পাবেন?

`voters.zip` যে ফোল্ডারে আছে, তার ভেতরের **`output`** ফোল্ডারে সব ফলাফল সেভ হয় 🎉 (ফোল্ডার না থাকলে নিজে থেকেই তৈরি হয়)। কাজ শেষে স্ক্রিনে পুরো পথ দেখায়।

```text
📁 Votar/
├── 📦 voters.zip            (আপনার মূল ফাইল)
└── 📁 output/
    ├── 🧾 কক্সবাজার-২.json      ✅ সাব-ফোল্ডার নেই এমন ফোল্ডারের আলাদা JSON
    ├── 🧾 কক্সবাজার-৩.json
    ├── 🧾 UTTARA PASHCHIM ১.json  ✅ সাব-ফোল্ডার (ওয়ার্ড) থাকলে প্রতিটির জন্য আলাদা, ক্রম-সংখ্যা সহ
    ├── 🧾 UTTARA PASHCHIM ২.json
    ├── 📝 suspect_report.txt    ⚠️ সবার সন্দেহজনক লেখা একসাথে
    └── 🖼️ unknown_glyphs.png    🔎 অজানা অক্ষরের ছবি (থাকলে)
```

| ফাইল | কাজ |
|------|-----|
| 🧾 `<ফোল্ডারের নাম>.json` | ওই ফোল্ডারের PDF থেকে পাওয়া সব রেকর্ড (প্রতিটিতে `serial_no` ক্রমিক নং আছে) |
| 📝 `suspect_report.txt` | সন্দেহজনক লেখার রিপোর্ট (ফোল্ডার/ফাইল, **পেজ নম্বর**, ক্রম, ভোটার নং, কারণ) |
| 🖼️ `unknown_glyphs.png` | অজানা অক্ষরের ছবি (শুধু প্রয়োজন হলে তৈরি হয়) |

### 🔎 ভুল লেখা খুঁজে ঠিক করার নিয়ম

1. `suspect_report.txt` খুলুন — প্রতি লাইনে দেখবেন: `ফোল্ডার/ফাইল.pdf | পেজ ৭ | ক্রম ০১২ | ভোটার নং | ফিল্ড | লেখা | কারণ`
2. ওই PDF-এর **৭ নম্বর পেজে ০১২ ক্রমের** ভোটারটি খুলে ভুলটা মিলিয়ে নিন
3. ভুল ধরনের হলে সংশোধন যোগ করে কোড আপডেট করুন

------|-----|
| 🧾 `<ফোল্ডারের নাম>.json` | ওই ফোল্ডারের PDF থেকে পাওয়া সব রেকর্ড (প্রতিটিতে `serial_no` ক্রমিক নং আছে) |
| 📝 `suspect_report.txt` | সন্দেহজনক লেখার রিপোর্ট |
| 🖼️ `unknown_glyphs.png` | অজানা অক্ষরের ছবি (শুধু প্রয়োজন হলে তৈরি হয়) |

> ⚠️ ফাইল না দেখালে ফাইল ম্যানেজার রিফ্রেশ করুন। তবুও না পেলে Termux-এ `ls -lh ~/storage/shared/Votar/output/` চালিয়ে দেখুন।

> 🔤 Termux-এ বাংলা অক্ষর ভেঙে দেখায় (টার্মিনাল জটিল বাংলা যুক্তাক্ষর দেখাতে পারে না), তাই স্ক্রিনের লেখাগুলো **ইংরেজিতে** রাখা হয়েছে। `voters.json` ও `suspect_report.txt`-এর ভেতরের বাংলা সম্পূর্ণ ঠিক থাকে — ফাইল ম্যানেজার বা অন্য অ্যাপে খুললে সুন্দরভাবে দেখা যাবে।

---

## 🎛️ বাড়তি অপশন

| কাজ | কমান্ড |
|-----|--------|
| 📦 নির্দিষ্ট ZIP চালানো | `python voter_extractor.py --zip ~/storage/shared/Votar/যশোর-৬.zip` |
| 📁 আউটপুট অন্য ফোল্ডারে | `python voter_extractor.py --out ~/storage/shared/Votar/output` |
| 🧪 টেস্ট (শুধু প্রথম ১০টি PDF) | `python voter_extractor.py --limit 10` |
| 🧹 ভাঙা লেখার জায়গায় `-` বসানো | `python voter_extractor.py --strict` |

> 💡 `voters.zip` না থাকলে টুল `Votar` বা `ভোটার লিস্ট` ফোল্ডারের প্রথম ZIP নিজে থেকে খুঁজে নেয়। একাধিক অপশন একসাথে দেওয়া যায়।

------|-----|
| 🧾 `voters.json` | PDF থেকে পাওয়া সব রেকর্ড |
| 📝 `suspect_report.txt` | সন্দেহজনক লেখার রিপোর্ট |
| 🖼️ `unknown_glyphs.png` | অজানা অক্ষরের ছবি (শুধু প্রয়োজন হলে তৈরি হয়) |

---

## 🔁 পরের বার চালাতে

সেটআপ একবারই করতে হয়। পরের বার শুধু Termux খুলে এটি দিন 👇

```bash
cd ~/pdf-ocr-tools- && python voter_extractor.py
```

---

## 🔄 কোড আপডেট করতে

```bash
cd ~/pdf-ocr-tools- && git pull
```

---

## 🛠️ সমস্যা সমাধান

<details>
<summary>📦 <b>voters.zip পাওয়া যাচ্ছে না</b></summary>

```bash
termux-setup-storage
ls -lh ~/storage/shared/Votar/
```

- ফাইলের নাম ঠিক `voters.zip` কি না দেখুন (`voters.zip.zip` বা `Voters.zip` হলে চলবে না)
- ফাইলটি `Votar` ফোল্ডারে আছে কি না দেখুন
- Permission চাইলে **Allow** দিন

</details>

<details>
<summary>🐍 <b>ModuleNotFoundError / pypdf নেই</b></summary>

```bash
cd ~/pdf-ocr-tools-
python -m pip install pypdf
```

</details>

<details>
<summary>📁 <b>git clone করার সময় "already exists" দেখাচ্ছে</b></summary>

আবার clone করবেন না। শুধু ফোল্ডারে ঢুকুন:

```bash
cd ~/pdf-ocr-tools-
```

</details>

<details>
<summary>❌ <b>অন্য কোনো Error</b></summary>

Termux-এর পুরো Error লেখাটি কপি করে সহায়তা নিন। চাইলে লগ ফাইলও দেখতে পারেন:

```bash
cat ~/pdf-ocr-tools-/voter_extractor.log
```

</details>

---

## 🔒 Privacy ও নিরাপত্তা

- 🚫 আসল `voters.zip` ও তৈরি `voters.json` **Public GitHub-এ আপলোড করবেন না**
- 📱 ব্যক্তিগত ভোটার ডাটা নিজের ফোনেই সংরক্ষণ করুন
- ⚖️ ডাটা ব্যবহারে প্রযোজ্য আইন ও অনুমতি মেনে চলুন

> `.gitignore` ফাইলে এগুলো আগে থেকেই বাদ দেওয়া আছে ✅

---

## 📁 প্রজেক্ট ফাইল

```text
pdf-ocr-tools-/
├── 🐍 voter_extractor.py   মূল স্ক্রিপ্ট
├── 📋 requirements.txt     লাইব্রেরি তালিকা
├── 📖 README.md            এই নির্দেশিকা
├── 📜 LICENSE
└── 🙈 .gitignore
```

---

## 👨‍💻 ডেভেলপার ও যোগাযোগ

<div align="center">

### 🧑‍💻 Forhad Khandokar

[![Telegram](https://img.shields.io/badge/Telegram-@forhadkhandakar-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/forhadkhandakar)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-+966_55_152_8982-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/966551528982)

| | যোগাযোগ |
|---|---|
| 👤 নাম | Forhad Khandokar |
| ✈️ Telegram | [@forhadkhandakar](https://t.me/forhadkhandakar) |
| 💬 WhatsApp | [+966 55 152 8982](https://wa.me/966551528982) |

📩 কোনো সমস্যা বা পরামর্শ থাকলে মেসেজ করুন!

</div>

---

<div align="center">

**🔗 GitHub:** https://github.com/jsfahad700-collab/pdf-ocr-tools-

⭐ কাজে লাগলে Repository-তে Star দিন!

</div>
