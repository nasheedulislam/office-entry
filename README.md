# Office Entry

অফিসে ঢোকা-বের হওয়ার হিসাব রাখার সহজ software। Slide করে ঢোকা, slide করে বের হওয়া — ব্যস।

A simple office entry/exit tracker. Slide right when you arrive, slide left when you leave.

## কী কী আছে / Features

- **একটা sliding control** — পুরো round pill, ডানে slide করলে "ঢুকলাম", বামে slide করলে "বের হলাম"। পুরো slide না করলে entry হয় না, ভুল চাপে হিসাব নষ্ট হয় না
- **নিজে নিজে backup** — Google Keep-এর মতো: entry আগে device-এ জমে, internet পেলেই নিজে নিজে cloud-এ sync হয়। কিছু লিখতে হয় না, Send চাপতে হয় না
- **লেট হিসাব** — নির্ধারিত ঢোকার সময় বসিয়ে দিলে প্রতিদিন কত মিনিট লেট, মাসে মোট কত দিন লেট, সব নিজে নিজে হিসাব হয়
- **মাসের হিসাব** — মোট দিন, লেট দিন, মোট লেট মিনিট এক নজরে
- **Export** — এই সপ্তাহ / এই মাস / সব হিসাব CSV ফাইলে নামানো যায়, print করে PDF report-ও রাখা যায়
- **Offline-এও চলে** — internet না থাকলেও entry জমে, পরে নিজে নিজে sync হয়ে যায়
- **সব device-এ একই হিসাব** — একই Google account দিয়ে website আর app, দুই জায়গাতেই একই হিসাব
- **তথ্য কোথায় আছে** — Settings-এ দেখা যায় হিসাব কোথায় জমছে, মোট কয়টা entry, শেষ sync কখন

- One full-round sliding control: slide right to punch in, slide left to punch out; a partial slide springs back, so accidental taps never record
- Automatic cloud backup, Google Keep style: entries save on-device first and sync when online — nothing to type, nothing to send
- Late tracking against your set entry time, with a monthly summary
- Export this week / this month / everything as CSV, or print a PDF report
- Works offline; same account, same data on web and Android

## Privacy / গোপনীয়তা

- প্রত্যেকে নিজের Google account দিয়ে sign in করে
- প্রত্যেকের হিসাব শুধু তার নিজের account-এর ভিতরেই থাকে — অন্য কেউ দেখতে, পড়তে বা বদলাতে পারে না
- কোনো বিজ্ঞাপন নেই, কোনো tracking নেই, সম্পূর্ণ ফ্রি

- Everyone signs in with their own Google account
- Your entries live under your own account only; nobody else can read or change them
- No ads, no tracking, completely free

## কীভাবে চলে / How it works

- **Website** — `index.html`, একটাই ফাইল। Firebase (Google) দিয়ে sign in আর database, offline sync-সহ
- **Android app** — `android/` ফোল্ডারে source code (Kotlin)
- Backend: Firebase free plan — Auth (Google sign-in) + Firestore, per-user security rules

## বানিয়েছেন / Made by

Nasheedul Islam — নিজের অফিসের হিসাব রাখার দরকার থেকে বানানো, সবার কাজে লাগুক বলে খোলা রাখা হলো।

Built by Nasheedul Islam out of his own need to track office entry times, kept open for everyone.
