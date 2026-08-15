# Legal Kitty Desktop 🐾⚖️

**Yargıtay içtihat ve emsal karar araştırması için yapay zekâ destekli masaüstü uygulaması.**

Legal Kitty, Türk hukuk içtihatları (Yargıtay kararları) arasında semantik (anlamsal) ve anahtar kelime bazlı derinlemesine arama yapmanızı sağlayan hızlı ve modern bir masaüstü uygulamadır.

---

## İndirme ve Kurulum

En son sürümü [**Releases**](https://github.com/fisaogullari/legal-kitty-releases/releases) sayfasından indirebilirsiniz.

### macOS

1. [Releases](https://github.com/fisaogullari/legal-kitty-releases/releases) sayfasından `.dmg` dosyasını indirin.
2. `.dmg` dosyasını açıp **Legal Kitty** ikonunu `Applications` (Uygulamalar) klasörüne sürükleyin.

> [!TIP]
> **İlk Açılış Uyarısı ("Geliştirici doğrulanamadı" / "Uygulama açılamıyor")**:
> Uygulama bağımsız geliştirildiği için macOS Gatekeeper ilk açılışta güvenlik uyarısı verebilir.
> Uygulamayı ilk kez açmak için:
> - Ugulamayı normal bir şekilde açmayı deneyin. Muhtemelen şu tarzda bir uyarı verecek.
> Tamam diyip pencereyi kapatın. Sonra `Ayarlar`a girip `Gizlilik & Güvenlik` sekmesine tıklayın.
> Aşağıya doğru kaydırdığınızda `Güvenlik` başlığı altında `yine de aç` butonu olduğunu göreceksiniz.
> Bu butona tıklayıp açılan pencerede gerekli adımları onaylayın.
> - Ya da Terminal'de şu komutu bir kez çalıştırabilirsiniz:
>   ```bash
>   xattr -dr com.apple.quarantine /Applications/Legal\ Kitty.app
>   ```

### Windows

1. [Releases](https://github.com/fisaogullari/legal-kitty-releases/releases) sayfasından `.msi` veya `.exe` kurulum dosyasını indirin ve kurun.

---

## Kullanım

1. Uygulamayı açın.
2. Legal Kitty API oturum belirtecinizi (token) girerek giriş yapın.
3. Arama kutusuna araştırmak istediğiniz hukuki uyuşmazlığı veya kavramı yazıp aratın.

---

## Geri Bildirim ve İletişim

Hata bildirimleri ve özellik önerileriniz için [**Issues**](https://github.com/fisaogullari/legal-kitty-releases/issues) sekmesini kullanabilirsiniz.
