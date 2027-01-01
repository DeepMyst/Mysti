> **Topluluk çevirisi.** Bu sayfa, İngilizce README'nin 2.0.1 Beta 2 sürümünü anlatan haline dayanır. İki metin arasında fark görürseniz [güncel İngilizce README](README.md) geçerlidir. Çeviri güncellemelerine açığız.

<p align="center">
  <a href="README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.pt-BR.md">Português</a> | <a href="README.ar.md">العربية</a> | <a href="README.de.md">Deutsch</a> | <a href="README.fr.md">Français</a> | Türkçe | <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/DeepMyst/Mysti/releases/download/v2.0.1-beta.2/mysti-2.0.1-beta.2.vsix"><strong>Beta 2'yi indirin</strong></a> ·
  <a href="https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti">VS Code Marketplace</a> ·
  <a href="#başlangıç">Hızlı başlangıç</a> ·
  <a href="docs/DEMO_GALLERY.md">Demoları izleyin</a> ·
  <a href="#belgeler">Belgeler</a>
</p>

<table>
<tr>
<td width="50%">

https://github.com/user-attachments/assets/114f70b4-d52a-4d9b-9b42-c18acdc974e4

</td>
<td width="50%">

https://github.com/user-attachments/assets/b1a6b569-2be6-4ba9-8e37-e3dcdf9de626

</td>
</tr>
<tr>
<td align="center"><b>Kör noktalar</b> · 59 sn<br><sub>Bir ajanın kaçırdığını iki ajan nasıl görür</sub></td>
<td align="center"><b>Oy birliği</b> · 44 sn<br><sub>Bir kez sorun, aralarında tartışsınlar</sub></td>
</tr>
</table>

![Mysti: ajanlarınız VS Code içinde birlikte çalışıyor](docs/releases/2.0.1-beta.2/media/hero.png)

# Mysti

### Kodlama ajanlarınız. Tek bir ortak iş akışı.

**Claude Code, Codex ve diğer kodlama ajanlarını VS Code içinde bir araya getirin.** Birbirinden bağımsız görüşler isteyin, biten işi başka bir ajana devredin; bağlamı, ilerlemeyi ve yanıtları tek bir sohbette tutun.

Tek bir ajanla başlayın. İş başka bir bakış açısı gerektirdiğinde bir gözden geçiren ekleyin. Görsel denemeler için Canvas'ı, daha derin bir tartışmayı hak eden kararlar için Brainstorm'u (beyin fırtınası) kullanın.

**[Test edilmiş Beta 2 VSIX dosyasını indirin →](https://github.com/DeepMyst/Mysti/releases/download/v2.0.1-beta.2/mysti-2.0.1-beta.2.vsix)** · [Marketplace'ten kurun](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti) · [Yenilikleri görün](CHANGELOG.md)

[![main dalında CI](https://github.com/DeepMyst/Mysti/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/DeepMyst/Mysti/actions/workflows/ci.yml?query=branch%3Amain)
[![VS Code Marketplace](https://img.shields.io/badge/Marketplace-Install-007ACC)](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti)
[![VS Code 1.86+](https://img.shields.io/badge/VS_Code-1.86%2B-007ACC)](docs/GETTING-STARTED.md)
[![Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-9bdfc2)](LICENSE)

> **Güncel GitHub sürümü: 2.0.1 · Beta 2.** Marketplace'teki sürüm için [eklenti sayfasına bakın](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti). Mysti hâlâ beta aşamasındadır; projenizde kullanmaya karar verirken [doğrulanmış durumu ve kalan işleri](docs/PRODUCTION_READINESS.md) inceleyin.

[Neden Mysti](#neden-mysti) · [Çalışırken görün](#çalışırken-görün) · [Başlangıç](#başlangıç) · [Kullanım örnekleri](#ajanlarınızı-işe-koşun) · [Özellikler](#bir-sohbet-penceresinden-fazlası) · [Sağlayıcılar](#tercih-ettiğiniz-ajanları-getirin) · [SSS](#sık-sorulan-sorular)

## Neden Mysti

Bir kodlama işi çoğu zaman birden fazla düşünme biçimi ister: kodu anlamak, bir değişiklik önermek, yaklaşımı sorgulamak, sonra da sonucu gözden geçirmek. Mysti bu adımları tek bir yerde buluşturur.

- **Bağımsız yanıtları karşılaştırın.** Tek bir mesajda birkaç ajana seslenin; ilerlemeleri ve sonuçları ayrı ayrı göründüğü için kimin ne dediğini bilin.
- **Devri açıkça belirtin.** Bir ajandan işi bitirmesini isteyin, **ardından** başka bir ajan, tamamlanan sonucu bağlam olarak alıp gözden geçirsin.
- **Kodu sohbete taşıyın.** Aynı içeriği tekrar tekrar kopyalamak yerine dosya bahsetmelerini, seçili kodu, tanılamaları ve Git bağlamını kullanın.
- **Sevdiğiniz araçlarla devam edin.** 16 sağlayıcı bağdaştırıcısı arasından seçim yapın ya da Mysti koordinatörünü kullanın. Her sağlayıcı kendi model, hesap ve yetenek ayarlarını korur.
- **İşi düzenleyicinizden takip edin.** Sohbet geçmişi, ajan etkinliği, görsel çıktılar ve ilgili bağlı kaynaklar arasında geçiş yapın.

## Çalışırken görün

**3 dakika 18 saniyelik sesli anlatımlı turu izleyin:** Maya'nın ajanlarıyla geçirdiği bir haftayı takip edin: kurulum, sağlayıcı seçimi, ajanlar arası devir, Brainstorm, erişim denetimleri, geçmiş, Canvas ve bağlı araçlar.

https://github.com/user-attachments/assets/33aca1be-8fc2-4e0f-957a-153952289a85

[15 özellik demosunun tümünü keşfedin →](docs/DEMO_GALLERY.md) · [Turun bölümleri](docs/DEMO_GALLERY.md#tour-chapters) · [Özgün kayıtları indirin](https://github.com/DeepMyst/Mysti/releases/download/v2.0.1-beta.2/mysti-2.0.1-beta.2-feature-demos.zip)

*Turda, yayımlanan arayüz üzerinde açıkça etiketlenmiş örnek veriler kullanılır. Sağlayıcı hesapları ve canlı hizmetlerin davranışı ayrıca belgelenmiştir.*

## Başlangıç

**VS Code 1.86 veya üstüne**, Windows, macOS ya da Linux üzerinde güvenilir olarak işaretlenmiş yerel bir çalışma alanına ve **yapılandırılmış bir sağlayıcıya** ihtiyacınız var. İkinci bir sağlayıcı günlük sohbet için isteğe bağlıdır; iki ajanın yer aldığı iş akışları içinse gereklidir.

### 1. Mysti'yi kurun

İncelemeden geçmiş **2.0.1 Beta 2** derlemesi için [VSIX dosyasını indirin](https://github.com/DeepMyst/Mysti/releases/download/v2.0.1-beta.2/mysti-2.0.1-beta.2.vsix), Komut Paleti'ni açın, **Extensions: Install from VSIX** komutunu seçin ve indirdiğiniz dosyayı gösterin. Mevcut bir kurulumu güncellediyseniz ardından VS Code'u yeniden yükleyin.

Dilerseniz [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti)'te o anda yayında olan sürümü de kurabilirsiniz. [GitHub sürüm sayfasında](https://github.com/DeepMyst/Mysti/releases/tag/v2.0.1-beta.2) beta paketinin tam kendisi, sağlama toplamları ve doğrulama kaydı bulunur.

### 2. Bir ajan bağlayın

Komut Paleti'nden **Mysti: Open Chat** komutunu çalıştırın ya da Etkinlik Çubuğu'nda Mysti'ye tıklayın. Bir sağlayıcı seçin; kurulum kartını izleyerek kurulumu, oturum açma durumunu ve kullanılabilir modelleri kontrol edin.

Mevcut Claude Code, Codex veya desteklenen başka bir sağlayıcı hesabınızı kullanın. Yerel modeller için Ollama ya da LocalAI'ı yapılandırın. Mysti koordinatörü, DeepMyst hesabıyla oturum açmayı veya doğrudan yapılandırılmış bir OpenRouter anahtarını destekler. [Sağlayıcı kurulumu →](docs/PROVIDERS.md)

### 3. İlk iş olarak dar kapsamlı bir görev verin

**Add to Mysti Context** ile bir dosya ya da seçili kodu ekleyin, sonra şunu sorun:

```text
Bu kodun nasıl çalıştığını açıkla ve eklenecek en yararlı sonraki testi belirle.
```

Claude Code ve Codex'i yapılandırdıktan sonra bağımsız bir inceleme deneyin:

```text
@claude @codex Bu kodu uç durumlar açısından incele. Bulgularınızı ayrı ayrı açıklayın.
```

Seçtiğiniz sağlayıcının desteklediği bir erişim modu belirleyin, yanıtını ve yapmak istediği eylemleri inceleyin, sonra adım adım ilerleyin. Mysti'yi kenar çubuğunda kullanabilir ya da daha geniş bir sohbet sekmesinde açabilirsiniz.

**[Eksiksiz kurulum kılavuzu](docs/GETTING-STARTED.md)** · [Sorun giderme](docs/GETTING-STARTED.md#if-something-goes-wrong) · [Sağlayıcı uyumluluğu](docs/PROVIDERS.md#permissions-and-compatibility)

## Ajanlarınızı işe koşun

> **Türkçe yazarken:** Mysti görev sırasını ve aynı anda çalıştırılabilecek görevleri İngilizce sözcüklerden anlar. Bir ajanın diğerini beklemesi için sonraki etiketten hemen önce `then` yazın; `sonra` bu bağı kurmaz. `review`, `assess` veya `opinion` gibi sözcükler ya da bir katalog rolü içermeyen görevler yine çalışır, ancak salt okunur sayılmaz ve sırayla yürütülür. Bu yüzden aşağıdaki bazı örnekler İngilizce bırakılmıştır.

### Birbirinden bağımsız iki görüş alın

```text
@claude @codex What are your opinions on adding a cache to this API?
```

*(Bu API'ye önbellek eklemek konusunda ne düşünüyorsunuz?)*

Adı geçen her ajan soruyu alır ve kendi yanıtını verir. Birbirinden bağımsız salt okunur görevler aynı anda çalışabilir. Başarısız olan ya da kullanılamayan bir katılımcı görünür kalır; böylece gerçekten elinize ulaşan sonuçları değerlendirebilirsiniz.

![Claude Code ve Codex aynı sohbette birbirinden bağımsız yanıt veriyor](docs/media/previews/agent-opinions.gif)

### Tasarlayın, uygulayın, sonra gözden geçirin

```text
@claude Design a retry policy, then @codex review it for edge cases
```

*(Bir yeniden deneme politikası tasarla, ardından @codex bunu uç durumlar açısından incelesin.)*

İkinci ajan birinciyi bekler ve onun tamamlanmış sonucunu alır. Ön koşul olan adım başarısız olursa ona bağlı adım çalıştırılmaz. Aynı kalıbı, uygulama ve ardından gözden geçirme için de kullanabilirsiniz; ortak çalışma alanına yazabilecek işler sırayla yürütülür.

![Claude bir tasarımı tamamlıyor, ardından Codex sonucu gözden geçiriyor](docs/releases/2.0.1-beta.2/media/agent-workflow.gif)

*Örnek verilerle hazırlanmış gösterim. [Altyazılı anlatımı izleyin](docs/DEMO_GALLERY.md#bring-agents-together).*

### Her ajana belirli bir rol verin

```text
@claude:critic @codex:reviewer Bu öneriyi değerlendirin
```

Katalogdaki roller her ajanın bakış açısını ve erişimini belirler. Tek bir mesajda ayrı ayrı sorular da verebilirsiniz:

```text
@claude review the authentication design; @codex assess performance
```

*(@claude kimlik doğrulama tasarımını incelesin; @codex performansı değerlendirsin.)*

### Doğru bağlamı ekleyin

```text
@src/api.ts @claude @codex Bu API'yi inceleyin
@problems @claude Bu tanılamaları açıkla
@git @codex Mevcut değişiklikleri incele
```

İstediğiniz dosyayı dosya seçiciyle belirleyin ya da Context üzerinden ekleyin. Birden çok ajana açıkça görev verirken **Context'i veya dosya bahsetmelerini** kullanın; mesaj kutusuna eklenen dosyalar şu anda bu ajanlara iletilmez.

### Bir kararı Brainstorm ile tartın

Yapılandırılmış iki ajan ve bir tartışma stratejisi seçin: **Quick**, **Debate**, **Red Team**, **Perspectives** veya **Delphi**. Bir soru, ayrı ayrı yanıtlardan fazlasını gerektirdiğinde ajanların çözümlemelerini, tartışmasını ve son sentezi izleyin.

[Ajan görevlendirme kılavuzu](docs/MENTIONS.md) · [Brainstorm stratejileri](docs/BRAINSTORM.md) · [Personalar, beceriler ve roller](docs/PERSONAS-AND-SKILLS.md)

## Bir sohbet penceresinden fazlası

| İş akışınız | Mysti'nin sunduğu |
| --- | --- |
| **Kodu anlama ve değiştirme** | Akış halinde gelen yanıtlar, sağlayıcıya özgü model ve efor denetimleri, dosya bağlamı, tanılamalar ve Git özetleri. |
| **İkinci bir görüş alma** | Tamamlanmış bir yanıttan yola çıkarak özgün soruyu başka bir ajana gönderme ya da birkaç ajana açıkça sorma. |
| **Karar verme** | Bağımsız çözümleme, tartışma, sorgulama ve sentez için Brainstorm stratejileri. |
| **Görsel bir tasarımı keşfetme** | Sohbetinizin yanında canlı önizleme, cihaz biçimleri ve tema denetimleri sunan Canvas çıktıları. |
| **Çalışan bir uygulamayı inceleme** | Visual Test; ekran görüntülerini, bulguları ve raporları bir araya getirir. Tarayıcı kurulumu gerekebilir. |
| **Önceki bir işe dönme** | Sohbet geçmişi, dallandırma, bağlam sıkıştırma ve desteklenen yerel kod değişiklikleri için kontrol noktaları. |
| **Ekibinizin yöntemlerini uygulama** | Eldeki işe göre yerleşik ve özel personalar, yeniden kullanılabilir beceriler ve katalog rolleri. |
| **Taslağı sesle yazdırma** | Desteklenen VS Code ses komutlarıyla dikte; metni göndermeden önce gözden geçirin. |
| **Bağlı araçlarla çalışma** | Desteklenen uygulama ve araçları DeepMyst hesabınız üzerinden yapılandırma ve işte kullanılabilecek bağlantıları seçme. |
| **İlgili değişiklikleri fark etme** | Yerel Git etkinliği veya desteklenen bağlı GitHub/Slack kaynakları için proaktif izleme; inceleyebileceğiniz, kaynağına bağlantılı kanıtlarla. |

### Koda yakın görsel çalışma

Bir çıktının görünümünü keşfetmek için **Canvas**'ı, çalışan bir uygulamayı incelemek için **Visual Test**'i kullanın. Bunlar ayrı iş akışlarıdır: işlenmiş bir tasarım ile bir tarayıcı raporu farklı soruları yanıtlar.

[![Tema ve cihaz denetimleriyle örnek bir tasarım gösteren Mysti Canvas](docs/releases/2.0.1-beta.2/media/canvas-design.png)](docs/DEMO_GALLERY.md#design-and-inspect-visually)

[Canvas ve Visual Test'i izleyin](docs/DEMO_GALLERY.md#design-and-inspect-visually) · [Tüm özellikler kılavuzu](docs/FEATURES.md)

### Başlamadan önce ilgili bağlam

**Proactive gelen kutusu**, bir işe başlamadan önce depoda gözlemlenen değişiklikleri ve bağlı kaynaklardaki ilgili kanıtları incelemenizi sağlar. Yerel Git izlemeleri düzenleyici açıkken çalışır; yapılandırılmış bulut görevleri DeepMyst üzerinden yürütülür. İzleme salt okunurdur ve bir ajana eylem yetkisi vermez. [Proactive'i kurun →](docs/PROACTIVE.md)

## Tercih ettiğiniz ajanları getirin

Mysti, **16 sağlayıcı bağdaştırıcısı ile Mysti koordinatörünü** içerir. Hâlihazırda kullandığınız araçlarla başlayın, bir iş gerektirdiğinde diğerlerini yapılandırın.

| Sağlayıcı ailesi | Kullanılabilir bağdaştırıcılar |
| --- | --- |
| Kodlama ajanları | Claude Code · OpenAI Codex · Google Gemini CLI · GitHub Copilot CLI · Cline · Cursor |
| Diğer kodlama araçları | OpenClaw · OpenCode · Qwen Code · Hermes · Continue · Kimi Code |
| Yerel uç noktalar ve API uç noktaları | Ollama · LocalAI · OpenRouter · MiniMax |
| Mysti koordinatörü | DeepMyst ağ geçidi veya doğrudan yapılandırılmış bir OpenRouter anahtarı; desteklenen araçlar ve ajanlara görev devriyle |

Her bağdaştırıcının kendi kurulumu ve yetenekleri vardır. Modeller, abonelikler, ekler, onaylar ve kullanılabilir denetimler, seçilen sağlayıcıya ve hesaba bağlıdır. Ollama ve LocalAI bağdaştırıcıları araç çağrısı önerilerini çalıştırmaz, yalnızca gösterir. Bir sağlayıcının katalogda yer alması, her sağlayıcı/sürüm/hesap birleşiminin gerçek ortamda kabul testini tamamladığı anlamına gelmez.

**[Bir sağlayıcı seçip yapılandırın →](docs/PROVIDERS.md)**

## Bağlam, izinler ve kurtarma

- **Neyi paylaşacağınızı seçin.** Çalışma alanı dosyalarını, seçili metni, tanılamaları, Git bağlamını veya desteklenen ekleri ekleyin. Her sohbet paneli kendi bağlamını tutar.
- **İstenen işi inceleyin.** Hangi ajana ait olduğu belirtilen araç etkinliğini izleyin; sağlayıcınızın desteklediği erişim ve onay modlarını kullanın. Ajan etiketleri ek yetki vermez.
- **Durdurun ve yeniden odaklanın.** Etkin bir isteği iptal edin, sonucunu inceleyin ve daha net bir devam mesajı gönderin. Durdurmak, tamamlanmış dış eylemleri geri almaz.
- **Daha önceki bir noktaya dönün.** Bir sohbeti dallandırın ya da desteklenen yerel kod değişikliklerini kurtarmak için kontrol noktalarını kullanın. Projeniz için her zamanki sürüm denetimini ve yedekleri sürdürün.

İstemler ve sağladığınız bağlam, yapılandırılmış sağlayıcıya gider. Bağlı DeepMyst özellikleri hesabınızı ve seçtiğiniz bağlantıları kullanır. Mysti'nin telemetrisi VS Code'un telemetri ayarıyla bütünleşiktir; yerel modelle sohbet etmek, bağlı her özelliği çevrimdışı yapmaz. Bkz. [sağlayıcı onay sözleşmeleri](docs/NATIVE_APPROVAL.md), [özellik kılavuzu](docs/FEATURES.md) ve [güvenlik politikası](.github/SECURITY.md).

## Beta 2'deki yenilikler

Bu sürüm güvenilir bağlam, iptal ve kurtarma üzerine odaklanır:

- **OpenCode'da durdurma temizliği:** ayrı süreç gruplarında çalışan, Mysti'ye ait alt kabuk süreçleri de iptale dahil edilir; bu davranış gerçek macOS üzerinde sınırlı kapsamda doğrulanmıştır.
- **Sohbet sahipliği:** taslaklar, ekler, sıradaki mesajlar, geçmiş ve ikinci görüşler daha sağlam biçimde ele alınır.
- **Windows'ta CLI güncellemeleri:** npm tabanlı belirli kurulumlar, kabuk metin yerleştirmesi kullanılmadan denetlenir.
- **Daha güvenli giriş noktaları:** istem içeren derin bağlantılar eklenmeden önce incelemeye sunulur, paylaşılan içe aktarmalarda varsayılan seçenek reddetmektir ve hassas Git yapılandırması koordinatörün okumalarının dışında tutulur.
- **İncelenebilir bir sürüm:** yeterliliği doğrulanmış bir VSIX, sağlama toplamları, test kanıtları, 15 özellik kaydı ve başka sürümlerde de kullanılabilecek bir yayın kontrol listesi.

[Sürüm notları](docs/releases/2.0.1-beta.2/RELEASE-NOTES.md) · [Değişiklik günlüğü](CHANGELOG.md) · [Doğrulama](docs/releases/2.0.1-beta.2/VALIDATION.md) · [Kararlı sürüme kadar kalan işler](docs/PRODUCTION_READINESS.md)

## Sık sorulan sorular

<details>
<summary><strong>Birden fazla ajana veya DeepMyst hesabına ihtiyacım var mı?</strong></summary>

Normal sohbet için yapılandırılmış tek bir sağlayıcı yeterlidir. İki ajanın yer aldığı iş akışlarında ikisinin de yapılandırılmış olması gerekir. Doğrudan CLI ve uç nokta sağlayıcıları kendi kimlik bilgilerini kullanır; DeepMyst oturumu ise ağ geçidi ve bağlı DeepMyst özellikleri için kullanılır. Mysti koordinatörü, doğrudan yapılandırılmış bir OpenRouter anahtarını da destekler.

</details>

<details>
<summary><strong>Mysti'yi kurmak model erişimi veya kredi sağlar mı?</strong></summary>

Hayır. Mysti, Apache-2.0 lisanslı açık kaynaklı bir eklentidir. Sağlayıcı abonelikleri, model erişimi, API ücretleri ve varsa DeepMyst hesabı gereksinimleri ayrıdır. Çok ajanlı bir iş çalıştırdığınızda, katılan her sağlayıcı kendi kullanımını ayrıca ücretlendirebilir.

</details>

<details>
<summary><strong>Yerel modelleri kullanabilir miyim?</strong></summary>

Evet. Ollama'yı veya LocalAI'ı, çalışan bir sunucu ve kullanılabilir bir modelle yapılandırın. Bu bağdaştırıcılar sohbeti destekler ve önerilen araç çağrılarını gösterir; bu önerileri çalıştırmaz. Yapılandırılmış diğer sağlayıcılar ve bağlı özellikler uzak hizmetleri kullanabilir.

</details>

<details>
<summary><strong>Ajanlar aynı dosyaları aynı anda düzenler mi?</strong></summary>

Birbirinden bağımsız salt okunur görevler aynı anda yürüyebilir. Ortak çalışma alanını değiştirebilecek işler sırayla yürütülür. Açıkça yazılan <code>then</code>, sonraki görevin bir önceki görevden başarılı bir sonuç beklemesini sağlar. Bu, sohbet içinde işleyen bir akıştır ve sağlayıcının geçerli erişim denetimlerine tabidir.

</details>

<details>
<summary><strong>Bir ajan, model veya izin modu neden kullanılamıyor?</strong></summary>

Kurulum, kimlik doğrulama, model kullanım hakkı ve aktarım yeteneği ayrı ayrı gereksinimlerdir. Sağlayıcının kurulum kartına ve varsa yükseltme yönergelerine bakın. Bazı bağdaştırıcılar her erişim modunu zorunlu kılamaz. Desteklenen bir birleşim seçmek için [uyumluluk kılavuzunu](docs/PROVIDERS.md#permissions-and-compatibility) kullanın.

</details>

<details>
<summary><strong>Üretim ortamına hazır mı?</strong></summary>

Mysti 2.0.1 hâlâ beta aşamasındadır. Sürüm; kaynak kod, tarayıcı, çalışma zamanı, paket ve düzenleyici için otomatik doğrulama içerir. Gerçek sağlayıcı ve hesapların tam kapsamı, daha geniş kurtarma ve yükseltme kabulü ile uzun süreli testler henüz tamamlanmamıştır. [Hazırlık raporu](docs/PRODUCTION_READINESS.md) kanıtları, açık işleri ve yeniden kullanılabilir yayın ölçütlerini listeler.

</details>

## Belgeler

Bağlantı verilen belgeler İngilizcedir.

**[Belgeler ana sayfası](docs/README.md)** · [Görsel anlatımlar](docs/walkthroughs/README.md) · [Sorun giderme](docs/TROUBLESHOOTING.md) · [Yedekleme ve kurtarma](docs/BACKUP-AND-RECOVERY.md) · [Gizlilik](docs/PRIVACY.md)

| Kullanmaya başlayın | Derinlere inin |
| --- | --- |
| [Başlangıç](docs/GETTING-STARTED.md): kurulum, ilk görev ve sorun giderme | [Özellik kılavuzu](docs/FEATURES.md): sohbet, bağlam, denetimler ve ayarlar |
| [Sağlayıcı kurulumu](docs/PROVIDERS.md): hesaplar, modeller ve yetenek farkları | [Personalar ve beceriler](docs/PERSONAS-AND-SKILLS.md): yeniden kullanılabilir yöntemler ve özel yönergeler |
| [Ajan görevlendirme](docs/MENTIONS.md): etiketler, roller, paralel görüşler ve devirler | [Proactive](docs/PROACTIVE.md): izlemeler, kanıtlar ve kapsam |
| [Brainstorm](docs/BRAINSTORM.md): tartışma stratejileri ve sentez | [Mimari](docs/ARCHITECTURE.md): ana süreç, webview, yönlendirme ve sağlayıcılar |
| [Demo galerisi](docs/DEMO_GALLERY.md): tek bir özelliğe odaklanan 15 anlatım | [Üretime hazırlık](docs/PRODUCTION_READINESS.md): durum ve yayın kontrol listesi |

**Başvuru:** [Ayarlar](docs/SETTINGS.md) · [Komutlar ve kısayollar](docs/COMMANDS.md). **Ajanlar için:** [AGENTS.md](AGENTS.md) · [llms.txt](llms.txt) · [Makinece okunabilir belge haritası](docs/navigation.json).

## Bizimle geliştirin

Yeniden üretilebilen hata bildirimleri, gerçek sağlayıcılarla uyumluluk denetimleri, erişilebilir arayüz iyileştirmeleri ve sınanmış belge düzeltmeleri yararlı katkılardır. Hata bildirirken Mysti, VS Code, işletim sistemi ve sağlayıcı sürümlerinizi yazın; özel bağlamı çıkarın.

`.nvmrc` dosyasındaki Node sürümünü kullanın, ardından:

```sh
npm ci
npm run typecheck
npm test
npm run watch
```

Eklenti geliştirme penceresini (Extension Development Host) başlatmak için **F5**'e basın. Geliştirme akışı, tarayıcı denetimleri ve sağlayıcı sözleşmeleri için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bakın.

[Hata bildirin](https://github.com/DeepMyst/Mysti/issues/new/choose) · [Bir fikri tartışın](https://github.com/DeepMyst/Mysti/issues) · [Yol haritasını inceleyin](plans/README.md)

## Katkıda bulunanlar

Mysti'yi daha iyi hale getirmeye yardım eden herkese teşekkürler!

<a href="https://github.com/BahaAbuNojaim"><img src="https://avatars.githubusercontent.com/u/6247079?v=4" width="60" height="60" style="border-radius:50%" alt="BahaAbuNojaim" /></a>
<a href="https://github.com/MostlyKIGuess"><img src="https://avatars.githubusercontent.com/u/135974627?v=4" width="60" height="60" style="border-radius:50%" alt="MostlyKIGuess" /></a>
<a href="https://github.com/a-programmers-programmer"><img src="https://avatars.githubusercontent.com/u/161260774?v=4" width="60" height="60" style="border-radius:50%" alt="a-programmers-programmer" /></a>
<a href="https://github.com/patrick-fu"><img src="https://avatars.githubusercontent.com/u/20736775?v=4" width="60" height="60" style="border-radius:50%" alt="patrick-fu" /></a>
<a href="https://github.com/3em0"><img src="https://avatars.githubusercontent.com/u/59153706?v=4" width="60" height="60" style="border-radius:50%" alt="3em0" /></a>

[Katkı kılavuzuyla](CONTRIBUTING.md) topluluğa katılın.

## Denemeye hazır mısınız?

Bir ajan seçin ve projenizdeki gerçek bir işle başlayın. Gerektiğinde bir bakış açısı daha ekleyin.

**[Beta 2'yi indirin →](https://github.com/DeepMyst/Mysti/releases/download/v2.0.1-beta.2/mysti-2.0.1-beta.2.vsix)** · [Marketplace sayfasını açın](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti) · [Kurulum kılavuzunu izleyin](docs/GETTING-STARTED.md)

## Lisans

[Apache License 2.0](LICENSE). [DeepMyst](https://www.deepmyst.com/mysti) ve Mysti topluluğu tarafından geliştirilmiştir. Sağlayıcı adları ve ticari markalar ilgili sahiplerine aittir.
