# Skills

Kişisel Claude Code skill koleksiyonu. Skill'ler `.claude/skills/` altında durur; bu repo bir oturuma eklendiğinde otomatik yüklenir.

## İçerik

| Skill | Kaynak | Lisans |
|---|---|---|
| ui-ux-pro-max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) @ `b7d5353` | MIT (`LICENSE-ui-ux-pro-max`) |
| design | aynı repo | MIT |
| design-system | aynı repo | MIT |
| brand | aynı repo | MIT |
| slides | aynı repo | MIT |
| banner-design | aynı repo | MIT |
| ui-styling | aynı repo | Apache 2.0 (`.claude/skills/ui-styling/LICENSE.txt`) |
| karpathy-guidelines | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) @ `64723a4` | MIT (SKILL.md ve kaynak README'de belirtilmiş; kaynakta ayrı lisans dosyası yok) |
| systematic-debugging, verification-before-completion, test-driven-development, receiving-code-review | [obra/superpowers](https://github.com/obra/superpowers) @ `22f0b46` (v7.0.2) — 15 skill'den seçilen 4'ü | MIT (`LICENSE-superpowers`) |
| find-skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) @ `d466dd7` | MIT (`LICENSE-vercel-skills`) |
| frontend-design | [anthropics/skills](https://github.com/anthropics/skills) @ `41bbe19` | Apache 2.0 (`.claude/skills/frontend-design/LICENSE.txt`) |
| web-design-guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) @ `53b6e3d` | MIT (kaynak README'de belirtilmiş; kaynakta ayrı lisans dosyası yok) |
| oturum-devri | Kendi yazdığımız skill (kullanıcının bilgisayarından taşındı) | bu repo |
| markitdown | Kendi yazdığımız skill (claude.ai hesabındaki kopyadan taşındı); [microsoft/markitdown](https://github.com/microsoft/markitdown) aracını kullanır | Skill: bu repo. Araç: MIT, repoya kopyalanmadı, kullanımda `pip` ile kurulur |
| safari-webkit-compatibility | [fstarlike/safari-webkit-compatibility](https://github.com/fstarlike/safari-webkit-compatibility) @ `6398fc4` (v2.0.0) | MIT (`LICENSE-safari-webkit`) |
| web-quality-audit, accessibility, performance, core-web-vitals, best-practices, seo | [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) @ `afa8da9` (v2.0) | MIT (`LICENSE-web-quality-skills`) |
| unslop-anything | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) @ `c4e489b` (v4.0.0) — yalnız skill klasörü | MIT (`LICENSE-unslop-anything`) |

## Kaynaktan yapılan değişiklikler

- `ui-ux-pro-max/SKILL.md`: `${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max` yolları `${CLAUDE_SKILL_DIR}` ile değiştirildi (plugin olmadan da çalışsın diye).
- `tests/` klasörleri çıkarıldı.
- `find-skills/SKILL.md`: kullanım verisi gönderimini kapatma notu (`DISABLE_TELEMETRY=1`) eklendi.
- superpowers: yalnızca 4 skill alındı; oturum başı hook'u ve `using-superpowers` alınmadı (her yanıttan önce skill çağırmayı zorunlu kılıyor, token maliyeti yüksek). `systematic-debugging/SKILL.md` içindeki `superpowers:` önekleri kaldırıldı.
- `design`, `design-system`, `brand`, `ui-styling` SKILL.md: göreli `scripts/...` komut yolları `"${CLAUDE_SKILL_DIR}/scripts/..."` yapıldı (skill başka projede kullanılırken de çalışsın diye).

- `frontend-design`, `web-design-guidelines`: kaynaktan değiştirilmeden alındı (betik yok, yalnız metin). `web-design-guidelines/references/command.md` SHA-256'sı SKILL.md'deki sabit değerle aynı (`d246b026…`).

- `safari-webkit-compatibility`, `web-quality-*`, `unslop-anything` (25.12.2026): kaynaktan değiştirilmeden alındı. Eklenmeden önce betikleri ve talimatları okundu: ağ çağrısı, gizli bilgi okuma veya dışarı veri gönderme yok. Safari skill'inin `agents/safari-auditor.md` ajanı ile unslop'un CLI'si, Rust detektörü, araştırma betikleri ve hook kurucusu alınmadı.

## Dış bağlantı kuran betikler (bilgi)

- `design/scripts/logo/generate.py`, `design/scripts/icon/generate.py`: Görsel üretimi için Gemini / AtlasCloud / MuAPI'ye istek atar. API anahtarını ortam değişkeninden veya `.env` dosyasından okur. Anahtar yoksa çalışmaz. **`.env` dosyasını asla commit etme.**
- `find-skills/SKILL.md`: `npx skills` ile npm'den paket indirip çalıştırır (sürüm sabitlenmemiş); arama ve kurulum dış servise istek atar, kullanım verisi varsayılan olarak açıktır.
- `design-system/scripts/fetch-background.py`: Pexels görsel bağlantıları üretir.
- `markitdown/SKILL.md`: Araç yüklü değilse `pip install markitdown[...]` ile PyPI'den kurar (sürüm sabitlenmemiş).
- `ui-styling/scripts/shadcn_add.py`: Projede `npx shadcn` komutunu çalıştırır.
- `brand/scripts/sync-brand-to-tokens.cjs`: Yerel token üretim betiğini `node` ile çalıştırır.

## Güncellemeler

- Kurulu kaynak sürümleri `UPSTREAM.json` dosyasında tutulur.
- `.github/workflows/upstream-check.yml` her pazartesi `UPSTREAM.json` içindeki tüm kaynakları kontrol eder; değişiklik varsa **issue açar**. Kod kopyalamaz, dosya değiştirmez.
  - `track: version`: kaynaktaki sürüm numarası karşılaştırılır (ui-ux-pro-max).
  - `track: commit`: skill klasörüne gelen son commit karşılaştırılır (karpathy-guidelines, find-skills).
- Yeni kaynak eklerken `UPSTREAM.json` içindeki `sources` listesine bir kayıt eklenir.
- Issue gelince Claude Code'a "skill'leri güncelle" denir: yeni sürüm indirilir, değişen betikler incelenir, `CLAUDE_SKILL_DIR` düzeltmesi yeniden uygulanır, test edilir, `UPSTREAM.json` güncellenir ve gönderilir.
- Elle tetikleme: Actions → "Kaynak sürüm kontrolü" → Run workflow.

## Diğer

- `.claude/agents/kod-tarayici.md`: Haiku ile çalışan salt okunur kod tarama alt ajanı.
- `docs/anayasa.md`: Kişisel çalışma anayasasının güncel sürümü (claude.ai tercihlerine yapıştırılan metnin kopyası).

## Bulut oturumlarında otomatik kurulum

Repo herkese açık. Claude Code bulut ortamı (Default) kurulum betiği, her yeni oturumda bu repoyu indirip `.claude/skills/` ve `.claude/agents/` içeriğini `~/.claude/` altına kopyalar. Böylece Skills reposu oturuma eklenmese de skill'ler her projede yüklenir. İndirme başarısız olursa oturum yine açılır (skill'ler olmadan).

## Kişisel bilgisayara kurulum

```bash
git clone https://github.com/ozgurum35/Skills.git
cp -r Skills/.claude/skills/* ~/.claude/skills/
```
- `safari-webkit-compatibility/scripts/check_mdn_bcd.mjs`: Yerel `@mdn/browser-compat-data` paketi kuruluysa onu kullanır, yoksa içindeki listeyle çevrimdışı çalışır; ağa kendisi çıkmaz. SKILL.md isterse `npm install --no-save @mdn/browser-compat-data` önerir.
- `web-quality-*`: Lighthouse / Chrome DevTools MCP ile ölçüm önerir (`npx lighthouse`, `npm install -g @axe-core/cli`); `web-quality-audit/scripts/analyze.sh` salt okunur, `jq` gerektirir.
- `unslop-anything/scripts/record.js` ve rapor adımı, incelenen projede `.unslop-anything/` klasörü (ziyaret raporları, `wiring.json`) oluşturur; o projede commit'lenip commit'lenmeyeceğine karar verilmeli. SKILL.md, `npx unslop-anything hook` ile her düzenlemede çalışan bir hook kurulmasını önerebilir; kurulmadı, önerilirse kullanıcıya sorulmalı.
