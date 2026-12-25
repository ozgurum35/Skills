---
name: oturum-devri
description: Uzun oturumu devretmek için kısa devir notu ve yeni oturumun ilk mesajını hazırlar. Kullanıcı "devret", "devir notu", "yeni oturuma geçelim" dediğinde ya da konu değiştiğinde / bağlam ~150 bin tokenı geçip iş durağa geldiğinde kullan.
---

# Oturum devri

1. Not dosyasını belirle: proje CLAUDE.md'si bir devir dosyası belirtiyorsa (ör. `docs/DEVAM_NOTU.md`) onu, yoksa `docs/NOTLAR.md`'yi kullan. Dosya yoksa proje yapısına uygun kısa bir tane oluştur; varsa oku.
2. Devir kaydını en çok 40 satırda yaz (kod, log, gizli bilgi, kişisel veri yok):
   - **Durum:** ne bitti, ne doğrulandı (Test edildi / Kısmen / Test edilmedi).
   - **Kararlar:** kullanıcının verdiği kararlar ve nedeni; kalıcı kurallar.
   - **Dosyalar:** kaynak, çıktı ve üretim komutu yolları.
   - **Başarısız yöntemler:** tekrar denenmeyecekler ve nedeni.
   - **Sıradaki adım:** tek, somut adım; bekleyen onaylar (push, yayın, silme).
3. Not dosyası 12 KB'ı aşarsa en eski kayıtları aynen `-arsiv` ekli eşine (ör. `docs/NOTLAR-arsiv.md`) taşı, yerine tek satırlık işaret bırak.
4. Git deposuysa yalnız not dosyalarını yerel commit et; push onaya tabidir.
5. Kullanıcıya yeni oturuma yapıştırılacak ilk mesajı ver: "<not dosyası>'nı oku. Sıradaki iş: …"
