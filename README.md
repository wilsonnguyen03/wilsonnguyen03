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

A fully local retrieval-augmented generation (RAG) system for querying long documents, built so that nothing ever leaves your machine. Ingests PDFs and HTML, cleans and chunks them into overlapping passages, embeds each chunk with a sentence-transformer model, and indexes them in a FAISS vector store for sub-second similarity search. At query time it retrieves the top-k most relevant passages, assembles them into a grounded prompt, and generates an answer with a local instruction-tuned language model, returning the source passages alongside the answer so every claim can be traced back to the document. Includes a Streamlit interface for drag-and-drop PDF upload and a retrieval evaluation notebook measuring Recall@k.

`Python` `FAISS` `Sentence-Transformers` `Hugging Face Transformers` `Streamlit` `PyPDF2`

---

### 📱 App Development

**[PokéStudy](https://github.com/wilsonnguyen03/PokeStudy)** · 🌐 [Live Demo](https://pokework.vercel.app/)

A Pokémon-inspired study timer that turns productive study sessions into an adventure. Focus sessions earn your Pokémon XP, trigger encounters with wild Pokémon, and help you progress through gym battles across five regions.

`Electron` `React` `TypeScript`

**[BouldR](https://github.com/wilsonnguyen03/BoulderingWithFriends)** · 🚧 *In progress*

A mobile app for sharing bouldering workouts and climbs with friends or publicly, using computer vision to detect climbing holds from wall photos.

`Python`
