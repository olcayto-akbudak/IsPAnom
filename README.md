# IsPAnom

Görevleri durum, öncelik ve tarihe göre düzenlemek için tarayıcıda çalışan tek dosyalık iş panosu. Sunucu, hesap veya kurulum gerektirmez.

## Özellikler

- **Ana sayfa:** yapılacak, yapılıyor, tamamlandı ve gecikmiş görev sayıları; bugünün, önümüzdeki 7 günün ve üzerinde çalışılan görevlerin listeleri
- **Kartlar:** üç sütunlu pano; görev ekleme, düzenleme, silme ve sütunlar arasında taşıma
- **Gantt:** tarihli görevler için zaman çizelgesi, tarih atanmamış görevler için ayrı liste
- **Görev bilgileri:** başlık, isteğe bağlı açıklama, durum, öncelik (düşük, orta, yüksek), başlangıç ve bitiş tarihi
- **Yedekleme:** görevleri JSON dosyası olarak indirme ve yedekten yükleme

## Çalıştırma

1. Depoyu indirin veya klonlayın.
2. `index.html` dosyasını güncel bir tarayıcıda açın.

## Veriler nerede saklanır?

Görevler tarayıcının `localStorage` alanında tutulur. `index.html` içinde görevleri bir sunucuya gönderen kod yoktur.

## Sınırlar

- Görevler cihazlar veya tarayıcılar arasında eşitlenmez.
- Tarayıcı verilerini temizlemek görevleri silebilir. Düzenli olarak JSON yedeği alın.
- Veriler şifrelenmez. Parola, müşteri verisi veya başka gizli bilgiler kaydetmeyin.
- Çok kullanıcılı çalışma, kullanıcı hesabı ve bildirim özelliği yoktur.
