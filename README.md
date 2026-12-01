# Ekdanta Satva (`ekdantasatva.in`)

Official website homepage for **Ekdanta Satva**, an independent AI & software studio building **Dronachariya** (adaptive 1-on-1 AI Tutor Primer) and focused software utilities.

## Project Structure

```text
.
├── index.html                   # Responsive homepage with interactive product & architecture views
├── assets/
│   ├── hero-studio.png          # Hero architectural artwork
│   └── dronachariya-desk.png    # Dronachariya product illustration
├── vercel.json                  # Clean URL config for Vercel static deployment
└── README.md
```

## Local Preview

Open `index.html` directly in a browser or serve it locally:

```bash
python3 -m http.server 3000
```

## Deploying to Vercel + Cloudflare DNS

1. Import this repository in Vercel (`Framework Preset: Other`, root directory `./`).
2. Add `ekdantasatva.in` and `www.ekdantasatva.in` under **Project Settings → Domains**.
3. Add the Vercel `A` (`76.76.21.21`) and `CNAME` (`cname.vercel-dns.com`) records in Cloudflare DNS.
