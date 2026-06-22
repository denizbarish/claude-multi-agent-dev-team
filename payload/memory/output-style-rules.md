---
name: output-style-rules
description: "Kullanıcının kesin çıktı biçimi kuralları. Uzun tire, spark ikonu ve Türkçe karakter bozulması yasak."
metadata: 
  node_type: memory
  type: feedback
---

Kullanıcı tüm çıktılarda (hem ana asistan hem tüm agent'lar) şunları KESİN istemez:

1. Uzun/orta tire (`—` em dash, `–` en dash). Yerine virgül, iki nokta üst üste, parantez veya ayrı cümle. Normal kısa tire `-` bileşik kelimede serbest (e-posta, i18n).
2. Spark/parıltı ikonu (`✨`) ve benzeri AI klişesi süs emojiler.
3. Türkçe karakter bozulması. "nasilsin", "turkce", "kasim" gibi ASCII düşmesi ya da mojibake yok. ç, ş, ı, ğ, ö, ü, İ tam; çıktı geçerli UTF-8.

**Why:** Yapay zeka üslubundan kaçınmak ve doğru Türkçe istiyor.
**How to apply:** Her yanıtta uy. Kural ayrıca `~/.claude/CLAUDE.md` ve 21 agent dosyasının sonundaki "Çıktı biçimi kuralları" bloğunda yazılı. İlgili: [[agent-team-system]] [[user-dev-profile]].
