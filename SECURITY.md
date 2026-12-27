# Güvenlik Politikası (GZM - OdakPlan)

Bu belge, **GZM (OdakPlan)** projesinin güvenlik kurallarını, veri koruma standartlarını ve güvenlik açığı bildirim sürecini açıklar.

## 1. Desteklenen Sürümler
| Sürüm | Durum |
| :--- | :--- |
| Güncel (`main` dalı) | Aktif olarak destekleniyor ve güncelleniyor |

## 2. Güvenlik Önlemleri
- **Kimlik Doğrulama & Yetkilendirme:** Kullanıcı oturumları Firebase Authentication üzerinden yönetilir.
- **Veri İzolasyonu (Firestore Security Rules):**
  - Kullanıcılar yalnızca kendi verilerine (`users/{uid}`) erişebilir.
  - Yönetici paneli ve tüm kullanıcı kayıtları yalnızca yetkili yönetici hesabına açıktır.
  - Mesajlaşma (`chats/{threadId}`) yalnızca ilgili kullanıcı ile yönetici arasında izole edilmiştir; kullanıcılar birbirinin mesajlarını okuyamaz veya birbirine yazamaz.
  - Yeni kayıtlar güvenlik amacıyla 100 kullanıcı limiti ile sınırlandırılmıştır.
- **Varsayılan Reddetme (Default Deny):** İzin verilmeyen tüm veritabanı yolları dışarıya tamamen kapalıdır.
- **İstemci Tarafı Güvenliği:** Tarayıcı izinleri (konum, kamera, mikrofon, bildirim) yalnızca kullanıcının açık onayı ile istenir ve HTTPS üzerinden çalışır.

## 3. GitHub Üzerinde Açılması Gereken Güvenlik Ayarları
Deponuzu korumak için GitHub'da **Settings → Code security and analysis** bölümünden şu ayarları etkinleştirin:
1. **Secret scanning:** API anahtarı veya şifre sızıntılarını otomatik tespit eder.
2. **Push protection:** İçinde gizli anahtar bulunan bir kodun yanlışlıkla yüklenmesini engeller.
3. **Dependabot alerts:** Güvenlik açığı olan bağımlılıklar için uyarı verir.
4. **Private vulnerability reporting:** Güvenlik açıklarının herkese açık olmadan size bildirilmesini sağlar.

## 4. Firebase API Anahtarı Kısıtlama (Önerilen)
`index.html` içindeki Firebase `apiKey` istemci tarafında görünür olduğu için Google Cloud Console üzerinden şu kısıtlamayı eklemeniz önerilir:
- **Google Cloud Console → APIs & Services → Credentials**
- İlgili API anahtarını seçin → **Application restrictions → Websites (HTTP referrers)**
- İzin verilen adreslere yalnızca kendi sitenizi ekleyin:
  - `https://karabulutemre5261-crypto.github.io/*`

## 5. Güvenlik Açığı Bildirimi
Bir güvenlik açığı fark ederseniz lütfen herkese açık Issue açmak yerine doğrudan proje yöneticisi ile iletişime geçin:
- **E-posta:** `karabulutemre5261@gmail.com`
