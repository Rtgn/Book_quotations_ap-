# 📚 Book API - Alıntı Toplama ve Yönetim Sistemi

Bu proje, Goodreads Quote API'sini kullanarak kitap alıntılarını toplayan, yöneten ve çeviren bir Python uygulamasıdır.

## 🎯 Proje Hakkında

Bu proje, Goodreads'ten alıntı toplama ve yönetme işlemlerini otomatikleştiren bir araç setidir. İngilizce alıntıları toplayıp Excel formatında saklayabilir, metin dosyalarına aktarabilir ve Türkçe çevirilerle çalışabilirsiniz.

## ✨ Özellikler

- 📖 **Çoklu Kaynak Desteği**: Yüzlerce yazar ve kitaptan alıntı toplama
- 🗄️ **Veritabanı Yönetimi**: Excel formatında alıntı veritabanı oluşturma ve güncelleme
- 📝 **Dışa Aktarma**: Alıntıları metin dosyasına aktarma
- 🔄 **Tekrar Önleme**: Otomatik tekrar kontrolü ile benzersiz alıntılar
- 🌍 **Çeviri Desteği**: Türkçe çevirilerle çalışma imkanı
- 🎲 **Rastgele Seçim**: Rastgele alıntı seçme özelliği

## 📋 Gereksinimler

- Python 3.7+
- pandas
- openpyxl (Excel dosyaları için)
- gazpacho (Goodreads API wrapper için)

## 🚀 Kurulum

1. Projeyi klonlayın:
```bash
git clone https://github.com/kullaniciadi/book_api.git
cd book_api
```

2. Gerekli paketleri yükleyin:
```bash
pip install -r requirements.txt
```

veya quote klasörü içindeyken:
```bash
cd quote
pip install -r requirements.txt
```

veya manuel olarak:
```bash
pip install pandas openpyxl gazpacho
```

## 📖 Kullanım

### Temel Alıntı Toplama

#### 1. Basit Alıntı Toplama (`simple_quotes.py`)
Popüler yazarlardan alıntı toplar ve `quotes_database.xlsx` dosyasına kaydeder:

```bash
python simple_quotes.py
```

#### 2. Çeşitli Alıntılar (`varied_quotes.py`)
Yazar ve kitap isimlerinden geniş bir yelpazede alıntı toplar:

```bash
python varied_quotes.py
```

#### 3. Rastgele Alıntılar (`random_quotes.py`)
Rastgele 10 alıntı seçer ve gösterir:

```bash
python random_quotes.py
```

#### 4. Excel'den Metin Dosyasına Aktarma (`export_to_text.py`)
Excel veritabanındaki alıntıları metin dosyasına aktarır:

```bash
python export_to_text.py
```

### Python Kodu ile Kullanım

```python
from quote import quote

# Belirli bir yazardan alıntı al
result = quote('Albert Einstein', limit=5)
for item in result:
    print(f"Yazar: {item['author']}")
    print(f"Kitap: {item['book']}")
    print(f"Alıntı: {item['quote']}\n")
```

## 📁 Proje Yapısı

```
book_api/
├── quote/
│   ├── quote/              # Ana kütüphane paketi
│   │   ├── __init__.py
│   │   ├── quote.py        # Goodreads API wrapper
│   │   ├── cli.py          # Komut satırı arayüzü
│   │   └── spinner.py      # Yükleme animasyonu
│   ├── simple_quotes.py    # Basit alıntı toplama
│   ├── varied_quotes.py    # Çeşitli alıntı toplama
│   ├── random_quotes.py    # Rastgele alıntı seçme
│   ├── export_to_text.py   # Excel'den metin dosyasına aktarma
│   ├── update_translations.py  # Çeviri güncelleme (geliştirilme aşamasında)
│   ├── setup.py            # Paket kurulum dosyası
│   ├── LICENSE             # MIT Lisansı
│   └── .gitignore          # Git ignore dosyası
├── README.md               # Bu dosya
└── requirements.txt        # Python bağımlılıkları (oluşturulmalı)
```

## 📊 Veri Dosyaları

Proje aşağıdaki veri dosyalarını kullanır:

- `quotes_database.xlsx`: Basit alıntı veritabanı
- `varied_quotes_database.xlsx`: Çeşitli alıntı veritabanı
- `turkce_book.txt`: Türkçe çeviriler (4930 satır)
- `quotes_YYYYMMDD_HHMMSS.txt`: Dışa aktarılmış alıntılar

**Not**: Bu dosyalar `.gitignore`'da listelenmiştir ve GitHub'a yüklenmez.

## 🔒 Güvenlik

- ✅ Gizli API anahtarları veya şifreler içermez
- ✅ Tüm veriler Goodreads'in halka açık API'sinden alınır
- ✅ Kişisel bilgi toplamaz veya saklamaz
- ✅ MIT Lisansı altında açık kaynak

## 🤝 Katkıda Bulunma

Katkılarınızı bekliyoruz! Lütfen:

1. Bu projeyi fork edin
2. Yeni bir branch oluşturun (`git checkout -b feature/yeni-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -am 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/yeni-ozellik`)
5. Bir Pull Request oluşturun

## 📝 Lisans

Bu proje MIT Lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.

## 🙏 Teşekkürler

- [quote](https://github.com/maxhumber/quote) - Goodreads Quote API wrapper'ı için
- [gazpacho](https://github.com/maxhumber/gazpacho) - Web scraping kütüphanesi için


## 🗺️ Yol Haritası

- [ ] Çeviri güncelleme aracının tamamlanması
- [ ] API rate limiting desteği
- [ ] Veritabanı yedekleme özelliği
- [ ] Web arayüzü eklenmesi
- [ ] Çoklu dil desteği

---


