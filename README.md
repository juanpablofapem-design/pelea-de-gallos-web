# Cervecería Pelea de Gallos — Next.js + Tailwind + Sommelier IA (Starter)

## Requisitos
- Node.js 18+
- (Opcional) Cuenta en Vercel

## Cómo correr
```bash
npm install
npm run dev
```
Abre http://localhost:3000

## Tailwind
Ya está configurado en `tailwind.config.js` y `app/globals.css`.

## Sommelier IA
- Por ahora usa reglas simples en `/app/api/chat/route.ts`.
- Para OpenAI:
  1) `npm i openai`
  2) Añade `OPENAI_API_KEY` en Vercel o `.env.local`
  3) Sustituye la lógica de `route.ts` por una llamada real a OpenAI.
