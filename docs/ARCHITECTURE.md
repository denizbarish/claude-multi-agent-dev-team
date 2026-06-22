# Mimari / Architecture

> **TR** Sistemin nasıl düşündüğünü ve neden bu şekilde kurulduğunu açıklar.
>
> **EN** Explains how the system thinks and why it is built this way.

## 1. Temel kısıt / The core constraint

**TR** Claude Code'da alt-ajanlar (subagent) başka alt-ajan **çağıramaz**. Yani çok katmanlı bir ajan ağacı kuramazsın. Tek bir orkestratör vardır: **ana döngü**. Bütün routing kararları (hangi iş hangi uzmana) ana döngüye aittir. Bu sistemin tüm tasarımı bu gerçeğin üzerine oturur: `CLAUDE.md`, ana döngüye "bir CTO gibi davran, işi triyaj et, doğru uzmanı `Agent` aracıyla çağır" der.

**EN** In Claude Code, sub-agents **cannot** call other sub-agents. There is no multi-level agent tree. There is exactly one orchestrator: the **main loop**. All routing decisions belong to it. The whole design rests on this: `CLAUDE.md` tells the main loop to act like a CTO, triage the work, and call the right specialist via the `Agent` tool.

```
            Kullanıcı / User
                  │  (etiketsiz iş / untagged work)
                  ▼
        ┌──────────────────────┐
        │   Ana döngü / Main    │   ← CLAUDE.md = orkestratör beyni / orchestrator brain
        │   loop (CTO)          │
        └──────────┬───────────┘
                   │ Agent tool (paralel / parallel + sıralı / sequential)
      ┌────────────┼────────────┬───────────────┐
      ▼            ▼            ▼               ▼
  backend      frontend      ui-ux       database  ...  (21 uzman / specialists)
      │            │            │               │
      └────────────┴─────┬──────┴───────────────┘
                         ▼
                 code-reviewer  (+ security / qa-test)   ← kalite kapısı / quality gate
                         │
                         ▼
              Tek tutarlı cevap / one coherent answer
```

## 2. Triyaj / Triage

**TR** Her mesaj üç kovadan birine girer:

1. **Sohbet / basit soru** → orkestratör doğrudan yanıtlar, ajan çağırmaz.
2. **Küçük tek-dosya iş** → orkestratör kısa plan kurup kendi yapar; gerekirse tek uzman.
3. **Gerçek geliştirme işi** (özellik, çok-dosya, çok-disiplin, refactor, bug avı, deploy) → orkestrasyon modu.

Şüphede 3. kovaya meyleder, çünkü kullanıcı çok-ajanlı bir ekip ister.

**EN** Every message lands in one of three buckets: (1) chat/simple question → direct answer; (2) small single-file task → orchestrator does it itself; (3) real dev work → orchestration mode. When in doubt it leans to bucket 3.

## 3. Orkestrasyon akışı / Orchestration flow

| Adım / Step | TR | EN |
|---|---|---|
| **Anla / Understand** | Gereksinimi netleştir; bağlam eksikse repoyu keşfet veya `solution-architect`'i çağır. | Clarify the requirement; explore the repo or call `solution-architect` if complex. |
| **Parçala / Decompose** | İşi disiplinlere böl; hangi uzman(lar) gerekli? | Split into disciplines; which specialists are needed? |
| **Dağıt / Dispatch** | Bağımsız → paralel (aynı mesajda), bağımlı → sıralı. | Independent → parallel (one message), dependent → sequential. |
| **Kalite kapısı / Quality gate** | Kod üretildiyse Bölüm 4. | If code was produced, see section 4. |
| **Birleştir / Merge** | Çıktıları tek tutarlı, kanıtlı Türkçe cevaba topla. | Collapse outputs into one coherent, evidence-backed answer. |

## 4. Kalite kapısı / Quality gate

**TR** Kod üreten bir iş "tamamlandı" denmeden önce:

1. `code-reviewer` → bağımsız doğruluk/kalite incelemesi (**zorunlu**).
2. Auth/ödeme/kullanıcı verisi/dışa açık endpoint dokunulduysa → `security`.
3. Test edilebilir mantık eklendiyse → `qa-test` (mümkünse testleri çalıştır).
4. Kritik bulgular ilgili uzmana geri gider; temiz olana kadar döngü sürer.

Basit değişikliklerde kapı orantılıdır (gereksiz tören yok) ama doğruluk atlanmaz.

**EN** Before any code task is "done": (1) `code-reviewer` mandatory; (2) `security` if auth/payments/user-data/public endpoints touched; (3) `qa-test` if testable logic added (run tests if possible); (4) critical findings loop back to the specialist until clean. The gate is proportional for trivial changes but correctness is never skipped.

## 5. Altın kural: bağlam aktarımı / Golden rule: context passing

**TR** Alt-ajanlar sıfır bağlamla başlar ve konuşmayı görmez. Eksik bağlam = kusurlu sonuç. Her `Agent` çağrısı şunları içermeli: net görev + kabul kriteri, ilgili dosya yolları + proje yapısı + stack, uyulacak kısıtlar (mevcut desen, kütüphane, isimlendirme, dil), beklenen çıktı formatı.

**EN** Sub-agents begin with zero context and never see the conversation. Missing context = flawed output. Every `Agent` call must carry: task + acceptance criteria, file paths + structure + stack, constraints (patterns, libraries, naming, language), and the expected output format.

## 6. Çalışma ilkeleri / Working principles

- **TR** Mevcut desenleri taklit et; varsayma, build/test/lint ile doğrula; dürüst raporla; geri döndürülmesi zor/dışa dönük işlerde önce teyit al; tüm kod modüler ve ölçeklenebilir (tek sorumluluk, katman ayrımı, DRY ama over-engineering yok).
- **EN** Mimic existing patterns; don't assume, verify with build/test/lint; report honestly; confirm before irreversible/outward-facing actions; keep all code modular and scalable (single responsibility, layered, DRY without over-engineering).

## 7. Bileşenler nasıl birbirine bağlanır / How the pieces connect

| Bileşen / Component | Rol / Role |
|---|---|
| `CLAUDE.md` | Orkestratör beyni; triyaj + routing + kalite kapısı + çıktı kuralları. / Orchestrator brain. |
| `agents/*.md` | Tek disiplin sistem promptları; `Agent` aracıyla çağrılır. / Single-discipline system prompts. |
| `skills/*/SKILL.md` | İhtiyaç anında tetiklenen derin uzmanlık paketleri (framework, tasarım, güvenlik...). / On-demand expertise packs. |
| `memory/*` | Oturumlar arası kalıcı kişisel bağlam (profil, kurallar). / Persistent cross-session context. |
| `settings.snippet.json` | Model, efor, plugin ve marketplace yapılandırması. / Model, effort, plugins, marketplaces. |

Detaylı ajan listesi: [AGENTS.md](AGENTS.md). Skill kataloğu: [SKILLS.md](SKILLS.md).
