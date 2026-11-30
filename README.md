# Le Nghiem Gia Phu · Lê Nghiêm Gia Phú

Mathematics student at the **High School for the Gifted (PTNK), VNU-HCM** (Ho Chi Minh City, Vietnam). I like projects where a transparent model meets imperfect real data: heat–moisture modelling of public spaces, or machine translation for a low-resource language. I plan to study Applied Mathematics, Computer Science and Artificial Intelligence.

---

## Research and modelling

**[Public-Space Cooling Model](https://github.com/lenghiemgiaphu/public-space-cooling-model)** — a heat–moisture balance framework for choosing cooling systems in open-air and semi-open public spaces. Submitted to HiMCM 2026 (Problem B, Team #19386, November 2026).

**Question.** In open or semi-open spaces most cooled air is carried away by ventilation, so electricity or rated capacity says little about the relief people actually get. The project asks how much heat stress is removed *per kWh*, and whether that is the same as the best choice overall.

**Method.** An hourly, quasi-steady, one-zone heat–moisture model with a served sub-zone, run over seven summers of Open-Meteo data (June–August 2020–2026, 7,728 operating hours per venue). It covers four venues (Hanoi bus shelter, Hanoi railway station, Honolulu airport, Sun Devil Stadium) and three systems (fans, medium and large evaporative coolers). People are scored with a team-modified apparent temperature (danger ≥ 38 °C). The 484 configurations are screened on a four-objective Pareto front and ranked with AHP (CR = 0.0038). Robustness checks: 56 one-at-a-time perturbations, a +3 °C warming scenario and 10,000 Monte Carlo draws.

**Main findings**
- Efficiency is not effectiveness: at the bus shelter one fan is about 3× more efficient per kWh than a large evaporative cooler, but removes only about half as many percentage points of danger.
- Climate sets the value of evaporative cooling: a large unit reaches its rated 8 °C drop in 93% of Phoenix operating hours, but only 1.2% in Hanoi, because of the wet-bulb limit.
- Official-model results: danger share at the stadium falls from 66.31% to 50.25% with 40 large evaporative units, and at the railway station from 56.84% to 49.50% with 40 medium units. About half of person-hours stay above the threshold, so hardware must be paired with shade, water and heat monitoring.

**Limits (stated in the repository).** The model is not calibrated against field measurements. The comfort index is internal rather than a clinical standard, prices are placeholders, and the stadium result depends on assumptions about moisture and mixing.

**My role.** Team leader. I formulated the cooling-efficiency and semi-open rail station models, worked on the weather data and references, contributed to the Monte Carlo analysis, and co-wrote the public blog post. Team: Lê Minh, Đỗ Lê Chí Hùng, Trần Hưng Phát.

```text
Open-Meteo hourly weather (2020–2026, 09:00–21:00) + occupancy + venue geometry
                               │
                               ▼
     single-zone heat–moisture balance  ×  cooling system (A / B / C), unit count n
                               │
                               ▼
   danger share and EDH38 per venue  →  4-objective Pareto front  →  AHP ranking
                               │
                               ▼
   56 OAT cases · +3 °C heatwave · Monte Carlo (10,000 draws × 16 configurations)
                               │
                               ▼
                    recommendation for each venue
```

**[Ede–Vietnamese Machine Translation](https://github.com/lenghiemgiaphu/low-resource-ede-vietnamese-nmt)**: a proof-of-concept Ede–Vietnamese translation model for a low-resource language (about 400,000 speakers), built for the PIISE Research Program with Tran Hung Phat.
`facebook/nllb-200-distilled-600M` is fine-tuned with Indonesian (`ind_Latn`) as a proxy source code, because Ede has no NLLB token. The pipeline scrapes public VOV4 articles, normalises Unicode, pairs sentences with Gemini assistance and augments both directions: 408 pairs become 816 samples. Validation loss falls from 4.709 to 2.888 and SacreBLEU reaches 12.46 / 100 (a 30-sentence pilot reached 9.39 and overfitted). Limits are stated in the repository: outputs are fluent but often semantically wrong and repetitive, the Vietnamese side is a silver-standard label set with no native-speaker validation, and speech synthesis is planned, not built.

---

## Software

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [AI-Powered EdTech Web](https://github.com/lenghiemgiaphu/stem-exam-practice-web) · [link](https://labluyen.vercel.app/#/) | Exam-prep platform for high-school Mathematics, English, Physics, Chemistry and Biology: four question types, timed mock exams, AI quiz generation, live quiz battles (Next.js) | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Vercel AI SDK, Google Gemini (server proxy), Firebase Auth, Upstash Redis và Supabase. |
| [Screen Translator](https://github.com/lenghiemgiaphu/desktop-screen-translator) | Windows tray tool: hotkey region capture, Tesseract OCR, and translation through a fuzzy-matched local glossary with Google Translate as fallback. | Python, PyQt5, Tesseract, deep-translator |
| [LifeAssist CPR](https://github.com/lenghiemgiaphu/lifeassist-cpr) · [link](https://lifeassist-cpr-pi.vercel.app/) | Team AI coach for CPR practice: counts chest-compression rate and checks arm posture in real time from one camera, running in the browser with no video uploaded. Bilingual (VI/EN) with a 3D coach avatar and voice cues. | React 19, TypeScript, Vite, MediaPipe (Pose + Hand), Three.js, PWA |
