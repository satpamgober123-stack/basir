# Atlas Bot Dashboard

Dashboard admin awal untuk Atlas Bot. Versi ini berisi halaman login dan tampilan dashboard dasar.

## Jalankan lokal

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Atur environment variable sebelum menjalankan aplikasi:

- `SECRET_KEY`: string acak panjang untuk keamanan session.
- `DASHBOARD_PASSWORD`: password untuk masuk dashboard.

Windows PowerShell:
```powershell
$env:SECRET_KEY="ganti-dengan-secret-acak"
$env:DASHBOARD_PASSWORD="buat-password-kuat"
python app.py
```

Buka `http://127.0.0.1:5000`.

## Deploy gratis di Render

1. Upload/commit isi folder ini ke repository GitHub `atlas-bot-dashboard`.
2. Di Render, buat **New > Web Service**, lalu hubungkan repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app`
5. Tambahkan environment variable `DASHBOARD_PASSWORD` dengan password kuat.
6. `SECRET_KEY` harus berupa nilai acak panjang. Jika memakai `render.yaml`, Render dapat membuatkannya otomatis.

## Catatan keamanan

- Jangan pernah upload `.env`, token Discord, API key Groq, atau file memory privat.
- Jangan taruh secret di HTML atau JavaScript.
- Repository saat ini Public, jadi semua source code di dalamnya dapat dibaca publik.
- Statistik dashboard masih placeholder, belum terhubung ke bot secara live.
