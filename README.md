## Hi, I'm Wilson

Computer Science & Data Science @ UQ · ML Major · Brisbane, AU

[LinkedIn](https://www.linkedin.com/in/wilson-nguyen-b6b838266/) · [Email](mailto:nguyenwilson03@gmail.com)

---

### 🤖 ML, Data Science & AI

**[Energy-Cloud-MLOps](https://github.com/wilsonnguyen03/Energy-Cloud-MLops)** · 🚧 *In progress*

An end-to-end MLOps system that forecasts Australian electricity spot prices and simulates battery arbitrage against those forecasts. Ingests 5-minute dispatch prices from the National Electricity Market on an hourly schedule into a cloud Postgres database, retrains a LightGBM forecaster nightly, and promotes a challenger model to production only when it beats the reigning champion on held-out data. Currently beats a persistence baseline by 12% MAE on a year of South Australian prices.

`Python` `Postgres` `LightGBM` `MLflow` `AWS S3` `GitHub Actions`

**[APMM Image Reverse Search](https://github.com/wilsonnguyen03/APMM-Image-Reverse-Search)**

A reverse image search pipeline that tracks how media spreads online across social platforms and news articles. Feeds propagation data into the wider APMM misinformation-detection system, where it is processed and surfaced on an analysis dashboard.

`Python`

**[LLM Power Query](https://github.com/wilsonnguyen03/LLM-Power-Query-Application)**

A fully local retrieval-augmented QA system for long PDFs, so no document ever leaves your machine. Combines dense (FAISS) and BM25 keyword search, reranks candidates with a cross-encoder, and uses an extractive reader to return a short answer with its page number and source passages. It declines to answer when nothing relevant is found. Evaluated on a 329-page NASA Apollo history with my own question sets: **82% accuracy on a dev set and 91% on a held-out set, up from 26% for the first version.** Reranking raised Recall@1 from 0.55 to 0.94, and the system correctly declined all 14 unanswerable questions. Includes a Streamlit interface and a reproducible evaluation script.

`Python` `FAISS` `BM25` `Sentence-Transformers` `Hugging Face Transformers` `PyMuPDF` `Streamlit`

---

### 📱 App Development

**[PokéStudy](https://github.com/wilsonnguyen03/PokeStudy)** · 🌐 [Live Demo](https://pokework.vercel.app/)

A Pokémon-inspired study timer that turns productive study sessions into an adventure. Focus sessions earn your Pokémon XP, trigger encounters with wild Pokémon, and help you progress through gym battles across five regions.

`Electron` `React` `TypeScript`

**[BouldR](https://github.com/wilsonnguyen03/BoulderingWithFriends)** · 🚧 *In progress*

A mobile app for sharing bouldering workouts and climbs with friends or publicly, using computer vision to detect climbing holds from wall photos.

`Python`
