# Legal Kitty Desktop 🐾⚖️

**Yargıtay içtihat ve emsal karar araştırması için yapay zekâ destekli masaüstü uygulaması.**

Legal Kitty, Türk hukuk içtihatları (Yargıtay kararları) arasında semantik (anlamsal) ve anahtar kelime bazlı derinlemesine arama yapmanızı sağlayan hızlı ve modern bir masaüstü istemcisidir.

---

## Öne Çıkan Özellikler

- 🔍 **4 Farklı Arama Derinliği**:
  - **Hızlı**: Sorgunuzu doğrudan hibrit aramayla tarar (~5–15 sn).
  - **İsabetli**: Bulunan kararları ikinci bir yeniden sıralama (reranking) filtresinden geçirir (~15–40 sn).
  - **Kapsamlı**: Sorgunuzu yapay zekâ ile farklı hukuki açılardan genişleterek arar (~15–40 sn).
  - **Derin (Önerilen)**: Genişletme ve yeniden sıralamayı birleştirerek en yüksek kaliteli sonuçları listeler (~30–90 sn).
- 📑 **Hızlı Karar Okuyucu**: Arama sayfasından ayrılmadan kararları açıp okuyabilir, `J` / `K` kısayollarıyla kararlar arasında hızla gezinebilirsiniz.
- 🎯 **Akıllı Terim Vurgulama**: Arama yapılan kavram ve anahtar kelimeleri karar metni içinde otomatik olarak vurgular.
- 📋 **Atıf ve Alıntı Kopyalama**:
  - Karar başlığından tek tıkla standart Yargıtay atıf formatını (`Yargıtay X. HD, E. ..., K. ...`) kopyalama.
  - Karar metninden bir bölüm seçildiğinde metinle birlikte atfı otomatik birleştiren alıntı menüsü.
- 🤖 **AI Ajan (MCP) Entegrasyonu**:
  - **Claude Desktop** ve **Google Antigravity** ile tek tıkla yerel köprü (bridge) bağlantısı.
  - Yapay zekâ asistanlarınızın Legal Kitty oturumunuzu kullanarak doğrudan karar araması yapabilmesini sağlar.
- 🎨 **Kişiselleştirilebilir Arayüz**: Koyu / Açık tema desteği ve ayarlanabilir yazı boyutu.
- 🔔 **Güncelleme Bildirimi**: Yeni bir sürüm yayınlandığında uygulama içinden haber verir ve indirme sayfasına yönlendirir.

---

## İndirme ve Kurulum

En son sürümü [**Releases**](https://github.com/fisaogullari/legal-kitty-releases/releases) sayfasından indirebilirsiniz.

### macOS

1. [Releases](https://github.com/fisaogullari/legal-kitty-releases/releases) sayfasından `.dmg` dosyasını indirin.
2. `.dmg` dosyasını açıp **Legal Kitty** ikonunu `Applications` (Uygulamalar) klasörüne sürükleyin.

> [!TIP]
> **İlk Açılış Uyarısı ("Geliştirici doğrulanamadı" / "Uygulama açılamıyor")**:
> Uygulama bağımsız geliştirildiği için macOS Gatekeeper ilk açılışta güvenlik uyarısı verebilir. Uygulamayı ilk kez açmak için:
> - `Applications` klasöründeki **Legal Kitty** ikonuna **Sağ Tıklayın (veya Control tuşuyla tıklayın)** → **Aç**'ı seçin ve gelen uyarıda **Aç** butonuna basın.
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
