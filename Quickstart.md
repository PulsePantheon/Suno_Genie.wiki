# ⚡ Quickstart

Minimal steps to get Suno Genie running locally:

## Prerequisites
- Node.js 18+ and npm/yarn  
- Python 3.10+  
- Docker (optional)  
- SUNO API credentials  

## Installation
```bash
git clone https://github.com/yourorg/suno_genie.git
cd suno_genie
npm install
pip install -r server/requirements.txt
cp .env.example .env
# populate credentials


**Run Dev**
npm run dev:server
npm run dev:web
Visit http://localhost:3000/

**Run Demo**
node scripts/extract_style.js --file demos/example_track.wav --out demos/output.json
node scripts/generate_prompt.js --style demos/output.json --title "Revolution" --artist "Test" --out prompt.yaml

# Notes
Use high-quality audio for best results
.env must be correctly set before running any commands