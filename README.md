# Cement Chemistry Quiz — Chm3101 / اختبار كيمياء الأسمنت

Interactive Final 2026 quiz: 24 MCQ + Essay Q2 (Dry vs Wet), Study/Exam modes, timer, separate create/join friend-challenge flows, cryptographically random unambiguous challenge codes, share links, live code-only leaderboard sync (progress and gaps), English interface with Arabic/English explanations.

اختبار تفاعلي لامتحان Final 2026: 24 سؤال اختيار من متعدد + سؤال مقالي، وضع مذاكرة/امتحان، مؤقّت، وإنشاء/دخول منفصلان لتحدي الأصدقاء، وأكواد عشوائية آمنة بحروف وأرقام واضحة، ولينك مشاركة ولوحة منافسة بالتقدم ونقاط الضعف، مع حفظ اختيار اللغة عربي/إنجليزي.

Every question explains in Arabic and English: why the answer is correct, why the other options are wrong, the slide reference, and what to memorize. Answers are unchanged from the exam paper, including the Q4 typo note and Q19 missing-option note (not graded).

كل سؤال مشروح بالعربي والإنجليزي: ليه الإجابة صح، وليه الباقي غلط، ومرجع السلايد، وإيه تحفظه. الإجابات كما هي، بما فيها ملحوظة خطأ Q4 ونقص اختيارات Q19 (لا يُحسب).

## Install as app / التثبيت كتطبيق
- Android/Chrome: open the site → **Install app** button or ⋮ → Install app.
- iPhone/Safari: Share → **Add to Home Screen**.
- Works offline after first load (service worker cache).

## Exam filter / فلتر الامتحانات
Currently published: **Final 2026**. The filter and `EXAMS` registry in `index.html` are structured for future exams (Midterm, past exams) — add a new entry and its question set, then enable its option.

المنشور حاليًا: **Final 2026**. الفلتر وسجل `EXAMS` مجهزان لامتحانات قادمة.

## Run locally / التشغيل محليًا
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
Service workers require http(s) or localhost; opening the file directly still runs the quiz without offline install.

## Publish (GitHub Pages)
Push this folder to a repository, then Settings → Pages → Deploy from branch → `main` / root. No build step and no account/backend to run. Live sync uses MQTT over secure WebSocket to the free public EMQX and HiveMQ brokers (dual-published, retained per player), with AES-GCM payloads keyed from the challenge code; only name/score/progress/time/gap topics are sent, never answers. Public brokers offer no uptime guarantee, so the share-link hash + localStorage remain as fallback.
