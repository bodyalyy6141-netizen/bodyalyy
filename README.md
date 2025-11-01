# BODY ALYY - Static Website (Siyah & Sarı Tema)

Bu paket GitHub Pages ile doğrudan çalışacak **statik** bir web sitesidir.
Ana özellikler:
- Siyah arka plan, sarı vurgular (Strong Mind, Strong Body başlığı).
- Ana sayfa, Videolar, Hakkında, İletişim sayfaları.
- Videolar **doğrudan mp4** olarak sunulur. Yalnızca site sahibi (sen) repo'ya mp4 ekleyerek yeni video yayımlayabilir.

## Nasıl kullanılır (GitHub'a yükleme)
1. Yeni bir GitHub repository oluştur: `bodyalyy-site` gibi.
2. Bu ZIP içindeki tüm dosyaları repository'nin köküne yükle.
3. Repository ayarlarından "Pages" (GitHub Pages) etkinleştir:
   - Branch: `main` (veya `master`) seçin, `/ (root)` dizini seçin.
   - Kaydedin. Birkaç dakika sonra site `https://bodyalyy_site.github.io/` yerine kendi kullanıcı repo formatınızda aktif hale gelecektir.
   - Senin GitHub kullanıcı adın: `bodyalyy6141-netizen`
   - Yayın URL'si tipik olarak: `https://bodyalyy6141-netizen.github.io/<repo-name>/` olacaktır.

## Videolar nasıl eklenir
1. `videos/` klasörüne `myvideo.mp4` gibi bir dosya yükleyin.
2. `videos.json` içine yeni bir obje ekleyin:
```json
{
  "title": "Video Başlığı",
  "file": "videos/myvideo.mp4",
  "description": "Kısa açıklama"
}
```
3. Değişiklikleri commit/push yapın — GitHub Pages birkaç dakika içinde yeni videoyu sunacaktır.

## Notlar ve öneriler
- GitHub dosya boyutu sınırları vardır. Bireysel dosyalar için 100 MB'ı aşmamaya çalışın. Büyük videolar için CDN veya bulut depolama (S3/Cloudflare R2/Google Cloud) önerilir.
- Alternatif olarak videoları YouTube/Kick üzerinde saklayıp embed kullanmak da bant genişliği sorunlarını azaltır.

## İletişim
Herhangi bir sorunda bana yaz — talimatları takip ederek siteyi canlı hale getirebilirsin.