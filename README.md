# CodePartner

**Windows için Türkçe yapay zekâ kodlama asistanı. Ne istediğinizi yazın; kodu sizin yerinize yazsın, çalıştırsın ve hataları düzeltsin.**

CodePartner, yazılım projelerinizde sizinle birlikte çalışan bir yapay zekâ ajanıdır. Proje klasörünüzü açar, isteğinizi sohbete Türkçe yazarsınız: "giriş sayfasına şifremi unuttum ekle", "bu hatayı düzelt", "bu fonksiyonun testlerini yaz" gibi. Ajan projenizi inceler, gereken dosyaları yazar ve düzenler, komutları çalıştırıp sonucu kontrol eder; hata çıkarsa kendisi düzeltir. Yaptığı her değişikliği size gösterir, istemediğinizi tek tıkla geri alabilirsiniz.

Kod bilmeden bir web sitesi ya da küçük bir uygulama yaptırmak için de, geliştirici olarak tekrar eden işleri devretmek için de kullanılabilir. Bilgisayarınızda çalışan ücretsiz yerel modellerle (internetsiz), Claude aboneliğinizle ya da bulut modelleriyle çalışır.

**[⬇ Son sürümü indir](../../releases/latest)**

---

## Neler yapabilir?

### Kodlama ajanı
- Projenizdeki dosyaları okur, yeni dosya oluşturur ve düzenler.
- Terminalde komut çalıştırır (derleme, test, paket kurulumu), çıktıyı okuyup hatayı düzeltir.
- Git kullanır; her görevden önce otomatik kayıt noktası (checkpoint) alır.
- Büyük işleri plana böler ve alt ajanlara dağıtır; planı onaylamanız için sohbette gösterir.
- Yapılan değişiklikleri yan yana fark (diff) görünümüyle gösterir; tek tıkla geri alınabilir.

### Model seçimi
- **Yerel modeller:** Ollama ve LM Studio. Veri bilgisayarınızdan çıkmaz, ücret yoktur.
- **Claude:** Claude aboneliğinizle ya da Anthropic API anahtarıyla (Fable, Opus, Sonnet, Haiku).
- **Bulut modelleri:** OpenRouter ve OpenAI uyumlu sağlayıcılar (GPT, Gemini, DeepSeek, Llama vb.).
- **Çalışma modları:**
  - **Manual:** seçtiğiniz model çalışır.
  - **Intelligent:** her görev için uygun modeli kendisi seçer.
  - **Free:** yalnızca ücretsiz modelleri kullanır; ücretli çağrılar engellenir.

### Güvenli çalışma
- Her işlem izin denetiminden geçer: **Onay iste**, **Otomatik** veya **İzinleri atla**. Tehlikeli işlemler her modda engellidir.
- API anahtarları Windows'un şifreleme altyapısıyla saklanır; modele gönderilmez, kayıtlarda gizlenir.
- Bütçe sınırı koyabilir, Claude kotanızı ve bulut harcamanızı Kullanım panelinden izleyebilirsiniz.

### Tarayıcı ve bilgisayar kontrolü (isteğe bağlı)
- Ajan tarayıcıyı kendisi kullanabilir: sayfa açar, okur, tıklar, form doldurur, sekmeler arasında geçer.
- Girişleriniz kalıcıdır; bir siteye bir kez giriş yapmanız yeterli.
- Windows uygulamalarını da kontrol edebilir. Varsayılan olarak kapalıdır: **Ayarlar → Bilgisayar kontrolü**.

### MCP, Skills ve komutlar
- MCP sunucularını bağlayarak ajana yeni araçlar ekleyebilirsiniz. Giriş isteyen sunucularda tarayıcıdan giriş yapılır.
- Projeye özel MCP sunucuları (`.mcp.json`) yalnızca onayınızla çalışır.
- Claude Code uyumlu Skills ve özel `/` komutları desteklenir.

### Ekler, ses ve medya
- Sohbete resim, PDF, Word ve metin dosyası ekleyebilirsiniz (sürükle-bırak, Ctrl+V).
- Sesli mesaj bırakabilirsiniz; bilgisayarınızda Whisper ile yazıya çevrilir.
- Yerel görsel üretimi, Türkçe seslendirme ve anlatımlı video oluşturma (Creative Studio).

### Proje hafızası
- Proje kurallarını, kararları ve yapılan işleri `.codepartner/` klasöründe tutar; yeni sohbette nerede kaldığınızı bilir.
- `AGENTS.md`, `CLAUDE.md` gibi talimat dosyalarını okur.

### Diğer
- **WSL:** Komutları Linux (WSL) içinde çalıştırabilir.
- **Dil:** Türkçe ve İngilizce arayüz.
- **Kaynak izleme:** GPU, VRAM, CPU ve RAM izleme.
- **Gezgin entegrasyonu:** klasöre sağ tıklayıp "CodePartner ile aç".
- **Güncelleme:** uygulama içinden tek tıkla.

---

## Kurulum

1. [Releases](../../releases/latest) sayfasından `CodePartner-Setup-<sürüm>.exe` dosyasını indirip çalıştırın.
2. Dosya imzasız olduğundan Windows SmartScreen uyarı verebilir: **Ek bilgi → Yine de çalıştır**.
3. İlk açılışta **Kurulum** ekranı eksik bileşenleri (Ollama, yerel model, FFmpeg vb.) gösterir; istediklerinizi seçip kurabilir ya da atlayabilirsiniz.
4. Bir model bağlayın:
   - **Ollama:** `http://localhost:11434`
   - **LM Studio:** `http://localhost:1234/v1`
   - **OpenRouter:** API anahtarı
   - **Claude:** Claude Code ve Claude hesabınız ya da API anahtarı

**Güncelleme:** kurulu uygulamada **Ayarlar → Güncellemeler → Güncellemeleri denetle**. Ayarlarınız, anahtarlarınız ve sohbetleriniz korunur.

## Sistem gereksinimleri
- Windows 11 (64 bit).
- Yerel modeller için önerilen: 16 GB RAM ve 8 GB+ VRAM'li bir ekran kartı. Bulut veya Claude modelleriyle güçlü donanım gerekmez.

---

Bu depo yalnızca yayımlanan sürümleri içerir. Değişiklikler her sürümün notlarında yer alır.
