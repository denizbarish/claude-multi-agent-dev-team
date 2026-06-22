# Claude Multi-Agent Dev Team

> **TR** Tek bir Claude Code kurulumunu, etiketsiz iş gönderdiğinizde işi analiz edip doğru uzmanlara dağıtan bir **CTO orkestratör + 21 uzman agent + 55 skill + plugin** sistemine dönüştüren taşınabilir yapılandırma.
>
> **EN** A portable configuration that turns a single Claude Code install into a **CTO orchestrator + 21 specialist agents + 55 skills + plugins** system: you send work without tagging anyone, it triages, routes to the right specialists, runs a quality gate, and returns one coherent answer.

[Türkçe](#türkçe) · [English](#english) · [Mimari / Architecture](docs/ARCHITECTURE.md) · [Ajanlar / Agents](docs/AGENTS.md) · [Skill kataloğu / Skill catalog](docs/SKILLS.md)

---

## Türkçe

### Bu nedir?

Claude Code'un global yapılandırması (`~/.claude`) için hazır bir "geliştirme ekibi" şablonu. Ana fikir:

- **Etiket atmazsın.** İşi tarif edersin; ana döngü (orkestratör) onu **triyaj** eder, disiplinlere böler ve ilgili uzman alt-ajanları `Agent` aracıyla (gerektiğinde paralel) çağırır.
- **Kalite kapısı vardır.** Kod üreten her iş, "tamamlandı" denmeden önce `code-reviewer` (ve hassas işlerde `security` + `qa-test`) incelemesinden geçer.
- **Tek tutarlı cevap döner.** Uzman çıktıları birleştirilip Türkçe sunulur.

> Mimari gerçek: Claude Code'da alt-ajanlar başka alt-ajan çağıramaz. Tek orkestratör ana döngüdür; routing kararları tamamen ona aittir. Bu sistem o ana döngüye "nasıl bir CTO gibi davranacağını" öğretir.

### Depo yapısı

| Yol | Ne işe yarar |
|---|---|
| `payload/CLAUDE.md` | **Sistemin beyni.** Global orkestratör talimatları: triyaj, orkestrasyon akışı, routing tablosu, kalite kapısı, çıktı kuralları. `~/.claude/CLAUDE.md` olur. |
| `payload/agents/` | **21 uzman agent** (`.md`). Her biri tek disipline odaklı bir sistem promptu. `~/.claude/agents/` olur. |
| `payload/skills/` | **55 aktif skill** (her biri `SKILL.md` + `references/`). Framework uzmanlığı, tasarım, güvenlik, test, dokümantasyon. `~/.claude/skills/` olur. |
| `payload/memory/` | **Kişisel hafıza notları** (örnek şablon). Kullanıcı profili, çalışma kuralları, mimari ilkeler. Oturumlar arası kalıcı bağlam. |
| `payload/settings.snippet.json` | **Ayar parçası.** Model, efor seviyesi, etkin pluginler ve marketplace tanımları. `settings.json`'a merge edilir. |
| `payload/active-skills.txt` | Aktif skill isimlerinin düz listesi (kurulum doğrulaması için). |
| `INSTALL.md` | **Yeni makineye kurulum runbook'u.** Claude'a verip "bunu kur" diyebileceğin adım adım talimat. |
| `docs/` | Her alanın detaylı açıklaması: mimari, ajan kataloğu, skill kataloğu. |

### Nasıl çalışır (akış)

1. **Triyaj** — Gelen her mesaj üç kovadan birine girer: (1) sohbet/basit soru → doğrudan yanıt, (2) küçük tek-dosya iş → orkestratör kendi yapar, (3) gerçek geliştirme işi → orkestrasyon modu.
2. **Anla & Parçala** — Gereksinim netleştirilir, iş disiplinlere bölünür. Karmaşıksa önce `solution-architect` plan üretir.
3. **Dağıt** — Bağımsız parçalar **paralel**, bağımlı parçalar **sırayla** çağrılır. Örnek: `database` (şema) → `backend` (API) ∥ `frontend` (UI) ∥ `ui-ux` (tasarım).
4. **Kalite kapısı** — `code-reviewer` zorunlu; auth/ödeme/kullanıcı verisi dokunulduysa `security`; test edilebilir mantıkta `qa-test`.
5. **Birleştir** — Çıktılar tek tutarlı, kanıtlı (testler geçti / build başarılı) Türkçe cevaba toplanır.

Detay için: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

### Kurulum

`INSTALL.md` dosyasını Claude Code'a ver ve "bu sistemi bu makineye kur" de; adım adım yapar. Özet:

1. Repoyu clone et.
2. `payload/CLAUDE.md`, `agents/`, `skills/` → `~/.claude/` altına kopyala.
3. `payload/memory/` → `~/.claude/projects/<slug>/memory/` altına kopyala (slug = ana çalışma dizininin yol-slug'ı).
4. `payload/settings.snippet.json` → mevcut `settings.json`'a merge et.
5. Claude Code'u yeniden başlat; pluginler otomatik kurulur.

Tam runbook: [INSTALL.md](./INSTALL.md).

### Uyarlama

Bu repo bir **şablondur**. `payload/memory/` altındaki notlar örnek değerlerle gelir; kendi stack'ini, projelerini ve çalışma kurallarını oraya yaz. `payload/CLAUDE.md` içindeki dil (Türkçe) ve stack varsayımlarını kendine göre değiştir.

### Güvenlik notu

Bu repo **hiçbir sır içermez** (API anahtarı, token, parola, sunucu kimliği yok). Kendi kurulumunu paylaşmadan önce: memory notlarındaki gerçek proje/müşteri adlarını, `originSessionId` alanlarını ve makineye özel yolları temizle. Token'ları asla repoya koyma; ortam değişkeni olarak ver.

---

## English

### What is this?

A ready-made "dev team" template for Claude Code's global config (`~/.claude`). Core idea:

- **You don't tag anyone.** You describe the work; the main loop (orchestrator) **triages** it, splits it across disciplines, and calls specialist sub-agents via the `Agent` tool (in parallel when independent).
- **There is a quality gate.** Every code-producing task passes through `code-reviewer` (plus `security` + `qa-test` for sensitive work) before it's called done.
- **One coherent answer.** Specialist outputs are merged and presented back to you.

> Architectural fact: in Claude Code, sub-agents cannot call other sub-agents. The single orchestrator is the main loop; all routing decisions are its own. This system teaches that main loop to behave like a CTO.

### Repository layout

| Path | Purpose |
|---|---|
| `payload/CLAUDE.md` | **The brain.** Global orchestrator instructions: triage, orchestration flow, routing table, quality gate, output rules. Becomes `~/.claude/CLAUDE.md`. |
| `payload/agents/` | **21 specialist agents** (`.md`). Each a single-discipline system prompt. Becomes `~/.claude/agents/`. |
| `payload/skills/` | **55 active skills** (each `SKILL.md` + `references/`). Framework expertise, design, security, testing, docs. Becomes `~/.claude/skills/`. |
| `payload/memory/` | **Personal memory notes** (example template). User profile, working rules, architecture principles. Persistent cross-session context. |
| `payload/settings.snippet.json` | **Settings fragment.** Model, effort level, enabled plugins, marketplace definitions. Merged into `settings.json`. |
| `payload/active-skills.txt` | Flat list of active skill names (for install verification). |
| `INSTALL.md` | **New-machine install runbook.** Hand it to Claude and say "install this." |
| `docs/` | Detailed explanation of every area: architecture, agent catalog, skill catalog. |

### How it works (flow)

1. **Triage** — every incoming message lands in one of three buckets: (1) chat/simple question → direct answer, (2) small single-file task → orchestrator does it itself, (3) real dev work → orchestration mode.
2. **Understand & decompose** — clarify the requirement, split into disciplines. If complex, `solution-architect` produces a plan first.
3. **Dispatch** — independent parts run **in parallel**, dependent parts **sequentially**. e.g. `database` (schema) → `backend` (API) ∥ `frontend` (UI) ∥ `ui-ux` (design).
4. **Quality gate** — `code-reviewer` is mandatory; `security` when auth/payments/user-data is touched; `qa-test` for testable logic.
5. **Merge** — outputs collapse into one coherent, evidence-backed (tests pass / build green) answer.

More: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

### Install

Hand `INSTALL.md` to Claude Code and say "install this system on this machine"; it follows the steps. Summary:

1. Clone the repo.
2. Copy `payload/CLAUDE.md`, `agents/`, `skills/` → under `~/.claude/`.
3. Copy `payload/memory/` → `~/.claude/projects/<slug>/memory/` (slug = path-slug of your main working dir).
4. Merge `payload/settings.snippet.json` into your existing `settings.json`.
5. Restart Claude Code; plugins install automatically.

Full runbook: [INSTALL.md](./INSTALL.md).

### Customizing

This repo is a **template**. The notes under `payload/memory/` ship with example values; put your own stack, projects, and working rules there. Adjust the language (Turkish) and stack assumptions in `payload/CLAUDE.md` to your taste.

### Security note

This repo contains **no secrets** (no API keys, tokens, passwords, or server credentials). Before sharing your own setup: scrub real project/client names, `originSessionId` fields, and machine-specific paths from your memory notes. Never commit tokens; pass them as environment variables.

---

## Lisans / License

Kişisel yapılandırma şablonu. Paketlenen üçüncü taraf skill'ler kendi lisanslarına tabidir (ör. `payload/skills/huashu-design/LICENSE`).
Personal configuration template. Bundled third-party skills are subject to their own licenses (e.g. `payload/skills/huashu-design/LICENSE`).
