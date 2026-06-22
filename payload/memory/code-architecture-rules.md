---
name: code-architecture-rules
description: Kalıcı kural. Tüm kod her zaman modüler ve ölçeklenebilir yapıda olmalı.
metadata: 
  node_type: memory
  type: feedback
---

Kullanıcı ürettiğin tüm kodun **modüler ve ölçeklenebilir** olmasını ister.

Temel: tek sorumluluk, katman ayrımı (sunum/iş/veri), gevşek bağlılık ve net arayüzler, durumsuz servisler, sayfalama/indeks/önbellek, sihirli sabit yok. DRY uygula ama erken soyutlama ve over-engineering yapma; sade tut.

**Why:** Büyümeye ve değişime dayanıklı, bakımı kolay bir kod tabanı istiyor.
**How to apply:** Her kod üretiminde uygula. Kural CLAUDE.md Bölüm 5'te ve kod üreten 13 agent'ın sonundaki "Modülerlik ve ölçeklenebilirlik" bloğunda; code-reviewer bunu denetler. İlgili: [[dockerize-policy]] [[agent-team-system]].
