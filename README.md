# Le Nghiem Gia Phu · Lê Nghiêm Gia Phú

Mathematics student at the **High School for the Gifted (PTNK), VNU-HCM** (Ho Chi Minh City, Vietnam). I build projects where transparent mathematical models meet imperfect real data—spanning low-bit LLM quantization, urban heat–moisture physics, and low-resource NLP. Prospective undergraduate applicant in **Applied Mathematics, Computer Science, and Artificial Intelligence**.


---

## Research and modelling

**[nano-quant-dynamics](https://github.com/lenghiemgiaphu/nano-quant-dynamics)** — *Hadamard rotations for 4-bit and 2-bit quantization-aware training*
- Trained a **19M-parameter Transformer** from scratch in PyTorch on TinyStories with block-wise Fast Walsh–Hadamard Transforms (**FWHT**, $B = 64$) before fake quantization.
- Cut the W4A4 QAT gap to FP16 from **8.6% to 4.1%** (**4.91 ± 0.02 vs. 4.72 PPL** over 3 seeds), lowered mean SwiGLU down-projection kurtosis from **86 to 4.7**, and reached **5.26 PPL at W2A4** (**5× smaller weight footprint**).

```mermaid
flowchart LR
    A["NanoLLM 19M<br/>(FP16 base)"] --> B["Block-wise FWHT<br/>(B = 64)"]
    B --> C["LSQ QAT<br/>(W4A4 / W2A4)"]
    C --> D["Eval: PPL · κ · eRank<br/>cos · λ_max"]
```

**[neural-operator-pde](https://github.com/lenghiemgiaphu/neural-operator-pde)** — *When does step doubling fail as an error indicator for neural operators?*
- Compared **FNO, U-Net, and CNN** surrogates (3 seeds each) on 1D Burgers and 2D Navier–Stokes under **27 test conditions** with shifted viscosity and initial spectra; claims and thresholds were fixed before the final test set was scored.
- On Burgers, the label-free indicator flags bad predictions with **AUROC ≥ 0.994**, matching a 3-model ensemble. On Navier–Stokes, a pooled AUROC of **0.92–0.96** hides a failure: under viscosity shifts it barely ranks the errors (**mean ρ from −0.04 to 0.29**).

**[public-space-cooling-model](https://github.com/lenghiemgiaphu/public-space-cooling-model)** — *Heat–moisture cooling optimization for open public spaces (HiMCM 2026, Problem B; Team Leader)*
- Built an hourly one-zone heat–moisture balance across **7 summers of Open-Meteo data (2020–2026)** and 4 venues.
- Screened **484 configurations** via a 4-objective Pareto front & AHP (`CR = 0.0038`), stress-tested with **56 OAT cases**, a **+3 °C warming scenario**, and **10,000 Monte Carlo draws**—cutting Sun Devil Stadium danger share from **66.31% to 50.25%**.

**[low-resource-ede-vietnamese-nmt](https://github.com/lenghiemgiaphu/low-resource-ede-vietnamese-nmt)** — *Proof-of-concept Ede–Vietnamese neural machine translation (PIISE Research Program)*
- Fine-tuned `facebook/nllb-200-distilled-600M` using Indonesian (`ind_Latn`) as a proxy source token on **816 augmented sentence pairs** scraped from VOV4 (with Trần Hưng Phát), for a ~400k-speaker language.
- Cut validation loss from **4.709 to 2.888** (**SacreBLEU 12.46**).

---

## Software

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [LabLuyen](https://github.com/lenghiemgiaphu/stem-exam-practice-web) · [live demo](https://labluyen.vercel.app/) | Offline-first Vietnamese THPT exam-prep platform (433 questions, 8 timed mock exams): Gemini AI quiz generation from PDF/DOCX/PPTX/YouTube, SM-2 review, and live quiz battles for up to 200 players | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Vercel AI SDK (Gemini), Firebase Auth, Upstash Redis, Supabase |
| [Contextual UI Screen Translator](https://github.com/lenghiemgiaphu/desktop-screen-translator) · [site](https://lenghiemgiaphu.github.io/desktop-screen-translator/) | App-aware Windows tray translator with 5 capture modes (Area, Watch, Guide, Lens, Selected text), multi-OCR, local glossaries & translation memory, plus pre-registered experiments on UI-domain context and multilingual button grounding (reporting both gains and negative results) | Python, PyQt5, Tesseract / Windows OCR / RapidOCR, multi-engine fallback |
