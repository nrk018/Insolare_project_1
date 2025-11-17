# Paths and Config to Update When Moving Systems

This project is designed to be mostly portable, but a few paths and URLs are system- or environment-dependent. When you move the codebase to a new machine or change environments, review and update the items below.

## 1. Flask Face Recognition (anti-spoof model path)

- **File:** `flaskServer/faceRecognition.py`  
- **What it does:** Loads the Silent-Face anti-spoofing model (`2.7_80x80_MiniFASNetV2.pth`).
- **Current code (portable):** Builds the model path relative to `faceRecognition.py`:

```python
model_path = os.path.join(
    os.path.dirname(__file__),
    "Silent-Face-Anti-Spoofing",
    "resources",
    "anti_spoof_models",
    "2.7_80x80_MiniFASNetV2.pth",
)
```

**When moving systems:**  
Make sure the `Silent-Face-Anti-Spoofing/resources/anti_spoof_models/2.7_80x80_MiniFASNetV2.pth` file exists in the same relative location under `flaskServer/`. If you change the filename or folder structure, update the path segments above accordingly.

## 2. Flask Face Recognition – Uploads Folder

- **File:** `flaskServer/faceRecognition.py`  
- **Variable:** `UPLOADS_FOLDER = '../backend/uploads'`
- **What it does:** Points to the folder where per-user `embeddings.csv` files live.

**When moving systems:**  
Ensure that the relative path from `flaskServer/faceRecognition.py` to the `backend/uploads` directory is still correct. If you move folders around, adjust `UPLOADS_FOLDER` to match.

## 3. Flask Face Recognition – Backend API URL

- **File:** `flaskServer/faceRecognition.py`  
- **Variable:** `API_URL = "http://localhost:3000/mark-attendance"`
- **What it does:** URL for the Node/Express backend that records attendance.

**When moving systems or deploying:**
- Change `localhost` and/or port if your backend runs elsewhere (e.g. a remote server or different port).

## 4. Node Backend – Embeddings Script Path

- **File:** `backend/app.js`  
- **Section:** Registration endpoint (`POST /register`), where embeddings are generated:

```js
const scriptPath = path.join(__dirname, "../flaskServer/createEmbeddings.py");
const uploadFolder = path.join(__dirname, "uploads", name);
const command = `python "${scriptPath}" "${uploadFolder}"`;
```

**When moving systems:**
- Ensure `flaskServer/createEmbeddings.py` is still at the expected relative location.
- If your Python executable is not `python` (e.g. `python3`), update the `command` string.

## 5. Node Backend – Uploads Directory

- **File:** `backend/app.js`  
- **Variables:**
  - `const uploadDir = path.join(__dirname, "uploads");`
  - Various uses of `path.join(uploadDir, ...)` and `path.join(__dirname, "uploads", name)`

**When moving systems:**
- Keep the `uploads` folder under `backend/`, or update these paths if you relocate uploads.

## 6. Node Backend – Supabase Environment Variables

- **File:** `backend/app.js`  
- **Environment variables:**
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY`
  - `JWT_SECRET`

**When moving systems:**
- Create or update your `.env` file on the new system with these values.
- Ensure they match the Supabase project you want to use.

---

If you keep the folder structure the same as in this repo, only your environment variables and (optionally) `API_URL` and Python executable name should need changing.


