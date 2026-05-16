# GLCM Rock Texture Workshop — Google Colab Setup

Run this workshop in **Google Colab** on any machine with only a web browser and a Google account. No local Python installation is required.

## What you need

| Item | Notes |
|------|--------|
| **Google account** | Free Colab works; Colab Pro is optional |
| **Web browser** | Chrome or Edge recommended |
| **Internet** | Colab runs in the cloud |
| **Notebook** | `GLCM_Rock_Texture_Workshop_Tutorial (1).ipynb` |

You do **not** need the local `.venv` folder in Colab. Do not upload it—it is large and unnecessary.

---

## Before the workshop (presenter checklist)

1. Publish the repo on GitHub/GitLab, or have the `.ipynb` file ready to share.
2. Run through the notebook once in Colab (steps below) and confirm plots and tables appear.
3. Choose a demo path:
   - **Fast demo:** Sections 1–3 and 5 onward (synthetic rock images only).
   - **Custom images:** Also run Section 4 (upload cells).
4. Optional: Open the notebook in Colab → **Share** → copy a link for attendees.

---

## Option A — Open from GitHub (recommended for groups)

Use this if the repo is on GitHub (replace with your repository URL):

1. Go to [https://colab.research.google.com](https://colab.research.google.com)
2. Sign in with your Google account.
3. **File → Open notebook**
4. Open the **GitHub** tab.
5. Paste your repo URL (or `owner/repo`) and select:
   `spwla_glcm_workshop/GLCM_Rock_Texture_Workshop_Tutorial (1).ipynb`
6. Click **Open**.

**Or clone inside Colab** (new Colab notebook, run once):

```python
!git clone https://github.com/YOUR_ORG/YOUR_REPO.git
%cd YOUR_REPO/spwla_glcm_workshop
```

Then open the tutorial notebook from the file browser (folder icon on the left).

---

## Option B — Upload the notebook (no GitHub)

1. Go to [https://colab.research.google.com](https://colab.research.google.com)
2. **File → Upload notebook**
3. Choose `GLCM_Rock_Texture_Workshop_Tutorial (1).ipynb` from `spwla_glcm_workshop/`
4. Wait for the notebook to open.

---

## Option C — Google Drive

1. Upload `GLCM_Rock_Texture_Workshop_Tutorial (1).ipynb` to Google Drive.
2. Right-click the file → **Open with → Google Colaboratory**
   - If Colaboratory is not listed: **Connect more apps** → install **Colaboratory**.
3. The notebook opens in Colab.

---

## Run the workshop (step by step)

### 1. Connect a runtime

- Click **Connect** (top right), or use **Runtime → Connect**.
- A GPU is **not** required for this tutorial.

### 2. Install dependencies

In **Section 1**, uncomment and run the install cell:

```python
!pip install numpy pandas matplotlib scikit-image
```

Colab usually includes `numpy`, `pandas`, and `matplotlib`. **`scikit-image`** is the package most often missing.

You do **not** need `jupyter` or `notebook` in Colab.

### 3. Run the notebook

**Recommended for a live demo:** **Runtime → Run all** (or run cells top to bottom with Shift+Enter).

| Section | What it does | Workshop note |
|--------|----------------|-----------------|
| **1** | Imports | Should print `Libraries imported successfully.` |
| **2** | Helper functions | No output |
| **3** | Synthetic rock images | **Default demo** — no external files needed |
| **4** | Upload your own images | **Optional** — see below |
| **5–14** | GLCM theory, features, plots, CSV | Run after Section 3 (or after 4 if uploading) |

### 4. Section 4 — only if using real rock images

Section 4 uses Colab-only file upload:

```python
from google.colab import files
uploaded = files.upload()
```

- Run the **first upload cell** → select image 1 (`.png`, `.jpg`, `.tif`).
- Run the **second upload cell** → select image 2.
- Then run the **load/display cell**.

If you skip the upload cells and run the load cell, you will see:

`NameError: image_path_01 is not defined`

For the standard workshop demo, **skip Section 4** and use the synthetic images from Section 3.

### 5. Download results (optional)

The notebook saves `glcm_texture_features.csv` in the runtime folder (often `/content/`).

To download in Colab:

```python
from google.colab import files
files.download("glcm_texture_features.csv")
```

Or use the **Files** panel (left sidebar) → right-click the file → **Download**.

---

## Attendee quick start

1. Open [colab.research.google.com](https://colab.research.google.com) and sign in.
2. Open the shared notebook link (or upload the `.ipynb`).
3. Click **Connect**.
4. Run the **Section 1** install cell, then **Runtime → Run all**.
5. For the default demo, **skip Section 4**; synthetic images in Section 3 are sufficient.

---

## Troubleshooting

| Problem | Fix |
|--------|-----|
| `ModuleNotFoundError: scikit-image` | Run `!pip install scikit-image`, then **Runtime → Restart session**, and run from Section 1 again |
| `No module named 'google'` on a laptop | `google.colab` works only **in Colab**, not in local Jupyter |
| `image_path_01` not defined | Skip Section 4, or complete both upload cells before the load cell |
| Session disconnected / variables lost | **Runtime → Run all** again (free Colab may time out when idle) |
| Plots do not appear | **Runtime → Restart and run all** |
| Slow with large images | Use smaller images or the synthetic examples in Section 3 |

---

## Presenter tips

1. Run the full notebook once before the session.
2. Share a Colab link or GitHub “Open in Colab” path with attendees.
3. Announce: *“We skip Section 4 unless you brought your own thin-section images.”*
4. Keep a browser tab with a completed run as backup if Wi‑Fi fails.
5. If Colab disconnects, allow ~2 minutes to **Run all** again.

---

## What is not needed on a new machine

- No `pip install` on the laptop
- No cloning or uploading `.venv`
- No local Jupyter installation
- No GPU drivers

All code runs in the browser via Colab’s cloud Python environment.

---

## Local development (optional)

If you prefer to run locally instead of Colab:

```bash
cd spwla_glcm_workshop
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Open `GLCM_Rock_Texture_Workshop_Tutorial (1).ipynb` and run the cells. Section 4 upload cells require Colab; skip them locally and use Section 3 synthetic images.
