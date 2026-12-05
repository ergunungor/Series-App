# Series

Antrenman programını yapay zekayla oluşturan, kendi programını elle kurmanı sağlayan ve antrenmanını set set takip eden bir fitness uygulaması. Flutter ile yazıldı; iOS ve Android'de çalışır.

<p align="center">
  <img src="docs/screenshots/01-ana-sayfa.png" width="23%" alt="Ana Sayfa" />
  <img src="docs/screenshots/04-program-detay.png" width="23%" alt="Program detayı" />
  <img src="docs/screenshots/06-gun-superset.png" width="23%" alt="Süperset" />
  <img src="docs/screenshots/07-kendin-olustur.png" width="23%" alt="Kendin Oluştur" />
</p>

## Özellikler

**Program oluşturma**
- **AI ile oluştur:** 10 soruluk anketle (yaş, deneyim, hedef, odak bölgeler, ekipman, sağlık kısıtları, süre) sana özel program. Gün bölünmesi, set/tekrar/dinlenme kurallarla belirlenir; yapay zeka her kas grubu için aday hareketlerden seçim yapar ve teknik ipucu yazar. Yapay zeka yanıt vermezse kural tabanlı yedek devreye girer.
- **Kendin oluştur:** 1300+ hareketlik havuzdan arayarak, kas grubuna göre filtreleyerek hareket seç; set, tekrar ya da süre, dinlenme, **süperset**, **dropset** ve **ısınma** ayarla. Sürükleyerek sırala, kaydırarak sil. Yarım kalan program otomatik saklanır.
- **Program yükle:** Başka bir yerden kopyaladığın programı yapıştır. Hazır JSON formatı yapay zekasız çevrilir; düz metin yapay zekayla okunur. Hareketler havuzla eşleşir, GIF ve talimatlar otomatik bağlanır.
- **Düzenle (AI):** "Bench yerine dumbbell press koy", "tüm molaları 90 sn yap" gibi isteklerle programı ya da tek bir günü değiştir. Yapay zeka yalnızca değişiklik listesi üretir, uygulamayı kod yapar; istemediğin hiçbir şey değişmez.

**Antrenman**
- Hareket GIF'i ve Türkçe talimatlarla set set takip, tekrar/kilo girişi ve önceki performans.
- **Süperset:** hareketler ara vermeden art arda yapılır, mola turun sonunda. **Dropset:** her setten sonra ağırlığı azaltıp devam. **Isınma:** tekrar ve kilo sorulmaz, kayıt tutulmaz.
- Dinlenme sayacı, süreli hareketler için zamanlayıcı, set sesleri (müziği durdurmaz; Ayarlar'dan "birlikte / kıs / duraklat").

**Takip**
- Geçmiş antrenmanlar, hareket bazlı güç gelişimi (tahmini 1TM), haftalık antrenman grafiği, toplam kaldırılan ağırlık.

**Arayüz**
- Ekranlar arasında kaydırarak geçiş, basılı tutup kaydırılan "liquid glass" alt gezinme çubuğu.
- Her hareket için bilgi kartı: GIF ve adım adım talimat.

## Ekran görüntüleri

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-ana-sayfa.png" width="200" /><br/><sub>Ana Sayfa</sub></td>
    <td align="center"><img src="docs/screenshots/02-programlar.png" width="200" /><br/><sub>Programlar</sub></td>
    <td align="center"><img src="docs/screenshots/03-yeni-program.png" width="200" /><br/><sub>Yeni Program</sub></td>
    <td align="center"><img src="docs/screenshots/04-program-detay.png" width="200" /><br/><sub>Program detayı</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/05-gun-isinma.png" width="200" /><br/><sub>Gün: ısınma bölümü</sub></td>
    <td align="center"><img src="docs/screenshots/06-gun-superset.png" width="200" /><br/><sub>Gün: süperset</sub></td>
    <td align="center"><img src="docs/screenshots/07-kendin-olustur.png" width="200" /><br/><sub>Kendin Oluştur</sub></td>
    <td align="center"><img src="docs/screenshots/08-hareket-duzenle.png" width="200" /><br/><sub>Hareket ayarları</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/09-antrenmanlarim.png" width="200" /><br/><sub>Antrenmanlarım</sub></td>
    <td align="center"><img src="docs/screenshots/10-program-yukle.png" width="200" /><br/><sub>Program Yükle</sub></td>
    <td align="center"><img src="docs/screenshots/11-anket.png" width="200" /><br/><sub>AI anketi</sub></td>
    <td align="center"><img src="docs/screenshots/12-profil.png" width="200" /><br/><sub>Profil ve ayarlar</sub></td>
  </tr>
</table>

> Ekran görüntüleri iOS Simülatörü'nden (iPhone 16e) alındı. Kişisel bilgiler gizlendi; hareket GIF'lerinin telifi nedeniyle antrenman ekranı ve GIF kartları eklenmedi.

## Mimari

```
Flutter uygulaması  ──►  Supabase (Auth + Postgres)        giriş, programlar, antrenman kayıtları
        │                        ▲
        │  (supabase.co erişilemezse)
        ├───────────►  Cloudflare Worker (vekil)           cloudflare/supabase-proxy
        │
        └───────────►  FastAPI backend (Render)  ──►  Groq (OpenAI uyumlu LLM)
                          program üretimi, yükleme,         gpt-oss-120b / gpt-oss-20b
                          AI ile düzenleme
```

- **Uygulama:** Flutter 3.47 / Dart 3.7, `go_router`, `supabase_flutter`, `audioplayers`, `lottie`, `shared_preferences`.
- **Backend:** FastAPI (`backend/app`), `httpx` ile OpenAI uyumlu LLM çağrısı; Supabase'e `supabase-py` ile yazar. Sağlayıcı ortam değişkeniyle seçilir (Groq, OpenRouter, Cerebras ya da Gemini).
- **Veri:** Hareket havuzu `assets/exercises.json` (uygulama) ve `backend/app/exercises.json` (backend) dosyalarında, aynı içerik.
- **Vekil:** Bazı operatörlerde `supabase.co` engelli; uygulama önce doğrudan bağlanmayı dener, 3 sn içinde ulaşamazsa Cloudflare Worker üzerinden devam eder. Ayrıntı: [`cloudflare/supabase-proxy/README.md`](cloudflare/supabase-proxy/README.md).

### Program üretimi nasıl çalışır

1. `workout_planner.py` gün şablonlarını (tam vücut, itiş/çekiş/bacak, üst/alt) ve her günün kas dağılımını belirler; deneyim ve hedefe göre set/tekrar/dinlenme verir.
2. `exercise_catalog.py` ekipmana, sağlık kısıtlarına ve odak bölgelere göre her yuva (squat, hinge, lunge, leg press, row, pulldown…) için aday listesi çıkarır.
3. Yapay zeka yalnızca adaylardan seçim yapar ve her harekete teknik ipucu yazar (~1,5 bin token; tüm havuzu göndermek yerine).
4. Çıktı doğrulanır: gün içinde iki squat/deadlift olmaz, eksikler havuzdan tamamlanır, bileşik hareketler öne alınır.

### Program yükleme ve düzenleme

- `parse-program`: hazır JSON (`exercise_id` içeren `schedule` yapısı) kodla çevrilir; düz metin LLM ile okunur, hareketler önce yaygın ad sözlüğü, sonra benzerlik ve gerekirse toplu LLM ayrımıyla havuza eşlenir.
- `revise-program`: LLM işlem listesi döndürür (`replace`, `add`, `remove`, `set`, `move`, `superset`, `add_day`…); `program_edit.py` bunları programa uygular.

## Proje yapısı

```
lib/
  screens/      ekranlar (ana sayfa, programlar, antrenman oturumu, program oluşturucu…)
  widgets/      ortak bileşenler (alt bar, butonlar, bilgi kartı, AI düzenleme sayfası…)
  services/     Supabase erişimi, program ve egzersiz servisleri, ayarlar
  models/       Program, antrenman günü, hareket, set kaydı
  utils/        seans akışı (süperset/dropset ilerleyişi), isim biçimleme
  config/       API adresleri
backend/
  app/          FastAPI uygulaması, LLM katmanı, hareket kataloğu, planlayıcı
  tests/        backend testleri
cloudflare/     Supabase vekili (Worker)
assets/         hareket havuzu, görseller, sesler, animasyonlar
test/           Flutter testleri
```

## Kurulum

### Gereksinimler

- Flutter 3.47+ (Dart ^3.7.2)
- Python 3.13 (backend için)
- Supabase projesi (Auth + Postgres)
- Bir OpenAI uyumlu LLM anahtarı (ör. Groq) ya da Gemini anahtarı

### Uygulama

```bash
flutter pub get
flutter run
```

`lib/config/api_config.dart` içindeki `baseUrl` backend adresini, `supabaseUrl` Supabase projesini gösterir. Yerel backend için `baseUrl` değerini `http://127.0.0.1:8000` yap.

Supabase tarafında şu tablolar kullanılır: `profiles`, `programs`, `workouts` (`exercises` alanı JSON), `exercise_logs`; ayrıca hesap silme için `delete_user_account` fonksiyonu.

### Backend

```bash
cd backend
python3.13 -m venv venv
source venv/bin/activate
pip install -r app/requirements.txt
cp .env.example .env      # değerleri doldur
uvicorn app.main:app --reload
```

`.env` değişkenleri:

| Değişken | Açıklama |
| --- | --- |
| `LLM_PROVIDER` | `openai` (Groq vb.) ya da `gemini` |
| `LLM_API_KEY`, `LLM_BASE_URL` | OpenAI uyumlu uç için anahtar ve adres (`https://api.groq.com/openai/v1`) |
| `LLM_MODEL_PRO` / `LLM_MODEL_FLASH` | Güçlü ve hızlı model (varsayılan `openai/gpt-oss-120b` / `openai/gpt-oss-20b`) |
| `LLM_MODEL_PRO_FALLBACK` / `LLM_MODEL_FLASH_FALLBACK` | 429/5xx durumunda yedek model |
| `LLM_MAX_TOKENS` | Yanıt üst sınırı (varsayılan 16000) |
| `SUPABASE_URL`, `SUPABASE_KEY` | Backend'in programları kaydettiği Supabase projesi |

Uç noktalar: `GET /`, `POST /api/generate-program`, `POST /api/parse-program`, `POST /api/save-program`, `POST /api/revise-program`.

### Testler

```bash
flutter analyze
flutter test

cd backend && python -m unittest discover tests
```

### Derleme

```bash
flutter build apk --release                 # Android
flutter install --release -d <cihaz-id>     # iPhone'a kurulum
```

Android'de `INTERNET` izni ana manifestte tanımlıdır; release derlemede ağ erişimi için gereklidir.

## Dağıtım

- **Backend:** Render'da `main` dalından otomatik dağıtılır. Ücretsiz planda uyumasın diye periyodik ping (ör. UptimeRobot, 14 dk) kullanılır.
- **Vekil:** `cd cloudflare/supabase-proxy && npx wrangler deploy`.

## Lisans ve atıflar

- **Hareket verisi:** Hareket adları, kategoriler ve talimat metinleri [hasaneyldrm/exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset) deposundandır (MIT). Çok dilli talimatlardan yalnızca Türkçe ve İngilizce kullanılır.
- **Hareket GIF'leri:** © [Gym visual](https://gymvisual.com/). Görseller yukarıdaki depoda izinle yayımlanıyor; yeniden kullanımı Gym visual'ın şartlarına tabidir. Bu depodaki uygulama GIF'leri çalışma zamanında o depodan çeker. Ticari ya da mağaza dağıtımı için Gym visual'dan ayrıca lisans alınmalıdır.
- Bu projenin kendi kaynak kodu için henüz bir lisans dosyası eklenmedi.
