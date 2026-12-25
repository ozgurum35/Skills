# Proje Notları

## Güncel durum

- Kişisel Claude Code skill koleksiyonu; skill'ler `.claude/skills/`, alt ajanlar `.claude/agents/` altında.
- Kurulu: ui-ux-pro-max 2.15.0 (+ design, design-system, brand, slides, banner-design, ui-styling), karpathy-guidelines, superpowers'tan 4 skill (v7.0.2). Kaynak sürümleri `UPSTREAM.json`'da.
- find-skills (vercel-labs/skills) eklendi; `npx skills` kullanım verisi `DISABLE_TELEMETRY=1` ile kapatılır.
- frontend-design (anthropics/skills) ve web-design-guidelines (vercel-labs/agent-skills) eklendi (22.12.2026): görsel tasarım yönü + arayüz kural denetimi; ui-ux-pro-max'ı tamamlar.
- oturum-devri skill'i Windows'taki kopyadan repoya taşındı (önceden yedeği yoktu).
- markitdown skill'i eklendi (PDF/Office → Markdown, token tasarrufu).
- ui-ux-pro-max kaynakta da 2.15.0 (2026-11-07 kontrolü); `search.py` bu oturumda çalıştırılıp doğrulandı.
- Anayasa: `docs/anayasa.md` = sürüm 2.8 (7. bölüme çözüm sırası + `shortcut:` yorumu, 8. bölüme küçük test kuralı; ponytail'den alındı). claude.ai tercihlerine kullanıcı yapıştıracak; yapıştırılana kadar tercihler 2.7.
- Bulut ortamı kurulum betiği skill'leri her oturumda `~/.claude/` altına kopyalıyor.

## Kararlar

- Skill betik yolları `${CLAUDE_SKILL_DIR}` ile yazılır (plugin olmadan, her projede çalışsın).
- Kaynaklardaki `tests/` klasörleri alınmaz.
- superpowers'ın oturum başı hook'u ve `using-superpowers` alınmadı (her yanıtta skill çağırmayı zorunlu kılıyor, token maliyeti yüksek).
- Kaynak güncellemesi: haftalık workflow yalnızca issue açar; güncellemeyi "skill'leri güncelle" denince Claude Code yapar (inceleme + `CLAUDE_SKILL_DIR` düzeltmesi + test).
- Kendi yazdığımız skill'ler `UPSTREAM.json`'a girmez (izlenecek kaynak skill yok).
- `kod-tarayici` alt ajanı Haiku ile, salt okunur.
- ponytail (dietrichgebert/ponytail) kurulmadı: kuralları anayasa/karpathy ile örtüşüyor; hook'ları her oturum, alt ajan ve mesajda çalışıyor, varsayılan açık yerel kullanım kaydı tutuyor. Yalnızca 3 kural anayasaya alındı.
- token-optimizer (hamzafarooq/token-optimizer) kurulmadı: `.claudeignore` iddiası resmî belgede doğrulanamadı, skill sabit yol/conda varsayıyor, lisans dosyası yok.
- caveman kurulmadı (anayasa 9. bölümle örtüşüyor; tam paketi proxy + varsayılan açık telemetri). awesome-claude-skills toplu kurulmadı (Composio'ya bağımlı). rtk: yalnızca kullanıcının Windows bilgisayarında denenebilir, henüz kurulmadı.

## Başarısız / alınmayan yöntemler

- Birleşmiş dalı force push ile main'e sıfırlamak otomatik izin denetimince engellendi; bunun yerine main dala merge edildi.

## Açık işler

- Ertelendi: `/notlar`, `/incele`, `/devir` komutlarını `.claude/commands/` altına ekle.
