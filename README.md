## Hi, I'm Wilson

Computer Science & Data Science @ UQ · ML Major · Brisbane, AU

[LinkedIn](https://www.linkedin.com/in/wilson-nguyen-b6b838266/) · [Email](mailto:nguyenwilson03@gmail.com)

---

### ML, Data Science & AI

**[Energy-Cloud-MLOps](https://github.com/wilsonnguyen03/Energy-Cloud-MLops)** · [Live Dashboard](https://energy-cloud-mlops-g7h6eqp8dbck7djdmzfslv.streamlit.app/)

An end-to-end MLOps system that forecasts Australian electricity spot prices and simulates battery arbitrage against those forecasts. Ingests 5-minute dispatch prices from the National Electricity Market hourly into a cloud Postgres database, retrains a LightGBM forecaster nightly, and promotes a challenger to production only when it re-scores better than the reigning champion on the same held-out data. Beats a persistence baseline by 12% MAE on a year of South Australian prices. A simulated 2 MWh battery dispatched against the forecasts was then backtested against a clock-based benchmark, which won by 2.2%; the repository documents why rather than tuning until the model came out ahead. Running unattended since November with no data gaps, 25 tests on every push, and a live Streamlit dashboard reading through a read-only database role.

`Python` `Postgres` `LightGBM` `MLflow` `AWS S3` `GitHub Actions` `Streamlit` `pytest`

**[APMM Image Reverse Search](https://github.com/wilsonnguyen03/APMM-Image-Reverse-Search)** · [Live Demo](https://wilsonnguyen03.github.io/APMM-Image-Reverse-Search/)

The web retrieval module of the Automated Provenance Media Monitoring (APMM) misinformation-detection system. Given one image, it finds where the image appears online and how it spread. It combines Google Vision and Google Lens reverse image search with Apify scrapers for Twitter/X, Instagram, Facebook, TikTok and Reddit. It then crawls every hit with Playwright, saving the HTML and a screenshot as evidence. Each page is scored for relevance using keyword matching, OCR of the screenshot and a perceptual-hash comparison against the original image. Results are assembled into a propagation tree (`cascade.json`), validated against the downstream graph schema and enriched with geolocation. The downstream system consumes the tree to build a graph for analysis. Includes an interactive report with a timeline, world map, platform breakdown and propagation tree. The run shown in the live demo found 76 pages across 8 countries, with the image confirmed visually on 17 of them.

`Python` `Playwright` `Tesseract OCR` `Pillow` `imagehash` `SerpAPI` `Apify` `Docker`

**[LLM Query (RAG)](https://github.com/wilsonnguyen03/LLM-Power-Query-Application)**

A fully local retrieval-augmented QA system for long PDFs, so no document ever leaves your machine. Combines dense (FAISS) and BM25 keyword search, reranks candidates with a cross-encoder, and uses an extractive reader to return a short answer with its page number and source passages. It declines to answer when nothing relevant is found. Evaluated on a 329-page NASA Apollo history with my own question sets: 82% accuracy on a dev set and 91% on a held-out set, up from 26% for the first version. Reranking raised Recall@1 from 0.55 to 0.94, and the system correctly declined all 14 unanswerable questions. Includes a Streamlit interface and a reproducible evaluation script.

`Python` `FAISS` `BM25` `Sentence-Transformers` `Hugging Face Transformers` `PyMuPDF` `Streamlit`

---

### App Development

**[PokéStudy](https://github.com/wilsonnguyen03/PokeStudy)** · [Live Demo](https://pokework.vercel.app/)

A Pokémon-inspired study timer that turns productive study sessions into an adventure. Focus sessions earn your Pokémon XP, trigger encounters with wild Pokémon, and help you progress through gym battles across five regions.

`Electron` `React` `TypeScript`

**[TruthLens Dashboard](https://github.com/wilsonnguyen03/TruthLens)** · [Live Demo](https://truthlensfrontenddemo.vercel.app)

The analyst dashboard for the Automated Provenance Media Monitoring (APMM) misinformation-detection system. It turns detection pipeline output into six interactive panels: authenticity verdict, detection model breakdown, source intent and bias, propagation map, traction over time, and tampering evidence. For video, a FastAPI backend runs an uploaded clip through the APMM deepfake pipeline and returns frame-level results, which the dashboard syncs to playback with face overlays. Explanations for each panel stream in over server-sent events, with optional support for any OpenAI-compatible LLM. Panels can be dragged, expanded and exported as a PDF report. I designed the dashboard and integrated the pipeline; the detection models were developed by the wider research team. Text and image panels currently use sample data, and the live demo runs a sample image with pre-computed results.

`React` `Vite` `JavaScript` `Tailwind CSS` `Chart.js` `Leaflet` `dnd-kit` `MediaPipe` `FastAPI` `Vercel`

**[BouldR](https://github.com/wilsonnguyen03/BoulderingWithFriends)** · *In progress*

A mobile app for sharing bouldering workouts and climbs with friends or publicly, using computer vision to detect climbing holds from wall photos.

`Python`
