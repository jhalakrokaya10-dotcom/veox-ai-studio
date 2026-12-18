# VEOX AI STUDIO: full source code

Create each file at the path shown, then follow README.md.

## Folder structure
```
.gitignore
README.md
client/index.html
client/package.json
client/postcss.config.js
client/src/App.tsx
client/src/api.ts
client/src/components/GenCard.tsx
client/src/index.css
client/src/main.tsx
client/src/pages/Auth.tsx
client/src/pages/Dashboard.tsx
client/src/pages/Generate.tsx
client/src/pages/Profile.tsx
client/tailwind.config.js
client/tsconfig.json
client/vercel.json
client/vite.config.ts
server/.env.example
server/package.json
server/src/db.ts
server/src/index.ts
server/src/providers/index.ts
server/src/providers/kling.ts
server/src/providers/luma.ts
server/src/providers/runway.ts
server/src/providers/types.ts
server/tsconfig.json
```

## `.gitignore`

```
node_modules
dist
.env
server/data
server/uploads
```

## `README.md`

```markdown
# VEOX AI STUDIO — Turn Your Imagination Into Reality.

React + TypeScript + Tailwind frontend, Express + SQLite backend, pluggable video providers (Kling, Runway, Luma).

## Honest note on cost
The app, database (SQLite) and hosting tiers below are free. **Video generation itself is not**: it needs a provider account with free trial credits or a paid API. Without a key, the app shows "generation is not connected" and does not fake results.

## Run locally
```bash
cd server && cp .env.example .env   # set JWT_SECRET and at least one provider key
npm install && npm run dev          # http://localhost:8787
cd ../client && npm install && npm run dev   # http://localhost:5173
```
Model 1 = Kling, Model 2 = Runway, Model 3 = Luma (see `server/src/providers/index.ts`).

## Add a provider
Create `server/src/providers/yours.ts` implementing `Provider` (`configured`, `create`, `poll`) and register it in `index.ts`.
Check each provider's current docs for model names, limits and pricing; they change often.

## Deploy
1. **GitHub**: `git init && git add . && git commit -m "VEOX" && git branch -M main`, create an empty repo, then `git remote add origin <url> && git push -u origin main`.
2. **Backend (Render free web service)**: root dir `server`, build `npm install && npm run build`, start `npm start`. Add env vars from `.env.example`, set `CLIENT_ORIGIN` to your Vercel URL and `PUBLIC_BASE_URL` to the Render URL. Free instances sleep and have ephemeral disk: for real use, move `db.ts` to a hosted Postgres (Neon/Supabase free tier).
3. **Frontend (Vercel)**: import the repo, root dir `client`, framework Vite, env var `VITE_API_URL=https://<your-render-url>/api`. `vercel.json` handles SPA routing.
```

## `client/index.html`

```html
<!doctype html>
<html lang="en"><head><meta charset="UTF-8" /><meta name="viewport" content="width=device-width, initial-scale=1" />
<title>VEOX AI STUDIO</title><link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;800&display=swap" rel="stylesheet" /></head>
<body><div id="root"></div><script type="module" src="/src/main.tsx"></script></body></html>
```

## `client/package.json`

```json
{
  "name": "veox-client", "private": true, "version": "1.0.0", "type": "module",
  "scripts": { "dev": "vite", "build": "tsc && vite build", "preview": "vite preview" },
  "dependencies": { "react": "^18.3.1", "react-dom": "^18.3.1" },
  "devDependencies": { "@types/react": "^18.3.3", "@types/react-dom": "^18.3.0", "@vitejs/plugin-react": "^4.3.1", "autoprefixer": "^10.4.19", "postcss": "^8.4.39", "tailwindcss": "^3.4.6", "typescript": "^5.5.0", "vite": "^5.3.4" }
}
```

## `client/postcss.config.js`

```js
export default { plugins: { tailwindcss: {}, autoprefixer: {} } };
```

## `client/src/App.tsx`

```tsx
import { useCallback, useEffect, useState } from 'react';
import { api, Generation, getToken, User } from './api';
import Auth from './pages/Auth';
import Generate from './pages/Generate';
import Dashboard from './pages/Dashboard';
import Profile from './pages/Profile';
const TABS = ['Create', 'Dashboard', 'History', 'Profile'] as const;
export default function App() {
  const [authed, setAuthed] = useState(!!getToken());
  const [tab, setTab] = useState<(typeof TABS)[number]>('Create');
  const [user, setUser] = useState<User | null>(null); const [list, setList] = useState<Generation[]>([]);
  const load = useCallback(async () => {
    try { setUser(await api<User>('/me')); setList(await api<Generation[]>('/generations')); }
    catch { localStorage.removeItem('veox_token'); setAuthed(false); }
  }, []);
  useEffect(() => { if (authed) load(); }, [authed, load]);
  if (!authed) return <Auth onDone={() => setAuthed(true)} />;
  if (!user) return <div className="grid min-h-screen place-items-center text-zinc-500">Loading…</div>;
  return (
    <div className="mx-auto max-w-6xl p-4 pb-24">
      <header className="mb-6 flex items-center justify-between">
        <div><h1 className="text-xl font-extrabold grad bg-clip-text text-transparent">VEOX AI STUDIO</h1><p className="hidden text-xs text-zinc-500 sm:block">Turn Your Imagination Into Reality.</p></div>
        <nav className="hidden gap-2 sm:flex">{TABS.map(t => <button key={t} onClick={() => setTab(t)} className={`pill ${t === tab ? 'pill-on' : ''}`}>{t}</button>)}</nav>
      </header>
      {tab === 'Create' && <Generate onCreated={load} />}
      {tab === 'Dashboard' && <Dashboard user={user} list={list} />}
      {tab === 'History' && <Dashboard user={user} list={list} full />}
      {tab === 'Profile' && <Profile user={user} reload={load} logout={() => setAuthed(false)} />}
      <nav className="fixed inset-x-0 bottom-0 flex justify-around border-t border-white/10 bg-black/80 p-2 backdrop-blur sm:hidden">
        {TABS.map(t => <button key={t} onClick={() => setTab(t)} className={`px-3 py-2 text-sm ${t === tab ? 'text-violet-400' : 'text-zinc-400'}`}>{t}</button>)}
      </nav>
    </div>
  );
}
```

## `client/src/api.ts`

```tsx
const BASE = (import.meta.env.VITE_API_URL as string) || '/api';
export interface Generation { id: number; provider: string; prompt: string; style: string; duration: number; ratio: string; status: 'processing' | 'completed' | 'failed'; video_url: string | null; error: string | null; created_at: string; }
export interface User { id: number; email: string; name: string; created_at: string; }
export interface ProviderInfo { id: string; label: string; configured: boolean; }
export const getToken = () => localStorage.getItem('veox_token');
export const setToken = (t: string | null) => (t ? localStorage.setItem('veox_token', t) : localStorage.removeItem('veox_token'));

async function raw(path: string, init: RequestInit = {}) {
  const t = getToken();
  const r = await fetch(BASE + path, { ...init, headers: { 'Content-Type': 'application/json', ...(t ? { Authorization: `Bearer ${t}` } : {}), ...init.headers } });
  if (!r.ok) throw new Error(((await r.json().catch(() => ({}))) as any).error || `Request failed (${r.status})`);
  return r;
}
export const api = async <T,>(path: string, body?: unknown, method = body ? 'POST' : 'GET'): Promise<T> =>
  (await raw(path, { method, body: body ? JSON.stringify(body) : undefined })).json();
export async function download(g: Generation) {
  const blob = await (await raw(`/generations/${g.id}/download`)).blob();
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `veox-${g.id}.mp4`; a.click(); URL.revokeObjectURL(a.href);
}
```

## `client/src/components/GenCard.tsx`

```tsx
import { useState } from 'react';
import { Generation, download } from '../api';
const color = { processing: 'text-amber-300', completed: 'text-emerald-400', failed: 'text-red-400' };
export default function GenCard({ g }: { g: Generation }) {
  const [err, setErr] = useState('');
  return (
    <div className="card space-y-3">
      {g.video_url ? <video src={g.video_url} controls playsInline className="w-full rounded-xl bg-black max-h-96" />
        : <div className="relative h-24 overflow-hidden rounded-xl bg-black/50 grid place-items-center text-sm text-zinc-500">{g.status === 'processing' ? <><div className="bar absolute bottom-0 left-0 right-0 h-1 overflow-hidden" />Rendering…</> : 'No video'}</div>}
      <p className="text-sm line-clamp-2">{g.prompt}</p>
      <div className="flex flex-wrap items-center justify-between gap-2 text-xs text-zinc-400">
        <span>{g.style} · {g.duration}s · {g.ratio} · <b className={color[g.status]}>{g.status}</b></span>
        {g.status === 'completed' && <button className="pill !py-1" onClick={() => download(g).catch(e => setErr(e.message))}>Download</button>}
      </div>
      {(g.error || err) && <p className="text-xs text-red-400">{g.error || err}</p>}
    </div>
  );
}
```

## `client/src/index.css`

```css
@tailwind base; @tailwind components; @tailwind utilities;
body { @apply bg-[#08080c] text-zinc-100 font-sans antialiased; background-image: radial-gradient(ellipse at top, rgba(124,58,237,.18), transparent 60%); }
.grad { @apply bg-gradient-to-r from-violet-600 to-blue-500; }
.card { @apply rounded-2xl border border-white/10 bg-zinc-900/70 backdrop-blur p-4 sm:p-6; }
.pill { @apply rounded-full border border-white/10 px-4 py-2 text-sm text-zinc-300 transition hover:border-violet-500/60; }
.pill-on { @apply border-transparent bg-gradient-to-r from-violet-600 to-blue-500 text-white; }
.input { @apply w-full rounded-xl border border-white/10 bg-black/40 px-4 py-3 outline-none focus:border-violet-500; }
@keyframes slide { 0% { transform: translateX(-100%) } 100% { transform: translateX(350%) } }
.bar::after { content: ''; @apply absolute inset-y-0 w-1/3 grad rounded-full; animation: slide 1.4s ease-in-out infinite; }
```

## `client/src/main.tsx`

```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css';
ReactDOM.createRoot(document.getElementById('root')!).render(<React.StrictMode><App /></React.StrictMode>);
```

## `client/src/pages/Auth.tsx`

```tsx
import { FormEvent, useState } from 'react';
import { api, setToken } from '../api';
export default function Auth({ onDone }: { onDone: () => void }) {
  const [mode, setMode] = useState<'login' | 'register'>('login');
  const [f, setF] = useState({ name: '', email: '', password: '' });
  const [err, setErr] = useState(''); const [busy, setBusy] = useState(false);
  const submit = async (e: FormEvent) => {
    e.preventDefault(); setBusy(true); setErr('');
    try { setToken((await api<{ token: string }>(`/auth/${mode}`, f)).token); onDone(); }
    catch (x: any) { setErr(x.message); } finally { setBusy(false); }
  };
  return (
    <div className="min-h-screen grid place-items-center p-4">
      <form onSubmit={submit} className="card w-full max-w-sm space-y-4">
        <h1 className="text-3xl font-extrabold grad bg-clip-text text-transparent">VEOX AI STUDIO</h1>
        <p className="text-sm text-zinc-400">Turn Your Imagination Into Reality.</p>
        {mode === 'register' && <input className="input" placeholder="Name" value={f.name} onChange={e => setF({ ...f, name: e.target.value })} />}
        <input className="input" type="email" placeholder="Email" value={f.email} onChange={e => setF({ ...f, email: e.target.value })} />
        <input className="input" type="password" placeholder="Password (8+ characters)" value={f.password} onChange={e => setF({ ...f, password: e.target.value })} />
        {err && <p className="text-sm text-red-400">{err}</p>}
        <button disabled={busy} className="grad w-full rounded-xl py-3 font-semibold disabled:opacity-50">{busy ? 'Please wait…' : mode === 'login' ? 'Sign in' : 'Create account'}</button>
        <button type="button" className="w-full text-sm text-zinc-400" onClick={() => setMode(mode === 'login' ? 'register' : 'login')}>{mode === 'login' ? 'New here? Create an account' : 'Have an account? Sign in'}</button>
      </form>
    </div>
  );
}
```

## `client/src/pages/Dashboard.tsx`

```tsx
import { Generation, User } from '../api';
import GenCard from '../components/GenCard';
export default function Dashboard({ user, list, full }: { user: User; list: Generation[]; full?: boolean }) {
  const done = list.filter(g => g.status === 'completed').length, active = list.filter(g => g.status === 'processing').length;
  return (
    <div className="space-y-6">
      {!full && <>
        <h2 className="text-2xl font-bold">Welcome back, {user.name}</h2>
        <div className="grid grid-cols-3 gap-3">
          {[['Total', list.length], ['Completed', done], ['In progress', active]].map(([k, v]) => <div key={k} className="card text-center"><div className="text-3xl font-extrabold grad bg-clip-text text-transparent">{v}</div><div className="text-xs text-zinc-400">{k}</div></div>)}
        </div></>}
      <h3 className="text-lg font-semibold">{full ? 'Generation history' : 'Recent generations'}</h3>
      {list.length === 0 ? <p className="text-zinc-500">No videos yet. Create your first one!</p>
        : <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">{(full ? list : list.slice(0, 6)).map(g => <GenCard key={g.id} g={g} />)}</div>}
    </div>
  );
}
```

## `client/src/pages/Generate.tsx`

```tsx
import { useEffect, useRef, useState } from 'react';
import { api, Generation, ProviderInfo } from '../api';
import GenCard from '../components/GenCard';
const STYLES = ['Cinematic', 'Realistic', 'Anime', '3D Animation', 'Cartoon', 'Documentary', 'Fantasy'];
const Pills = <T extends string | number>({ items, value, set, fmt = String }: { items: T[]; value: T; set: (v: T) => void; fmt?: (v: T) => string }) => (
  <div className="flex flex-wrap gap-2">{items.map(i => <button key={String(i)} type="button" onClick={() => set(i)} className={`pill ${i === value ? 'pill-on' : ''}`}>{fmt(i)}</button>)}</div>
);
export default function Generate({ onCreated }: { onCreated: () => void }) {
  const [providers, setProviders] = useState<ProviderInfo[]>([]);
  const [prompt, setPrompt] = useState(''); const [model, setModel] = useState('model-1');
  const [style, setStyle] = useState('Cinematic'); const [duration, setDuration] = useState(5); const [ratio, setRatio] = useState('16:9');
  const [image, setImage] = useState<string | null>(null);
  const [gen, setGen] = useState<Generation | null>(null);
  const [err, setErr] = useState(''); const [busy, setBusy] = useState(false); const [enh, setEnh] = useState(false);
  const timer = useRef<number>();
  useEffect(() => { api<ProviderInfo[]>('/providers').then(setProviders).catch(() => {}); return () => clearInterval(timer.current); }, []);
  const current = providers.find(p => p.id === model);

  const poll = (id: number) => {
    clearInterval(timer.current);
    timer.current = window.setInterval(async () => {
      try { const g = await api<Generation>(`/generations/${id}`); setGen(g); if (g.status !== 'processing') { clearInterval(timer.current); onCreated(); } } catch {}
    }, 5000);
  };
  const generate = async () => {
    setErr(''); setBusy(true); setGen(null);
    try { const g = await api<Generation>('/generations', { prompt, style, duration, ratio, model, image }); setGen(g); poll(g.id); }
    catch (e: any) { setErr(e.message); } finally { setBusy(false); }
  };
  const enhance = async () => {
    setEnh(true); setErr('');
    try { setPrompt((await api<{ prompt: string }>('/enhance', { prompt })).prompt); } catch (e: any) { setErr(e.message); } finally { setEnh(false); }
  };
  const pick = (f?: File) => {
    if (!f) return; if (f.size > 8e6) return setErr('Image must be under 8 MB.');
    const r = new FileReader(); r.onload = () => setImage(String(r.result)); r.readAsDataURL(f);
  };
  return (
    <div className="grid gap-6 lg:grid-cols-2">
      <div className="card space-y-5">
        {current && !current.configured && <div className="rounded-xl border border-amber-500/40 bg-amber-500/10 p-3 text-sm text-amber-200">Generation isn't connected for this model yet. Add its API key to <code>server/.env</code> to enable it.</div>}
        <textarea value={prompt} onChange={e => setPrompt(e.target.value)} rows={5} placeholder="Describe the video you want to create…" className="input resize-none text-base" />
        <div className="flex flex-wrap gap-2">
          <button onClick={enhance} disabled={!prompt || enh} className="pill disabled:opacity-40">{enh ? 'Enhancing…' : '✨ Enhance prompt'}</button>
          <label className="pill cursor-pointer">{image ? 'Change image' : '🖼 Upload image'}<input type="file" accept="image/png,image/jpeg,image/webp" hidden onChange={e => pick(e.target.files?.[0])} /></label>
          {image && <button className="pill" onClick={() => setImage(null)}>Remove</button>}
        </div>
        {image && <img src={image} alt="Source" className="h-28 rounded-xl object-cover" />}
        <div><p className="mb-2 text-xs uppercase tracking-wider text-zinc-500">Video model</p><Pills items={providers.length ? providers.map(p => p.id) : ['model-1', 'model-2', 'model-3']} value={model} set={setModel} fmt={v => v.replace('model-', 'Model ')} /></div>
        <div><p className="mb-2 text-xs uppercase tracking-wider text-zinc-500">Style</p><Pills items={STYLES} value={style} set={setStyle} /></div>
        <div><p className="mb-2 text-xs uppercase tracking-wider text-zinc-500">Duration</p><Pills items={[5, 10, 15]} value={duration} set={setDuration} fmt={v => `${v} seconds`} /></div>
        <div><p className="mb-2 text-xs uppercase tracking-wider text-zinc-500">Ratio</p><Pills items={['9:16', '16:9', '1:1']} value={ratio} set={setRatio} /></div>
        {err && <p className="text-sm text-red-400">{err}</p>}
        <button onClick={generate} disabled={busy || !prompt.trim() || gen?.status === 'processing'} className="grad w-full rounded-xl py-4 text-lg font-bold tracking-wide shadow-lg shadow-violet-900/40 transition hover:brightness-110 disabled:opacity-40">{busy ? 'Submitting…' : 'GENERATE VIDEO'}</button>
      </div>
      <div>{gen ? <GenCard g={gen} /> : <div className="card grid h-64 place-items-center text-zinc-500">Your video preview will appear here</div>}</div>
    </div>
  );
}
```

## `client/src/pages/Profile.tsx`

```tsx
import { useState } from 'react';
import { api, setToken, User } from '../api';
export default function Profile({ user, reload, logout }: { user: User; reload: () => void; logout: () => void }) {
  const [name, setName] = useState(user.name); const [msg, setMsg] = useState('');
  const save = async () => { try { await api('/me', { name }, 'PATCH'); setMsg('Saved.'); reload(); } catch (e: any) { setMsg(e.message); } };
  return (
    <div className="card max-w-md space-y-4">
      <div className="grid h-16 w-16 place-items-center rounded-full grad text-2xl font-bold">{user.name[0]?.toUpperCase()}</div>
      <p className="text-sm text-zinc-400">{user.email} · joined {new Date(user.created_at).toLocaleDateString()}</p>
      <input className="input" value={name} onChange={e => setName(e.target.value)} />
      <div className="flex gap-2"><button onClick={save} className="grad rounded-xl px-5 py-2 font-semibold">Save</button><button onClick={() => { setToken(null); logout(); }} className="pill">Sign out</button></div>
      {msg && <p className="text-sm text-zinc-400">{msg}</p>}
    </div>
  );
}
```

## `client/tailwind.config.js`

```js
export default { content: ['./index.html', './src/**/*.{ts,tsx}'], theme: { extend: { fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] } } } };
```

## `client/tsconfig.json`

```json
{ "compilerOptions": { "target": "ES2020", "lib": ["ES2020", "DOM"], "module": "ESNext", "moduleResolution": "bundler", "jsx": "react-jsx", "strict": true, "skipLibCheck": true, "noEmit": true }, "include": ["src", "vite.config.ts"] }
```

## `client/vercel.json`

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

## `client/vite.config.ts`

```tsx
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
export default defineConfig({ plugins: [react()], server: { proxy: { '/api': 'http://localhost:8787' } } });
```

## `server/.env.example`

```
PORT=8787
JWT_SECRET=change-me-to-a-long-random-string
CLIENT_ORIGIN=http://localhost:5173
# Public URL of this server (needed so Luma can fetch uploaded images)
PUBLIC_BASE_URL=http://localhost:8787
# Provider keys (leave blank to disable)
KLING_ACCESS_KEY=
KLING_SECRET_KEY=
RUNWAY_API_KEY=
RUNWAY_T2V_MODEL=veo3.1_fast
RUNWAY_I2V_MODEL=gen4_turbo
LUMA_API_KEY=
# Optional: better prompt enhancement via Claude
ANTHROPIC_API_KEY=
```

## `server/package.json`

```json
{
  "name": "veox-server", "version": "1.0.0", "private": true,
  "scripts": { "dev": "tsx watch src/index.ts", "build": "tsc", "start": "node dist/index.js" },
  "dependencies": { "bcryptjs": "^2.4.3", "better-sqlite3": "^11.3.0", "cors": "^2.8.5", "dotenv": "^16.4.5", "express": "^4.19.2", "jsonwebtoken": "^9.0.2" },
  "devDependencies": { "@types/bcryptjs": "^2.4.6", "@types/better-sqlite3": "^7.6.11", "@types/cors": "^2.8.17", "@types/express": "^4.17.21", "@types/jsonwebtoken": "^9.0.6", "@types/node": "^20.14.0", "tsx": "^4.16.0", "typescript": "^5.5.0" }
}
```

## `server/src/db.ts`

```tsx
import Database from 'better-sqlite3';
import fs from 'fs';
fs.mkdirSync('data', { recursive: true });
export const db = new Database('data/veox.db');
db.pragma('journal_mode = WAL');
db.exec(`
CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, email TEXT UNIQUE NOT NULL, name TEXT NOT NULL, password_hash TEXT NOT NULL, created_at TEXT DEFAULT CURRENT_TIMESTAMP);
CREATE TABLE IF NOT EXISTS generations (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER NOT NULL, provider TEXT NOT NULL, task_id TEXT, prompt TEXT NOT NULL, style TEXT, duration INTEGER, ratio TEXT, image_url TEXT, status TEXT NOT NULL DEFAULT 'processing', video_url TEXT, error TEXT, created_at TEXT DEFAULT CURRENT_TIMESTAMP, FOREIGN KEY(user_id) REFERENCES users(id));
`);
```

## `server/src/index.ts`

```tsx
import 'dotenv/config';
import express, { NextFunction, Request, Response } from 'express';
import cors from 'cors';
import fs from 'fs';
import path from 'path';
import { Readable } from 'stream';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { db } from './db';
import { providers, providerStatus } from './providers';

const SECRET = process.env.JWT_SECRET;
if (!SECRET) throw new Error('JWT_SECRET is required (see .env.example)');
const app = express();
app.use(cors({ origin: process.env.CLIENT_ORIGIN || true }));
app.use(express.json({ limit: '12mb' }));
fs.mkdirSync('uploads', { recursive: true });
app.use('/uploads', express.static('uploads'));

const wrap = (fn: (req: any, res: Response) => Promise<any>) => (req: Request, res: Response, next: NextFunction) => fn(req, res).catch(next);
const auth = (req: any, res: Response, next: NextFunction) => {
  try { req.uid = (jwt.verify((req.headers.authorization || '').replace('Bearer ', ''), SECRET) as any).uid; next(); }
  catch { res.status(401).json({ error: 'Please sign in.' }); }
};
const sign = (uid: number) => jwt.sign({ uid }, SECRET, { expiresIn: '14d' });

app.post('/api/auth/register', wrap(async (req, res) => {
  const { email, name, password } = req.body;
  if (!email || !name || !password || password.length < 8) return res.status(400).json({ error: 'Name, email and a password of 8+ characters are required.' });
  if (db.prepare('SELECT 1 FROM users WHERE email=?').get(email)) return res.status(409).json({ error: 'Email already registered.' });
  const r = db.prepare('INSERT INTO users(email,name,password_hash) VALUES(?,?,?)').run(email.toLowerCase(), name, await bcrypt.hash(password, 10));
  res.json({ token: sign(Number(r.lastInsertRowid)) });
}));
app.post('/api/auth/login', wrap(async (req, res) => {
  const u: any = db.prepare('SELECT * FROM users WHERE email=?').get(String(req.body.email || '').toLowerCase());
  if (!u || !(await bcrypt.compare(req.body.password || '', u.password_hash))) return res.status(401).json({ error: 'Invalid email or password.' });
  res.json({ token: sign(u.id) });
}));
app.get('/api/me', auth, wrap(async (req, res) => {
  res.json(db.prepare('SELECT id,email,name,created_at FROM users WHERE id=?').get(req.uid));
}));
app.patch('/api/me', auth, wrap(async (req, res) => {
  if (!req.body.name) return res.status(400).json({ error: 'Name required.' });
  db.prepare('UPDATE users SET name=? WHERE id=?').run(req.body.name, req.uid);
  res.json({ ok: true });
}));
app.get('/api/providers', (_q, res) => { res.json(providerStatus()); });

app.post('/api/enhance', auth, wrap(async (req, res) => {
  const p = String(req.body.prompt || '').trim();
  if (!p) return res.status(400).json({ error: 'Write a prompt first.' });
  if (process.env.ANTHROPIC_API_KEY) {
    const r = await fetch('https://api.anthropic.com/v1/messages', { method: 'POST',
      headers: { 'x-api-key': process.env.ANTHROPIC_API_KEY, 'anthropic-version': '2023-06-01', 'content-type': 'application/json' },
      body: JSON.stringify({ model: 'claude-sonnet-4-6', max_tokens: 400, messages: [{ role: 'user', content: `Rewrite this as a vivid, concrete text-to-video prompt (subject, action, camera movement, lighting, mood) in under 80 words. Reply with the prompt only.\n\n${p}` }] }) });
    if (r.ok) return res.json({ prompt: ((await r.json()) as any).content?.[0]?.text?.trim() || p });
  }
  res.json({ prompt: `${p}. Smooth camera movement, dramatic lighting, rich detail, high-quality motion, shallow depth of field.` });
}));

app.post('/api/generations', auth, wrap(async (req, res) => {
  const { prompt, style, duration, ratio, model, image } = req.body;
  const provider = providers[model];
  if (!provider) return res.status(400).json({ error: 'Unknown model.' });
  if (!provider.configured()) return res.status(503).json({ error: `Generation is not connected yet: no API key is configured for ${provider.label}. Add it to server/.env.` });
  if (!prompt || !['9:16', '16:9', '1:1'].includes(ratio) || ![5, 10, 15].includes(duration)) return res.status(400).json({ error: 'Invalid prompt, ratio or duration.' });
  let imageUrl: string | undefined;
  if (image) {
    const m = /^data:image\/(png|jpe?g|webp);base64,(.+)$/.exec(image);
    if (!m) return res.status(400).json({ error: 'Image must be PNG, JPG or WEBP.' });
    const name = `${Date.now()}-${Math.random().toString(36).slice(2)}.${m[1] === 'jpeg' ? 'jpg' : m[1]}`;
    fs.writeFileSync(path.join('uploads', name), Buffer.from(m[2], 'base64'));
    imageUrl = `${process.env.PUBLIC_BASE_URL || ''}/uploads/${name}`;
  }
  const full = style ? `${prompt}. Style: ${style}.` : prompt;
  let taskId: string;
  try { taskId = await provider.create({ prompt: full, duration, ratio, imageUrl, imageDataUri: image }); }
  catch (e: any) { return res.status(502).json({ error: e.message }); }
  const r = db.prepare('INSERT INTO generations(user_id,provider,task_id,prompt,style,duration,ratio,image_url) VALUES(?,?,?,?,?,?,?,?)').run(req.uid, model, taskId, prompt, style, duration, ratio, imageUrl || null);
  res.json(db.prepare('SELECT * FROM generations WHERE id=?').get(r.lastInsertRowid));
}));

app.get('/api/generations', auth, wrap(async (req, res) => {
  res.json(db.prepare('SELECT * FROM generations WHERE user_id=? ORDER BY id DESC LIMIT 100').all(req.uid));
}));
app.get('/api/generations/:id', auth, wrap(async (req, res) => {
  const g: any = db.prepare('SELECT * FROM generations WHERE id=? AND user_id=?').get(req.params.id, req.uid);
  if (!g) return res.status(404).json({ error: 'Not found.' });
  if (g.status === 'processing') {
    try {
      const p = await providers[g.provider].poll(g.task_id);
      if (p.status !== 'processing') {
        db.prepare('UPDATE generations SET status=?, video_url=?, error=? WHERE id=?').run(p.status, p.videoUrl || null, p.error || null, g.id);
        return res.json(db.prepare('SELECT * FROM generations WHERE id=?').get(g.id));
      }
    } catch (e: any) { console.error('poll failed', e.message); }
  }
  res.json(g);
}));
app.get('/api/generations/:id/download', auth, wrap(async (req, res) => {
  const g: any = db.prepare('SELECT * FROM generations WHERE id=? AND user_id=?').get(req.params.id, req.uid);
  if (!g?.video_url) return res.status(404).json({ error: 'Video not ready.' });
  const r = await fetch(g.video_url);
  if (!r.ok || !r.body) return res.status(502).json({ error: 'Provider link expired. Regenerate the video.' });
  res.setHeader('Content-Type', 'video/mp4');
  res.setHeader('Content-Disposition', `attachment; filename="veox-${g.id}.mp4"`);
  Readable.fromWeb(r.body as any).pipe(res);
}));

app.use((e: Error, _q: Request, res: Response, _n: NextFunction) => { console.error(e); res.status(500).json({ error: 'Server error.' }); });
app.listen(Number(process.env.PORT) || 8787, () => console.log('VEOX server running'));
```

## `server/src/providers/index.ts`

```tsx
import { Provider } from './types';
import { kling } from './kling';
import { runway } from './runway';
import { luma } from './luma';
// UI "Model 1/2/3" map to these providers. Register new adapters here.
export const providers: Record<string, Provider> = { 'model-1': kling, 'model-2': runway, 'model-3': luma };
export const providerStatus = () => Object.entries(providers).map(([id, p]) => ({ id, label: p.label, configured: p.configured() }));
```

## `server/src/providers/kling.ts`

```tsx
import jwt from 'jsonwebtoken';
import { Provider, http } from './types';
const B = 'https://api.klingai.com/v1/videos';
const token = () => {
  const now = Math.floor(Date.now() / 1000);
  return jwt.sign({ iss: process.env.KLING_ACCESS_KEY, exp: now + 1800, nbf: now - 5 }, process.env.KLING_SECRET_KEY!, { algorithm: 'HS256', header: { alg: 'HS256', typ: 'JWT' } });
};
const h = () => ({ Authorization: `Bearer ${token()}`, 'Content-Type': 'application/json' });
const kind = new Map<string, string>(); // task -> endpoint (rebuilt from task id prefix below)
export const kling: Provider = {
  id: 'kling', label: 'Kling AI',
  configured: () => !!(process.env.KLING_ACCESS_KEY && process.env.KLING_SECRET_KEY),
  async create(i) {
    const img = i.imageDataUri?.split(',')[1] || i.imageUrl;
    const body: any = { model_name: 'kling-v1', prompt: i.prompt, duration: i.duration <= 5 ? '5' : '10', aspect_ratio: i.ratio };
    if (img) body.image = img;
    const ep = img ? 'image2video' : 'text2video';
    const j = await http(`${B}/${ep}`, { method: 'POST', headers: h(), body: JSON.stringify(body) });
    if (j.code !== 0) throw new Error(`Kling: ${j.message}`);
    return `${ep}:${j.data.task_id}`;
  },
  async poll(id) {
    const [ep, task] = id.split(':');
    const j = await http(`${B}/${ep}/${task}`, { headers: h() });
    const s = j.data?.task_status;
    if (s === 'succeed') return { status: 'completed', videoUrl: j.data.task_result?.videos?.[0]?.url };
    if (s === 'failed') return { status: 'failed', error: j.data.task_status_msg || 'Generation failed' };
    return { status: 'processing' };
  },
};
```

## `server/src/providers/luma.ts`

```tsx
import { Provider, http } from './types';
const B = 'https://api.lumalabs.ai/dream-machine/v1/generations';
const h = () => ({ Authorization: `Bearer ${process.env.LUMA_API_KEY}`, 'Content-Type': 'application/json' });
export const luma: Provider = {
  id: 'luma', label: 'Luma AI',
  configured: () => !!process.env.LUMA_API_KEY,
  async create(i) {
    const body: any = { prompt: i.prompt, model: 'ray-2', aspect_ratio: i.ratio, duration: i.duration <= 5 ? '5s' : '9s' };
    if (i.imageUrl) body.keyframes = { frame0: { type: 'image', url: i.imageUrl } };
    return (await http(B, { method: 'POST', headers: h(), body: JSON.stringify(body) })).id;
  },
  async poll(id) {
    const j = await http(`${B}/${id}`, { headers: h() });
    if (j.state === 'completed') return { status: 'completed', videoUrl: j.assets?.video };
    if (j.state === 'failed') return { status: 'failed', error: j.failure_reason || 'Generation failed' };
    return { status: 'processing' };
  },
};
```

## `server/src/providers/runway.ts`

```tsx
import { Provider, http } from './types';
const B = 'https://api.dev.runwayml.com/v1';
const h = () => ({ Authorization: `Bearer ${process.env.RUNWAY_API_KEY}`, 'Content-Type': 'application/json', 'X-Runway-Version': '2024-11-06' });
const RATIO = { '16:9': '1280:720', '9:16': '720:1280', '1:1': '960:960' } as const;
export const runway: Provider = {
  id: 'runway', label: 'Runway',
  configured: () => !!process.env.RUNWAY_API_KEY,
  async create(i) {
    const img = i.imageDataUri || i.imageUrl;
    const body: any = { promptText: i.prompt, ratio: RATIO[i.ratio], duration: i.duration <= 5 ? 5 : 10 };
    if (img) body.promptImage = img, body.model = process.env.RUNWAY_I2V_MODEL || 'gen4_turbo';
    else body.model = process.env.RUNWAY_T2V_MODEL || 'veo3.1_fast';
    const j = await http(`${B}/${img ? 'image_to_video' : 'text_to_video'}`, { method: 'POST', headers: h(), body: JSON.stringify(body) });
    return j.id;
  },
  async poll(id) {
    const j = await http(`${B}/tasks/${id}`, { headers: h() });
    if (j.status === 'SUCCEEDED') return { status: 'completed', videoUrl: j.output?.[0] };
    if (j.status === 'FAILED' || j.status === 'CANCELLED') return { status: 'failed', error: j.failure || 'Generation failed' };
    return { status: 'processing' };
  },
};
```

## `server/src/providers/types.ts`

```tsx
export type Ratio = '9:16' | '16:9' | '1:1';
export interface CreateInput { prompt: string; duration: number; ratio: Ratio; imageUrl?: string; imageDataUri?: string; }
export interface PollResult { status: 'processing' | 'completed' | 'failed'; videoUrl?: string; error?: string; }
export interface Provider { id: string; label: string; configured(): boolean; create(i: CreateInput): Promise<string>; poll(taskId: string): Promise<PollResult>; }
export async function http(url: string, init: RequestInit) {
  const r = await fetch(url, init);
  const text = await r.text();
  let j: any; try { j = JSON.parse(text); } catch { j = { raw: text }; }
  if (!r.ok) throw new Error(`Provider error ${r.status}: ${j.message || j.error || j.detail || text.slice(0, 200)}`);
  return j;
}
```

## `server/tsconfig.json`

```json
{ "compilerOptions": { "target": "ES2022", "module": "commonjs", "outDir": "dist", "rootDir": "src", "strict": true, "esModuleInterop": true, "skipLibCheck": true } }
```
