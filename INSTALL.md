# Claude CTO Sistemi — Yeni Makineye Kurulum (Claude için talimat)

Merhaba Claude. Bu repo, kullanıcının başka bilgisayardaki **CTO orkestratör + 21 uzman agent + 55 skill + 47 plugin + ayar** sistemini içeriyor. Görevin: bu sistemi bu yeni makineye **birebir aynı** kurmak.

Aşağıdaki adımları **sırayla** uygula. Her adımda komutları çalıştır, sonucu doğrula, sonra ilerle. Platform Windows ise PowerShell, macOS/Linux ise bash bloklarını kullan. Emin olmadığın yerde dur ve kullanıcıya sor.

> Hedef dizin (bundan sonra `CLAUDE_DIR`):
> - Windows: `%USERPROFILE%\.claude` (ör. `C:\Users\<kullanıcı>\.claude`)
> - macOS/Linux: `~/.claude`

---

## Ön koşullar (kontrol et)

1. **Claude Code kurulu ve giriş yapılmış** olmalı. Değilse kullanıcıdan kurup `claude` ile en az bir kez giriş yapmasını iste.
2. **git** kurulu olmalı (`git --version`).
3. Kullanıcı bu repoyu zaten clone etmiş olabilir; etmemişse aşağıdaki adım klonlar.

---

## Adım 1 — Repoyu al

Zaten bu repo içindeysen atla. Değilsen:

```bash
git clone https://github.com/denizbarish/claude-multi-agent-dev-team.git
cd claude-multi-agent-dev-team
```

Repo yapısı:
```
INSTALL.md                      <- bu dosya
payload/
  CLAUDE.md                     <- global CTO talimatları
  agents/                       <- 21 uzman agent (.md)
  skills/                       <- 55 aktif skill (gerçek klasör, her birinde SKILL.md + references/)
  memory/                       <- kişisel hafıza (MEMORY.md + 5 not)
  active-skills.txt             <- aktif skill isim listesi (doğrulama için)
  settings.snippet.json         <- settings.json'a merge edilecek anahtarlar
```

---

## Adım 2 — Bespoke dosyaları yerleştir (CLAUDE.md, agents, skills)

Bunlar internette yok, sadece bu repoda. `CLAUDE_DIR` altına kopyala. **skills gerçek klasör olarak kopyalanır, symlink kurma** (taşınabilirlik için).

**Windows (PowerShell):**
```powershell
$C = "$env:USERPROFILE\.claude"
New-Item -ItemType Directory -Force "$C\agents","$C\skills" | Out-Null
Copy-Item ".\payload\CLAUDE.md" "$C\CLAUDE.md" -Force
Copy-Item ".\payload\agents\*"  "$C\agents\"  -Recurse -Force
Copy-Item ".\payload\skills\*"  "$C\skills\"  -Recurse -Force
```

**macOS/Linux (bash):**
```bash
C=~/.claude
mkdir -p "$C/agents" "$C/skills"
cp    payload/CLAUDE.md "$C/CLAUDE.md"
cp -r payload/agents/.  "$C/agents/"
cp -r payload/skills/.  "$C/skills/"
```

Doğrula: `agents` 21 dosya, `skills` 55 klasör içermeli (`active-skills.txt` ile karşılaştır).

---

## Adım 3 — Hafızayı (memory) yerleştir

Memory, kullanıcının **ana çalışma dizinine** bağlı bir proje klasörüne yüklenir. Örnek: dizin `C:\Users\<kullanıcı>` ise slug `C--Users-<kullanıcı>` olur.

**Slug kuralı:** çalışma dizini yolundaki `:` ve `\` / `/` karakterleri `-` ile değiştirilir. Örnek: `C:\Users\ahmet` → `C--Users-ahmet`.

1. Kullanıcının Claude'u en çok açtığı ana dizini öğren (genelde home: Windows `C:\Users\<kullanıcı>`).
2. Slug'ı üret, hedef: `CLAUDE_DIR/projects/<slug>/memory/`.

**Windows (PowerShell):**
```powershell
# <kullanıcı> kısmını gerçek kullanıcı adıyla değiştir; ana dizin home ise:
$slug = "C--Users-$env:USERNAME"
$dest = "$env:USERPROFILE\.claude\projects\$slug\memory"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item ".\payload\memory\*" $dest -Recurse -Force
```

**macOS/Linux (bash):**
```bash
# Home dizininin slug'ı (ör. /Users/ahmet -> -Users-ahmet). Kullanıcının ana dizinine göre ayarla:
slug=$(echo "$HOME" | sed 's|[:/\\]|-|g')
dest=~/.claude/projects/$slug/memory
mkdir -p "$dest"
cp payload/memory/* "$dest/"
```

> Not: Slug'dan emin değilsen, kullanıcıya "Claude'u en çok hangi klasörde açıyorsun?" diye sor. Yanlış slug = memory yüklenmez ama sistem yine çalışır (CLAUDE.md + agents + skills home-bağımsızdır).

---

## Adım 4 — settings.json'ı merge et

`payload/settings.snippet.json` şu anahtarları taşır: `model`, `effortLevel`, `theme`, `autoUpdatesChannel`, `enabledPlugins` (47 plugin), `extraKnownMarketplaces` (6 marketplace). Mevcut `settings.json`'a **bu anahtarları ekle/üzerine yaz**, `permissions` ve diğer mevcut anahtarlara **dokunma**.

Şu node script'i çalıştır (Claude Code kapalıyken):

```bash
node -e '
const fs=require("fs"),os=require("os"),p=require("path");
const dir=p.join(os.homedir(),".claude");
const sf=p.join(dir,"settings.json");
const snip=JSON.parse(fs.readFileSync("payload/settings.snippet.json","utf8"));
let cur={};
try{ cur=JSON.parse(fs.readFileSync(sf,"utf8")); }catch(e){}
const merged=Object.assign({}, cur, snip);
// enabledPlugins ve extraKnownMarketplaces: mevcutla birleştir (kaybetme)
merged.enabledPlugins=Object.assign({}, cur.enabledPlugins, snip.enabledPlugins);
merged.extraKnownMarketplaces=Object.assign({}, cur.extraKnownMarketplaces, snip.extraKnownMarketplaces);
fs.mkdirSync(dir,{recursive:true});
fs.writeFileSync(sf, JSON.stringify(merged,null,2));
console.log("settings.json merge edildi. Plugin:",Object.keys(merged.enabledPlugins).length,"Marketplace:",Object.keys(merged.extraKnownMarketplaces).length);
'
```

Windows'ta node yoksa: aynı işi PowerShell ile yap ya da kullanıcının elle birleştirmesini iste. (node genelde vardır.)

---

## Adım 5 — Marketplaces + pluginleri kur

Adım 4'ten sonra **Claude Code'u yeniden başlat**. `enabledPlugins` + `extraKnownMarketplaces` okunur, marketplace'ler klonlanır ve 47 plugin otomatik kurulur (git + internet gerekli). Bu, mutlak yol içeren `installed_plugins.json`'ı yeni makineye göre **yeniden üretir** (eski makineden kopyalanMAmalıydı, kopyalamadık).

Otomatik kurulum olmazsa, marketplace'leri elle ekle (resmi olan `claude-plugins-official` yerleşiktir):

```
claude plugin marketplace add obra/superpowers
claude plugin marketplace add freshtechbro/claudedesignskills
claude plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
claude plugin marketplace add claudekit/frontend-design-pro-demo
claude plugin marketplace add juliusbrussee/cavekit
claude plugin marketplace add JuliusBrussee/caveman
```

Ardından Claude Code içinde `/plugin` menüsünden enabled pluginlerin kurulduğunu doğrula. Kurulan 47 plugin (referans):

- **Resmi (claude-plugins-official):** playwright, context7, semgrep, laravel-boost, figma, vercel, frontend-design, feature-dev, code-review, commit-commands, security-guidance, typescript-lsp, php-lsp, chrome-devtools-mcp, github
- **superpowers-dev:** superpowers
- **ui-ux-pro-max-skill:** ui-ux-pro-max
- **frontend-design-pro:** frontend-design-pro
- **cavekit-marketplace:** ck
- **caveman:** caveman
- **claude-design-skillstack (28 plugin):** aframe-webxr, animated-component-libraries, animejs, babylonjs-engine, barba-js, blender-web-pipeline, gsap-scrolltrigger, lightweight-3d-effects, locomotive-scroll, lottie-animations, modern-web-design, motion-framer, pixijs-2d, playcanvas-engine, react-spring-physics, react-three-fiber, rive-interactive, scroll-reveal-libraries, spline-interactive, substance-3d-texturing, threejs-webgl, web3d-integration-patterns, animation-components, authoring-motion, core-3d-animation, extended-3d-scroll, meta-skills

---

## Adım 6 — MCP sunucularını yeniden yetkilendir (auth)

Pluginlerle gelen bazı MCP sunucuları yeni makinede yeniden giriş ister. İlk kullanımda auth akışını tetikle:

- **github** — GitHub MCP (repo/PR işlemleri)
- **figma** — Figma MCP
- **vercel** — Vercel MCP
- **Google** — Gmail / Calendar / Drive (kullanılıyorsa)

Giriş gerektirmeyen (otomatik çalışır): context7, playwright, chrome-devtools, semgrep.

> İnteraktif giriş gerekirse kullanıcıya prompt'a `! <komut>` yazmasını öner (oturum içinde çalışır).

---

## Adım 7 — Caveman statusline (opsiyonel)

Eski makinede aktifti. İstersen `settings.json`'a ekle. Yol, yeni makinedeki caveman plugin cache hash'ine göre **farklı** olacak; önce gerçek yolu bul:

```
CLAUDE_DIR/plugins/cache/caveman/caveman/<hash>/src/hooks/caveman-statusline.ps1   (Windows)
```

Bulduğun yolu `settings.json` içine ekle:
```json
"statusLine": {
  "type": "command",
  "command": "powershell -ExecutionPolicy Bypass -File \"<yukarıdaki gerçek yol>\""
}
```
macOS/Linux ise plugin'in `.sh` varyantı varsa onu kullan; yoksa bu adımı atla.

---

## Adım 8 — Doğrula (tamamlandı kanıtı)

1. `CLAUDE_DIR/agents` → **21** dosya.
2. `CLAUDE_DIR/skills` → **55** klasör (`active-skills.txt` ile birebir).
3. `CLAUDE_DIR/CLAUDE.md` mevcut.
4. Claude Code yeniden başlat → `/plugin` ile **47 plugin enabled**.
5. Memory yüklendi mi: yeni oturumda MEMORY.md index'i görünmeli (doğru slug'a konduysa).
6. Hızlı test: kullanıcıdan bir geliştirme işi iste; CTO orkestratörün uygun agent'a (`backend`/`frontend`/vb.) yönlendirdiğini gözlemle.

Hepsi geçtiyse sistem birebir kuruldu. Kullanıcıya Türkçe, kısa, kanıtlı bir özet ver (kaç agent, kaç skill, kaç plugin kuruldu).

---

## Notlar / sorun giderme

- **KopyalanMAMASI gerekenler** (mutlak yol içerir, yeni makinede kırılır, otomatik üretilir): `plugins/cache`, `plugins/marketplaces`, `plugins/installed_plugins.json`, `sessions`, `history.jsonl`, `shell-snapshots`, `cache`. Bu repo zaten bunları içermiyor.
- **Kullanıcı adı farklıysa:** CLAUDE.md + agents + skills home-bağımsız çalışır. Sadece **memory** slug'a bağlı (Adım 3).
- **settings.local.json:** sadece makineye özel izinler içerir, taşınmadı; gerekmez.
