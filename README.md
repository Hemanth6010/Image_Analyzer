# Fitness Image Analyzer

A multimodal fitness analysis pipeline built with LangChain, GPT-4o-mini Vision, and ChromaDB. It was originally built as a backend module for a fitness app's chatbot— users upload a photo (physique, posture, meal, or gym equipment) with a question, and the pipeline returns structured, actionable advice grounded in custom fitness protocols.

The main focus of this repo is keeping Vision API costs low and outputs predictable enough for a real mobile frontend.

---

## What's Inside

- **Strict JSON Output & Frontend Formatting:** Uses Pydantic (`with_structured_output`) to enforce a consistent schema. Internal flags like `is_fitness_related`, `query_matches_image`, and `category` stay on the backend, while `format_production_response()` strips them out to send a clean payload to the app UI.
- **Multimodal Guardrails:**
  - Pre-LLM keyword filter blocks identity/rating queries (e.g., *"who is this?"*, *"rate me"*) immediately at ₹0 cost.
  - Vision-level mismatch check catches off-topic images or mismatched queries (like uploading a bicep photo and asking how to lose belly fat) instead of hallucinating advice.
- **Two-Layer Caching:**
  - **Image Deduplication (pHash):** Uses perceptual hashing (`imagehash`) with a Hamming distance threshold (`<= 5`) stored in `image_registry.json`. Even if a user uploads a compressed or resized copy of the same photo, it reuses the existing Cloudinary URL instead of re-uploading.
  - **LLM Response Cache:** Uses LangChain's `SQLiteCache` (`langchain_cache.db`) so repeated queries return in `< 500ms` instead of `5–6s` at zero token cost.
- **Metadata-Filtered RAG:** `Rules_dummy.txt` is tagged by category (`physique`, `posture_form`, `nutrition_meal`, `equipment`, `general`). A lightweight router detects the query intent and filters ChromaDB so only relevant protocols + general rules get injected into the prompt.
- **SQLite Telemetry:** Every run logs latency, cache hit status, token usage, and estimated INR cost to `telemetry.db`.
- **Automated Eval Suite:** Includes a 6-case test runner (`run_eval_suite()`) at the bottom of the notebook that verifies guardrails, RAG routing, perceptual caching, schema compliance, and query-image mismatch detection (currently passing 6/6).

---

## Pipeline Flow

```text
Image + Query
   │
   ├─► Pre-LLM Guardrail (blocks identity/rating queries at ₹0)
   ├─► Perceptual Hash Check (reuses Cloudinary URL if visually similar)
   ├─► Category Router ──► ChromaDB (retrieves matching rules + general rules)
   ├─► LangChain + GPT-4o-mini Vision (with SQLite LLM cache)
   ├─► Telemetry Logger (saves latency, tokens, cost to telemetry.db)
   └─► Production Formatter (returns clean user-facing JSON)
```

---

## Tech Stack

- **Python 3.13** & **Jupyter Notebook**
- **LangChain** (`langchain-core`, `langchain-openai`, `langchain-community`, `langchain-chroma`)
- **OpenAI GPT-4o-mini** (Vision + Structured Outputs)
- **ChromaDB** (Local vector store with metadata filtering)
- **Cloudinary** + **Pillow** + **imagehash** (Image resizing, compression, and pHash deduplication)
- **Pydantic** (Response schema validation)
- **SQLite** (LLM caching & request telemetry)

---

## Project Structure

```text
img_analyzer/
├── fitness_image_analyzer.ipynb   # Main pipeline, telemetry, and eval suite
├── Rules_dummy.txt                # Category-tagged company fitness protocols
├── requirements.txt               # Python dependencies
├── .gitignore
└── README.md
```

*(Local runtime files like `.env`, `chroma_db/`, `langchain_cache.db`, `telemetry.db`, and `image_registry.json` are gitignored and generated automatically on first run.)*

---

## Setup & Running Locally

1. **Clone the repo and create a virtual environment:**
   ```bash
   git clone <your-repo-url>
   cd img_analyzer
   python -m venv venv
   venv\Scripts\activate      # Windows
   # source venv/bin/activate # macOS/Linux
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create a `.env` file in the root folder:**
   ```env
   OPENAI_API_KEY=your_openai_key
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_key
   CLOUDINARY_API_SECRET=your_cloudinary_secret
   ```

4. **Run the notebook:**
   Open `fitness_image_analyzer.ipynb` in VS Code or Jupyter and run the cells top to bottom. ChromaDB will build automatically from `Rules_dummy.txt` on the first run.

---

## Sample Output (User-Facing JSON)

**Valid fitness query:**
```json
{
  "status": "success",
  "observation": "The image shows a flexed bicep with visible arm definition.",
  "analysis": "Building arm size requires progressive overload on curls paired with enough daily protein for recovery.",
  "suggestions": [
    "Incorporate bicep curls, hammer curls, and chin-ups into your weekly routine.",
    "Aim for 3-4 sets of 8-12 reps with controlled form."
  ],
  "tips": [
    "Focus on a slow lowering phase to maximize muscle engagement.",
    "Aim for at least 7.5 hours of sleep per night for recovery."
  ]
}
```

**Blocked or mismatched query:**
```json
{
  "status": "rejected",
  "message": "The uploaded image shows a bicep, which doesn't match your question about belly fat. Please upload a relevant photo so I can help."
}
```

---

## Note
This is a technical prototype for fitness guidance and not a medical tool. Advice is meant for general fitness support only.