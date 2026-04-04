# 💹 Finansal Kontrol Paneli

> Kişisel borsa, portföy ve bütçe takibi — tek dosya, sunucu yok, veri dışarı çıkmaz.

🔗 **[Canlı Uygulama →](https://KULLANICI_ADINIZ.github.io/REPO_ADINIZ/)**

---

## 🚀 GitHub Pages Kurulumu

### 1. Repoyu oluştur
[github.com/new](https://github.com/new) — **Private** repo önerilir (kişisel veri içerir)

### 2. Dosyaları yükle
```bash
git init
git add .
git commit -m "İlk yükleme"
git remote add origin https://github.com/KULLANICI_ADINIZ/REPO_ADINIZ.git
git push -u origin main
```

### 3. GitHub Pages'i aç
`Settings` → `Pages` → **Source:** `Deploy from a branch` → `main / (root)` → **Save**

Birkaç dakika sonra canlıya geçer: `https://KULLANICI_ADINIZ.github.io/REPO_ADINIZ/`

---

## 📋 Özellikler

| Sekme | İçerik |
|---|---|
| 📊 Genel Bakış | Toplam sermaye, borsa/fon/temettü karı, hesaplanan varlık |
| 💼 Portföy | Mevcut pozisyonlar, ağırlıklı ort. maliyet, anlık fiyat/kar |
| 📈 Borsa | İşlem tablosu, hisse başarı sıralaması, filtre |
| 💰 Gelir/Gider | Aylık bütçe, fatura takibi |
| 📉 Analizler | Yıllık karşılaştırma grafikleri |
| ✏️ Veri Girişi | Borsa, gelir, gider, fatura kayıt formları |

---

## 💾 Veri & Gizlilik

- Veriler yalnızca **tarayıcınızın localStorage**'ında tutulur — hiçbir sunucuya gönderilmez
- **⬇ Excel** butonuyla `.xlsx` yedeği alınabilir
- **↺** ile sıfırlama, **⚙️** ile başlangıç sermayesi ayarı

---

## ⚙️ Teknik

- Saf HTML / CSS / JS — framework yok, build adımı yok
- Komisyon: `%0,034546` (Borsa İstanbul)
- Portföy: ağırlıklı ortalama maliyet yöntemi
- Anlık fiyat: Google Finance / Yahoo Finance (CORS kısıtı olabilir)

---

## 📁 Dosya Yapısı

```
index.html    ← Tek dosya uygulama
README.md     ← Bu dosya  
.nojekyll     ← Jekyll'i devre dışı bırakır (GitHub Pages gereksinimi)
.gitignore
```

> ⚠️ Repoyu **Private** yapmanız önerilir — içinde kişisel finansal veriler olabilir.
