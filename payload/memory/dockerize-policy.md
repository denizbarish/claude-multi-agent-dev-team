---
name: dockerize-policy
description: Kalıcı kural. Her yeni proje varsayılan olarak dockerize edilir.
metadata: 
  node_type: memory
  type: feedback
---

Kullanıcı her yeni projenin **varsayılan olarak dockerize edilmesini** ister.

Yeni proje kurarken/scaffold ederken Docker varlıkları otomatik oluşturulur: multi-stage Dockerfile, `.dockerignore`, yerel geliştirme için `docker-compose.yml` (app + gerekli db/redis). Standart `~/.claude/skills/dockerize/SKILL.md` içinde (Next.js, Node, Laravel/PHP, monorepo reçeteleri). `devops` agent'ı bunu üstlenir; kural CLAUDE.md Bölüm 5'te de yazılı.

**Why:** Tutarlı, taşınabilir, tek komutla ayağa kalkan ortam istiyor.
**How to apply:** Yeni projede sorma, dockerize et (varsayılan). Mevcut projeleri kendiliğinden toplu dockerize etme; üzerinde çalışırken eksikse öner ve teyitle uygula. İlgili: [[agent-team-system]].
