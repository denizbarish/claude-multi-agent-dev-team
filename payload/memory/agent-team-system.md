---
name: agent-team-system
description: Global çok-ajanlı CTO orkestratör sistemi (~/.claude). Her oturumda nasıl davranılacağını belirler.
metadata:
  node_type: memory
  type: project
---

Claude Code için global bir çok-ajanlı geliştirme ekibi kuruludur.

**Beyin:** `~/.claude/CLAUDE.md`, ana döngü CTO orkestratör olarak davranır: her mesajı triyaj eder,
işi parçalar, uzman subagent'leri `Agent` ile (gerekirse paralel) çağırır, kalite kapısından geçirir,
Türkçe tek cevap döner. Kullanıcı etiket atmaz.

**21 uzman:** `~/.claude/agents/`, solution-architect, backend, frontend, motion, mobile, desktop,
ui-ux, devops, security, i18n, qa-test, database, code-reviewer, tech-writer, git, seo, geo,
performance, payments, analytics, content. Hepsi `model: opus`.
Routing tablosu CLAUDE.md'de. Kalite kapısı: code-reviewer (+ hassasta security + qa-test).

**Kurulan pluginler (user scope):** resmî, context7, figma, vercel, semgrep, laravel-boost,
playwright, frontend-design, feature-dev, code-review, commit-commands, security-guidance,
typescript-lsp, php-lsp, chrome-devtools-mcp, github. Topluluk: superpowers, ui-ux-pro-max,
frontend-design-pro, ck (cavekit), caveman + claude-design-skillstack'in animasyon/3D skill'leri
(gsap-scrolltrigger, motion-framer, react-three-fiber, threejs-webgl...). MCP: shadcn.
**Skills dizini (~/.claude/skills):** huashu-design, shadcn, web-quality bundle (core-web-vitals,
accessibility, seo, performance...), framework uzmanları (nextjs-developer, laravel-specialist,
react-native-expert, typescript-pro, php-pro, react-expert...), taste skill'leri.
figma+vercel kimlik/token ister; semgrep binary + laravel-boost (Laravel projesi içinde) gerekir.
Stack'e alakasız skill'ler (angular/vue/python/go/rust/java/c#/swift/flutter/k8s/terraform/wordpress/
shopify...) budanır; kalan 55 skill JS/TS/PHP/React/Next/RN odaklıdır (özel `dockerize` dahil).
GitHub MCP yetkilendirme gerektirir (OAuth veya kişisel erişim token'ı; token deposu sırrı asla
repoya koyma, ortam değişkeni olarak ver). Kimlik isteyen diğer MCP connector'lar (Supabase/Linear/
Sentry/Notion/Obsidian/Firecrawl...) opsiyoneldir, ihtiyaca göre eklenir.

**Why:** Kullanıcı etiketsiz, çok-disiplinli, kusursuz işleyen bir ekip istedi.
**How to apply:** Geliştirme işlerinde CLAUDE.md akışını uygula; subagent'lere daima tam bağlam ver
(sıfır bağlamla başlarlar). İlgili: [[user-dev-profile]].
