# Topla Kazan

Mahallendeki çöp alanlarını temizleyip puan kazanabileceğin mobil uyumlu bir web uygulaması.

## Çalıştırma

Proje statik bir web sitesidir; derleme veya bağımlılık kurulumu gerekmez. Depo klasöründe yerel sunucuyu başlat:

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresini aç. Konum paylaşımı ve temizlik gönderimi için tarayıcıdan konum izni ver.

## Giriş ve kayıt

Google ile giriş için `index.html` içindeki `CLIENT_ID` değerine Google OAuth istemci kimliğini ekle. Kimlik ayarlanana kadar “Girişsiz dene” seçeneği kullanılabilir. Veriler şu an yalnızca aynı tarayıcıdaki `localStorage` alanında tutulur; kullanıcılar arasında senkronizasyon için sunucu tarafı bir API ve veritabanı gerekir. Yönetim PIN'i de istemci tarafında demo amaçlıdır ve gerçek kullanıma uygun değildir.
