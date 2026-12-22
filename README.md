# PixelErase AI

Removes the background from a photo in the browser, then lets you place the subject on a colour or your own picture. Flask, with the U²-Net model through [`rembg`](https://github.com/danielgatis/rembg).

## How it works

1. The page sends the image to `POST /remove-bg`
2. `rembg` finds the subject and makes everything else transparent
3. The result comes back as a PNG, ready to preview, recolour and download

## Run it

```bash
git clone https://github.com/Shubhi-glitch/pixelerase-ai.git
cd pixelerase-ai
pip install -r requirements.txt
python run.py
```

Open http://localhost:5000. The first image takes longer, because the model is downloaded once.

## Structure

| Path | Contents |
|---|---|
| `run.py` | Starts the app |
| `app/routes/` | Page and API routes |
| `app/services/bg_remover.py` | Background removal |
| `app/templates/`, `app/static/` | The page |
| `app.py` | An earlier single-file version, kept for reference |

## Next

- Save processed images, so the `/history` route has something to return
- Limit upload size and check file types on the server
