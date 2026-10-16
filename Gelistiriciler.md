<!-- Generated from docs/wiki/tr/developers.md; edit the repository source. -->

**Türkçe** · [English](https://github.com/mustafamertakceylan/MorseCore/wiki/Developers)

# Geliştiriciler ve katkılar

MorseCore açık kaynaklıdır. Hata bildirimi, anlaşılır bir çeviri veya test sonucu da katkıdır; kod yazmak şart değildir.

## Nasıl katkıda bulunabilirsin?

1. [Issues](https://github.com/mustafamertakceylan/MorseCore/issues) içinde benzer bir kayıt var mı bak.
2. Hata bildirirken işletim sistemi, MorseCore sürümü, izlediğin adımlar ve beklediğin sonucu yaz.
3. Örnek metni veya sentetik bir görüşme kaydını paylaş. Kişisel günlüğünü, erişim anahtarlarını veya özel ses kayıtlarını ekleme.
4. Kod değiştireceksen küçük ve tek amaçlı bir değişiklik yap; ilgili testleri çalıştırıp bir pull request aç.

## Ortak altyapı

Windows ve Mac, **aynı C23 motorunu ve AppCore iş kurallarını** kullanır. Arayüzler WinUI ve SwiftUI'dır. Dönüşüm, QSO, ses paketleri ve güncelleme doğrulaması gibi ortak davranışlar platformlara ayrı ayrı yazılmaz.

- [Ortak mimari](https://github.com/mustafamertakceylan/MorseCore/blob/main/docs/architecture.md)
- [Windows kaynak koddan derleme](https://github.com/mustafamertakceylan/MorseCore/blob/main/docs/desktop.tr.md)
- [Mac kaynak koddan derleme](https://github.com/mustafamertakceylan/MorseCore/blob/main/apps/MorseCore.macOS/README.md)
- [Native API](https://github.com/mustafamertakceylan/MorseCore/blob/main/docs/native-api.tr.md)

Linux'taki otomatik kontroller ortak motoru sınar; yayımlanmış Linux arayüzü anlamına gelmez.

## Wiki'yi güncellemek

Wiki sayfalarının kaynağı depodaki `docs/wiki/` klasörüdür. Düzenlemeyi burada yap; aktarım betiği dil geçişlerini, menüyü ve bağlantıları oluşturur. [Wiki bakım yönergesi](https://github.com/mustafamertakceylan/MorseCore/blob/main/docs/wiki/README.md).

## Lisans ve teşekkür

MorseCore [Apache 2.0](https://github.com/mustafamertakceylan/MorseCore/blob/main/LICENSE) lisanslıdır. Ses motoru ve model lisansları ayrıdır: EMA Lightning, Antalia-2 Mini, Piper ve diğer katkılar için [NOTICE](https://github.com/mustafamertakceylan/MorseCore/blob/main/NOTICE) dosyasına bak. Dağıtımda ilgili lisansları ve bildirimleri koru.
