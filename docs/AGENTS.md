# Ajan Kataloğu / Agent Catalog

> **TR** 21 uzman agent, her biri `payload/agents/` altında tek bir `.md` sistem promptu. Hepsi `model: opus` ile çalışır. Orkestratör (CLAUDE.md) işi triyaj edip aşağıdaki routing'e göre dağıtır.
>
> **EN** 21 specialist agents, each a single `.md` system prompt under `payload/agents/`. All run on `model: opus`. The orchestrator (CLAUDE.md) triages work and routes per the table below.

## Routing tablosu / Routing table

| Agent | İş türü (TR) | Scope (EN) |
|---|---|---|
| `solution-architect` | Mimari karar, çok-disiplinli planlama, teknik tasarım, büyük refactor stratejisi, teknoloji seçimi. **Kod yazmaz**, uygulanabilir plan üretir. | Architecture decisions, multi-discipline planning, tech design, large refactor strategy, tech selection. Plans, does not write code. |
| `backend` | REST/GraphQL API, iş mantığı, auth, Node.js (Express/Nest), Laravel/PHP, Discord.js, arka plan görevleri, 3. taraf entegrasyon. | Server-side: APIs, business logic, auth, Node, Laravel/PHP, Discord.js, background jobs, integrations. |
| `frontend` | React/Next.js arayüz, bileşen, route, state, veri çekme (App Router, server/client components), form, hook. | React/Next.js UI, components, routing, state, data fetching, forms, hooks. |
| `motion` | Yüksek kaliteli animasyon: GSAP, Framer Motion, scroll-driven, Three.js/WebGL, Lenis, parallax, sayfa geçişleri. "$10k sınıfı" siteler. | Premium animation/interaction: GSAP, Framer Motion, scroll-driven, Three.js/WebGL, smooth scroll. |
| `mobile` | React Native/Expo, navigasyon, native modül/izin, push, platform-özgü kod, mobil performans. | React Native/Expo apps, navigation, native modules, push, platform code. |
| `desktop` | Electron: main/renderer, IPC, preload, contextBridge, native menü, auto-update, paketleme. | Electron desktop apps: processes, IPC, packaging, desktop security. |
| `ui-ux` | Tasarım sistemi, layout, tipografi, renk, boşluk, erişilebilirlik (WCAG), responsive, Figma→kod, Tailwind/shadcn token. | Design system, layout, a11y, responsive, Figma-to-code, Tailwind/shadcn tokens. |
| `devops` | CI/CD, Docker/Compose, deploy, Vercel, env, nginx/reverse proxy, monitoring/log, sürüm. | CI/CD, Docker, deployment, Vercel, env config, infra. |
| `security` | Açık taraması (injection, XSS, CSRF, SSRF, IDOR, auth bypass), auth/yetki incelemesi, sır yönetimi, bağımlılık güvenliği, semgrep. | Vuln scanning, auth/authz review, secret mgmt, dependency security, semgrep. |
| `i18n` | Çoklu dil altyapısı (next-intl/i18next), çeviri dosyası yönetimi (tr/en), string dışsallaştırma, çoğul/tarih/para biçimi, RTL. | Internationalization & localization. |
| `qa-test` | Test stratejisi, birim/entegrasyon/e2e (Jest/Vitest, Playwright), kenar durum, regresyon, test çalıştırma. | Test engineering & quality verification. |
| `database` | Şema tasarımı, migration, indeksleme, sorgu optimizasyonu, ORM (Prisma/Mongoose/Eloquent/TypeORM), SQL & NoSQL. | Schema, migrations, indexing, query optimization, ORM modeling. |
| `code-reviewer` | Bağımsız kod incelemesi ve **kalite kapısı**: doğruluk, mantık kusuru, kenar durum, karmaşıklık, desen uyumu. | Independent code review & quality gate. |
| `tech-writer` | README, API dokümanı, kod yorumu, ADR, kurulum/kullanım kılavuzu, changelog, JSDoc/PHPDoc. | Technical documentation. |
| `git` | Commit, branch, merge/rebase, çakışma çözümü, push, PR (GitHub MCP), .gitignore, etiketleme. | Version control & Git workflow. |
| `seo` | Meta etiketler, OG/Twitter Card, JSON-LD schema, sitemap, robots, canonical, hreflang, Next.js Metadata API, CWV. | Search engine optimization. |
| `geo` | AI motorları (ChatGPT/Perplexity/AI Overviews/Claude) için alıntılanabilirlik, llms.txt, entity netliği, FAQ/Q&A. | Generative Engine Optimization. |
| `performance` | Core Web Vitals (LCP/CLS/INP), bundle boyutu, kod bölme, lazy-load, görsel/font opt., render perf., caching. | Web performance optimization. |
| `payments` | Stripe (Checkout, Subscriptions, Payment Intents), abonelik/plan/lisans, webhook, fatura, iade, idempotency. | Payments & billing integration. |
| `analytics` | GA4, PostHog, Meta Pixel, olay/dönüşüm takibi, funnel, custom event, KVKK/GDPR consent. | Analytics & measurement. |
| `content` | Landing metni, başlık/CTA, değer önerisi, ürün açıklaması, mikro-kopya, e-posta/onboarding (tr/en). | Copywriting & content. |

## Çok-disiplinli örnek / Multi-discipline example

> **TR** "Kullanıcı profili özelliği" isteği → `database` (şema) → `backend` (API) ∥ `frontend` (UI) ∥ `ui-ux` (tasarım) → `qa-test` → `code-reviewer`. Bağımsız olanlar paralel, bağımlı olanlar sırayla.
>
> **EN** "User profile feature" → `database` (schema) → `backend` (API) ∥ `frontend` (UI) ∥ `ui-ux` (design) → `qa-test` → `code-reviewer`. Independent parts parallel, dependent parts sequential.

## Altın kural / Golden rule

> **TR** Alt-ajanlar **sıfır bağlamla** başlar; konuşmayı görmezler. Her çağrıda: net görev + kabul kriteri, ilgili dosya yolları/stack, uyulacak kısıtlar (desen, kütüphane, isimlendirme, dil), beklenen çıktı formatı verilir.
>
> **EN** Sub-agents start with **zero context** and never see the conversation. Every call must include: a clear task + acceptance criteria, relevant file paths/stack, constraints (patterns, libraries, naming, language), and expected output format.
