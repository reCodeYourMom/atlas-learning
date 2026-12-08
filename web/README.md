# Atlas Learning — Front end (Next.js)

Bilingual **AR / EN front end with native RTL** for the 4 personas (student, teacher, academic admin, parent) + IT admin. Connected to the FastAPI API (`../src/api/app.py`).

## Stack
- **Next.js 14** (App Router) · TypeScript · Tailwind CSS
- **IBM Plex Sans + IBM Plex Sans Arabic** (consistent bilingual pairing, separate `line-height` per script)
- **Recharts** for aggregate data viz
- Bearer token auth (localStorage), `/api/*` proxy → FastAPI (no CORS in production)

## Getting started (dev)

Backend (from the repository root):
```bash
export DATABASE_URL="sqlite:///$(pwd)/atlas_demo.db"   # demo database (make demo-reset)
.venv/bin/python -m uvicorn src.api.app:app --port 8000
```

Front end (from `web/`):
```bash
npm install
npm run dev          # http://localhost:3000
```

### Demo accounts

No more in-app passwords or MFA (migration `0013_drop_direct_auth`, MFA delegated to
the IdP). Locally, there are two ways to open a session on an existing account:

- `OIDC_DEV_LOGIN=1` on the API side → `POST /dev/login {"email": …}` (SSO simulator, dev/tests);
- `DEMO_LOGIN_PASSWORD=…` on the API side → form on the `/login` page (demo mode; code in `demo/login.py`, not included in the production image).

The demo dataset accounts (`make demo-reset` at the root): `director@alnoor.demo`,
`teacher.{a,b,c}@alnoor.demo`, `student001..075@alnoor.demo`, `parent@alnoor.demo`,
`it.admin@alnoor.demo`, `linguist@alnoor.demo` — see `demo/README.md` §5.

## Screens (10, by persona)
| # | Screen | Route | Persona | Priority |
|---|---|---|---|---|
| A | Class view | `/teacher/[classroomId]` | teacher | P0 |
| B | **Student profile + causal diagnosis** (hero) | `/teacher/[classroomId]/s/[studentId]` | teacher | P0 |
| C | Remediation | (modal on the profile) | teacher | P0 |
| D | Adaptive session | `/student` | student | P1 |
| E | End of session | (state of `/student`) | student | P1 |
| F | School dashboard | `/admin/[schoolId]` | academic admin | P1 |
| G | Classes & licenses | `/admin/[schoolId]/classes` | academic admin | P2 |
| H | Report export | `/admin/[schoolId]/report` | academic admin | P2 |
| I | Trajectory (mobile-first) | `/parent/[studentId]` | parent | P1 |
| J | Security / SSO | `/it` | IT admin | P2 |

The **P0 demo journey**: class view → click a student → causal diagnosis ("stuck on X *because of* Y") → targeted remediation. This is what produces the "aha".

## Design principles followed
- **Causal diagnosis = hero**: root → gap chain, read in reading direction (mirrored in RTL), paired with a natural-language sentence.
- **Honest about uncertainty**: measured vs. estimated encoded visually (hatching + range), never a falsely precise score.
- **No red for gaps** on the student/parent side: an amber "next step".
- **Bilingual by design**: instant AR/EN switch, `dir` on `<html>`, Western numerals (`.num` stays LTR even on an RTL page), math never flipped.

## Architecture
```
app/                 routes (App Router) — one folder per screen
components/           UI kit + domain components (Mastery, DiagnosisBlock, RestitutionCard…)
  LanguageProvider    language + RTL context (guard against StrictMode double mount)
lib/
  api.ts              typed client (proxy /api/*)
  types.ts            types aligned with FastAPI payloads
  i18n.ts             EN/AR dictionary
  mastery.ts          mastery primitives (states, colors, Elo→level anchoring)
```

## Endpoints consumed
`/login` · `/me` · `/classrooms/{id}/gaps` · `/classrooms/{id}/students` ·
`/students/{id}/profile` · `/students/{id}/trajectory` · `/remediation/preview` ·
`/schools/{id}/overview` · `/sessions` (+ `next-item`, `responses`).
