# Le Nghiem Gia Phu · Lê Nghiêm Gia Phú

Mathematics student at the **High School for the Gifted (PTNK), VNU-HCM** (Ho Chi Minh City, Vietnam). I like projects where a transparent model meets imperfect real data: low-bit quantization of language models, heat–moisture modelling of public spaces, or machine translation for a low-resource language. I plan to study Applied Mathematics, Computer Science and Artificial Intelligence.

---

## Research and modelling

**[nano-quant-dynamics](https://github.com/lenghiemgiaphu/nano-quant-dynamics)**: Hadamard rotations for 4-bit and 2-bit quantization-aware training<br>
A 19M-parameter Transformer trained from scratch in PyTorch on TinyStories. Adding a block-wise Fast Walsh–Hadamard Transform before fake quantization cuts the W4A4 QAT gap to FP16 from 8.6% to 4.1% (4.91 ± 0.02 vs. 4.72 PPL), lowers mean SwiGLU down-projection kurtosis from 86 to 4.7, and reaches 5.26 PPL at W2A4 (5× smaller weights).

```text
NanoLLM 19M ──(FWHT, B=64)──▶ rotated x, W ──(LSQ QAT)──▶ W4A4 / W2A4
(FP16 base)                                                    │
                                                               ▼
                                   eval: PPL · κ · eRank · cos · λ_max
```

**[public-space-cooling-model](https://github.com/lenghiemgiaphu/public-space-cooling-model)**: heat–moisture cooling optimization for open public spaces<br>
An hourly one-zone heat–moisture balance across seven summers of Open-Meteo data (2020–2026) and four venues, submitted to **HiMCM 2026** (Problem B; team leader). Screens 484 configurations via a four-objective Pareto front and AHP (CR = 0.0038), stress-tested with 56 OAT cases, a +3 °C warming scenario, and 10,000 Monte Carlo draws—reducing Sun Devil Stadium danger share from 66.31% to 50.25%.

**[low-resource-ede-vietnamese-nmt](https://github.com/lenghiemgiaphu/low-resource-ede-vietnamese-nmt)**: proof-of-concept Ede–Vietnamese machine translation<br>
Built for the PIISE Research Program (with Trần Hưng Phát) for a ~400k-speaker language. Fine-tunes `facebook/nllb-200-distilled-600M` with Indonesian (`ind_Latn`) as a proxy source token on 816 augmented sentence pairs scraped from VOV4, cutting validation loss from 4.709 to 2.888 (SacreBLEU 12.46).

---

## Software

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [LabLuyen](https://github.com/lenghiemgiaphu/stem-exam-practice-web) · [live demo](https://labluyen.vercel.app/) | Offline-first Vietnamese THPT exam-prep platform (433 questions, 8 timed mock exams): Gemini AI quiz generation from PDF/DOCX/PPTX/YouTube, SM-2 review, and live quiz battles for up to 200 players | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Vercel AI SDK (Gemini), Firebase Auth, Upstash Redis, Supabase |
| [Contextual UI Screen Translator](https://github.com/lenghiemgiaphu/desktop-screen-translator) · [site](https://lenghiemgiaphu.github.io/desktop-screen-translator/) | App-aware Windows tray translator with 5 capture modes (Area, Watch, Guide, Lens, Selected text), multi-OCR, local glossaries & translation memory, plus pre-registered experiments on UI-domain context and multilingual button grounding (reporting both gains and negative results) | Python, PyQt5, Tesseract / Windows OCR / RapidOCR, multi-engine fallback |
