# CodexIntern Frontend — React + Tailwind

## What
Simple internship task implementing:
- Text Translator (uses RapidAPI)
- Random String Generator (uses React hooks)
- Client-side routing with react-router-dom

## How to use

1. Install dependencies
```bash
npm install
```

2. Create .env from .env.example and add your RapidAPI key
```
cp .env.example .env
# then edit .env and add your key
```

3. (Optional) Initialize Tailwind config if needed (already included in repo)
```bash
npx tailwindcss init -p
```

4. Start dev server
```bash
npm run dev
```

## Notes
- If `npx tailwindcss init -p` gives issues, you can run the included npm script:
```bash
npm run tw:init
```
- Add your `VITE_RAPIDAPI_KEY` in environment variables for deployment (Vercel, Netlify).
