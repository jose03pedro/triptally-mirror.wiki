# Tech Surveys

## Frontend

We will be using Next.js, a **React** based framework for the frontend.

React has a huge ecosystem, plenty of integrations and a great support.

- Next.js (App Router) + TypeScript — chosen
  - SSR/SSG/ISR for public trip pages (SEO, social previews, fast first paint)
  - File‑based routing and API routes in one codebase
  - Great DX and seamless deploy on Vercel

- Alternative: React + Vite — considered
  - Great for pure SPAs; fastest dev server
  - Lacks built‑in SSR/SSG and routing conventions; adds migration risk later

Notes on other frameworks:

- Vue: has fewer resources and a smaller ecosystem compared to React; scalability generally weaker.
- Angular: worse performance compared to React and Vue; steeper learning curve.

## Backend

- Use Next.js Route Handlers (API routes) for backend endpoints within the same repository. This keeps sensitive info server‑side and speeds delivery.

## Fullstack Framework

- Next.js as a fullstack framework because it requires less configuration and it has built‑in features that speed up development like API routes, SSR and SSG, and better SEO support — essential for public trip pages.

- API Routes (Route Handlers) under `app/api/*` for auth, trips, expenses, flight enrichment (proxy to external flight providers), and currency rates.
- Server Components for data‑fetching, Server Actions for simple mutations without extra client boilerplate.
- Auth with NextAuth.js using session/JWT.
- Data access to MongoDB from server code only.
- Rendering: SSR for authenticated dashboards; ISR/SSG for public trip pages to optimize SEO and performance.

### Why Next.js (full‑stack) over alternatives

- Versus React + Vite (SPA): We need SEO, fast link previews, and public trip pages. Next.js gives SSR/SSG/ISR out of the box, avoiding a later migration and keeping one toolchain.
- Versus separate Node.js + Express backend: A single codebase (app + API routes) ships faster and avoids duplicate infra (CORS, auth tokens, deployments). We can still split services later when background jobs/websockets scale up.
- Versus NestJS: Excellent for large backends, but heavier setup and ceremony for the MVP. Next.js Route Handlers cover our CRUD/proxy needs now; Nest can be added later behind an API boundary if needed.
- Versus Remix/SvelteKit: Both are strong. Next.js wins here due to larger ecosystem, Vercel first‑class deploy, Server Components/Actions, and ISR for public pages.
- Versus Angular/Vue: Team proficiency and ecosystem depth favor React/Next. Angular’s learning curve and Vue’s smaller ecosystem are a mismatch for our timeline.

Non‑functional alignment

- Security: Keep provider keys server‑side in API routes; no secrets in the browser.
- Performance: SSR for dashboards; ISR for public pages; caching on provider calls.
- Maintainability: One repo/stack for UI and API; clear path to extract services later.
- Developer experience: File‑based routing, built‑in API routes, great local DX.

Trade‑offs and mitigations

- Vendor/platform coupling: Prefer standard Web APIs and avoid platform‑specific features so we can deploy on generic Node or another host.
- Long‑running tasks: Use scheduled jobs/queues (or a future worker service) instead of API route timeouts.

## Databases

- MongoDB is the chosen one because the trips are document‑based and it scales better than relational databases.

## APIs

- AviationStack/Flightradar24 for flight data
- TimeZoneDB for timezone information
- ExchangeRate.host for currency conversion

## Tools and frameworks

- **Version Control:** GitHub
- **Project Management:** GitHub Projects
- **Documentation:** GitHub Wiki
- **Deployment:** Vercel (full‑stack Next.js: app + API routes)
