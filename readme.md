# PakNutrition AI — Pakistan Food Composition RAG

A lightweight, CPU-only Python web app for asking questions specifically about the uploaded **Food Composition Table for Pakistan (2001)**. It uses Flask, local FAISS vector search and the Groq chat API. The responsive interface accepts English, Urdu and Roman Urdu questions, provides source identifiers and PDF page numbers, and shows the retrieved book evidence.

## 1. Project files

Only these three files are required:

| File | Purpose |
| --- | --- |
| `app.py` | Embedded source data, embedding/index construction, retrieval, calculations, Groq API, and HTML/CSS/JavaScript UI |
| `requirements.txt` | Python dependencies |
| `readme.md` | Setup, testing and deployment instructions |

**Do not upload a fourth file.** The supplied 73-page PDF was scanned rather than text-searchable. Its 198 main food rows, 19 nutrient columns, 17 traditional dish profiles, 9 supplementary profiles, and OCR excerpts from the book's introductory, recipe and reference sections are embedded in `app.py`. Keep your original PDF locally to verify citations. Uploading the PDF to the app or installing OCR tools on Render is not necessary.

## 2. How the RAG system works

```mermaid
flowchart TD
    A[Embedded data extracted from the book] --> B[Food records and OCR chunks]
    B --> C[Local TF-IDF and feature-hash embeddings]
    C --> D[FAISS IndexFlatIP built on startup]
    Q[User question] --> E[Query embedding + exact food aliases]
    E --> D
    D --> F[Relevant source records]
    Q --> G[Full-table ranking / portion calculation]
    G --> H[Grounded prompt]
    F --> H
    H --> I[Groq chat model]
    I --> J[Answer + source IDs + PDF pages]
```

- **Startup:** parse the embedded numeric tables, create 271 documents/chunks, learn inverse document frequencies, create normalized 4,096-dimensional vectors, and build an in-memory FAISS index. This happens once per Python worker at startup and again after a restart.
- **Embeddings:** word/character n-grams with TF-IDF and feature hashing. This is a lightweight local vector embedding method, not a pretrained neural embedding model. It avoids PyTorch, large model downloads and additional paid embedding APIs. This design is intended to fit a small CPU-only free instance.
- **Retrieval:** FAISS cosine-similarity search (inner product of normalized vectors) plus explicit food aliases, category terms and recipe cues.
- **Numeric evidence:** deterministic ranking across the relevant full table for supported single-nutrient highest/lowest/top-N questions; deterministic serving calculations for an unambiguous food and gram amount. Other calculations are grounded in the retrieved values and performed by the chat model.
- **Generation:** Groq receives the question, retrieved records, optional calculation evidence and a restrictive system instruction. It is instructed not to use outside information. Source records and PDF viewer page numbers are displayed for verification.
- **Conversation:** the interface retains messages in memory in the current browser tab. The previous user question supports simple follow-ups. No database, API key persistence or file uploads are needed.

## 3. Get your Groq API key

1. Open [Groq Console](https://console.groq.com/).
2. Sign in and open [API Keys](https://console.groq.com/keys).
3. Create a key and copy it privately.
4. Check the model list and your account's rate limits. The default model is `openai/gpt-oss-20b`; you can change it using the app's Model ID field or the `GROQ_MODEL` environment variable.

**Never put your real API key in app.py, GitHub, this README or screenshots.** Groq's free access is subject to the provider's current eligibility, rate limits and model availability. You do not need a paid embedding API.

## 4. Test free on Google Colab

Colab is an optional interactive test environment, NOT an always-on website host. Use a CPU runtime; a GPU is unnecessary.

1. Open [Google Colab](https://colab.research.google.com/) and create a notebook.
2. Use the Files panel on the left and upload the three project files into the working directory (usually `/content`). Alternatively, upload them using a notebook cell:

```python
from google.colab import files
files.upload()
```

3. Install dependencies:

```python
%pip install -r /content/requirements.txt
```

If Colab asks you to restart the Python session after installation, restart the session before continuing.

4. Optional offline test:

```python
!python /content/app.py --self-test
```

5. Run the Flask server, entering the API key securely when prompted:

```python
import os
import sys
import time
import subprocess
import urllib.request
from getpass import getpass

os.environ["GROQ_API_KEY"] = getpass("Enter Groq API key: ")
os.environ["GROQ_MODEL"] = "openai/gpt-oss-20b"

# Stop an older instance if rerunning the cell.
if "server" in globals() and server.poll() is None:
    server.terminate()
    server.wait(timeout=10)

server = subprocess.Popen(
    [sys.executable, "/content/app.py"],
    cwd="/content",
    env=os.environ.copy()
)
for _ in range(30):
    try:
        with urllib.request.urlopen("http://127.0.0.1:5000/health", timeout=2) as result:
            print(result.read().decode())
        break
    except Exception:
        if server.poll() is not None:
            raise RuntimeError("The Python server stopped. Check the cell output.")
        time.sleep(1)
else:
    raise RuntimeError("Server did not become ready.")
```

6. Open the Colab-proxied web UI in a new window:

```python
from google.colab import output
output.serve_kernel_port_as_window(5000)
```

If the window cannot be opened, try the notebook iframe instead:

```python
output.serve_kernel_port_as_iframe(5000, height=800)
```

7. Ask a sample question. End the test when you are finished by running `server.terminate()`. Free Colab sessions may disconnect, and proxy behavior may vary. If the Colab web proxy is unavailable, use the local or Render steps.

## 5. Optional local test (Windows)

Install Python 3.11 or 3.12. Put the three files in a folder and open PowerShell in that folder:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py --self-test
.\.venv\Scripts\python.exe app.py
```

Open `http://localhost:5000`. Enter your own Groq key in the app sidebar if you have not set the server environment variable. Press Ctrl+C to stop.

## 6. Upload to GitHub through the website (no Git commands)

1. Sign in at [github.com](https://github.com).
2. Click **+ → New repository**.
3. Repository name: `paknutrition-ai`.
4. Choose Public or Private (connect Render to the repository you choose). Do not initialize a separate README if you want exactly these three files.
5. Click **Create repository**.
6. On the empty repository page, click **uploading an existing file**. If it is not empty, click **Add file → Upload files**.
7. Drag in exactly `app.py`, `requirements.txt`, and `readme.md`. Ensure the files are directly in the repository root, not in a subfolder.
8. Scroll down, enter a commit message such as `Initial Pakistan nutrition RAG app`, and click **Commit changes**.
9. Verify the three filenames. Check that there is no API key in your repository.

## 7. Deploy on Render — Free Web Service

1. Sign in at [Render Dashboard](https://dashboard.render.com/).
2. Click **New → Web Service**.
3. Connect GitHub when prompted and select `paknutrition-ai`.
4. Use these settings:

| Setting | Value |
| --- | --- |
| Name | `paknutrition-ai` (or any available name) |
| Runtime / Language | Python 3 |
| Branch | `main` (or your actual default branch) |
| Root Directory | Leave blank |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `gunicorn --workers 1 --threads 2 --timeout 120 --bind 0.0.0.0:$PORT app:app` |
| Instance Type | **Free** |
| Health Check Path | `/health` (under advanced settings, if available) |

5. Under **Environment Variables**, add:

| Key | Value |
| --- | --- |
| `GROQ_API_KEY` | Your private Groq API key (optional if every visitor provides their own) |
| `GROQ_MODEL` | `openai/gpt-oss-20b` |
| `PYTHON_VERSION` | `3.12.11` (or a supported Python 3.12 release) |

A public app configured with your server key allows other visitors to use your Groq quota through the app. For a public demonstration, you may prefer to leave the server key unset and enter your own key in the sidebar. A production service needs authentication and per-user rate limiting.

6. Click **Create Web Service** (or **Deploy Web Service**).
7. Wait until the deployment logs show the FAISS startup line and Gunicorn listening on the assigned port.
8. Render provides an `onrender.com` URL. Open it and ask a question.
9. Open the same URL with `/health` appended to confirm that the index has loaded.

On startup the logs should include:

```text
FAISS index ready: 271 documents, 4096 dimensions.
```

The free Render instance can sleep after inactivity and take time to wake up. Its filesystem is ephemeral; this app is designed to rebuild the index from its embedded data instead of needing a persistent disk. Select the free instance and review the current service allowances before deployment. Free hosting and Groq quotas are not guaranteed to be unlimited.

Official references: [Render free instances](https://render.com/docs/free), [Render Python version](https://render.com/docs/python-version), [Groq models](https://console.groq.com/docs/models), [Groq rate limits](https://console.groq.com/docs/rate-limits).

## 8. Try these test questions

| Question | What it checks |
| --- | --- |
| How many calories are in 100 g boiled rice? | Specific table row: 163 kcal, main row 9 (PDF 13–14) |
| How many calories are in 200 g cooked rice? | 163 × 2 = 326 kcal |
| Compare protein and calcium in cow milk and buffalo milk. | Retrieval of two specific milk varieties |
| Which fruit has the highest vitamin C? | Full fruit-category search: guava whole, 217 mg per 100 g (PDF 29–30) |
| Which traditional dish has the highest protein? | Rankings over 17 dishes |
| How many calories are in 100 g biryani? | Traditional dish: 197 kcal (PDF 57) |
| What is the recipe for biryani? | Recipe appendix, PDF 65 |
| Chawal mein calories kitni hain? | Roman Urdu and preparation variants |
| What is the nutritional composition of palak? | Local-name alias retrieval |
| Who won a football match yesterday? | Out-of-scope refusal |

For numbers, always inspect the cited source. The record identifiers are `F...` for main-table rows, `D...` for traditional dishes, `S...` for supplementary profiles and `P...` for OCR excerpts. The PDF page number is the physical page shown in a PDF viewer, not necessarily the page number printed in the book.

## 9. Troubleshooting

| Problem | What to do |
| --- | --- |
| No Groq API key | Add `GROQ_API_KEY` in Render or enter one in the sidebar |
| Invalid API key | Create/check a key in your own Groq account |
| Model not available | Replace Model ID with a model available on your Groq account |
| Rate limit exceeded | Wait for Groq limits to reset or use a valid key/model with available quota |
| Render port error | Use the exact Gunicorn command with `$PORT` |
| Build failed on FAISS or NumPy | Check Python version; use a supported Python 3.11/3.12 package wheel and retry |
| Free service appears slow | Wait for the cold start, then open `/health` |
| Incorrect/ambiguous answer | Ask with precise food name, preparation, nutrient and grams, and verify the cited source |
| Recipe ingredient appears garbled | Check the scanned recipe page; its OCR is not perfect |

## 10. Limits and responsible use

- The book is historical (2001), and its scanned original contains unusual numbers, typographical problems and imperfect OCR. Numerical tables were transcribed into structured records, but their accuracy has **not** been independently verified cell by cell; consult the original PDF for critical use. Unusual numbers are not silently corrected.
- The app includes OCR excerpts of available narrative sections and recipe appendices. Scanned text may be incomplete, noisy or have mixed columns. The illegible statistical appendix image on PDF page 68 is not reliably transcribed. This is not a guarantee of answering every possible question or reproducing every page exactly.
- Missing values are distinct from zeros. Nutrient units follow the book; iodine is shown in ppm. Portion scaling needs a known edible weight and should not manufacture serving weights.
- The same named food may have multiple records (raw, cooked, fried or traditional dish). Results depend on preparation.
- The system prompt asks Groq to ground its answers in book evidence, but generative models can make mistakes. A valid citation ID does not itself prove that a generated claim is accurate.
- This app is for historical food-composition information and education, not clinical advice, treatment, personalized dieting or infant-feeding guidance.
- Only questions and retrieved context are sent to Groq. An optional per-request API key is sent from the browser to the app and used for that request; no key is stored in browser local storage or committed to source. Use HTTPS for deployed access and do not enter sensitive personal health information.
- Python-side tests exercise actual FAISS, numeric data, rankings, serving calculations, UI routes and a mocked Groq request. A real Groq completion and the actual Render deployment require your account/key and should be verified after deployment.

## 11. Update your deployed project

Edit the three files in GitHub, or replace a file through **Add file → Upload files** and commit the change. If automatic deployment is enabled, Render will rebuild from the commit. Otherwise select **Manual Deploy → Deploy latest commit**. Every new process rebuilds the FAISS index from the embedded book data.

---
Source: user-provided scanned *Food Composition Table for Pakistan* (2001).
