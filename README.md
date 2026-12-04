# 📝 Not Aklımda

Firestore tabanlı, gerçek zamanlı çalışan, lacivert & beyaz çizgi roman temalı kişisel not uygulaması.
**Web Tabanlı Programlama** dersi uygulama örneği olarak geliştirilmiştir.

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)

## ✨ Özellikler

- Not oluşturma, düzenleme ve silme
- Klasörlere ayırma ve notları klasörler arasında sürükle-bırak ile taşıma
- Favori notlar ve renk etiketleri
- Notlarda arama
- Firestore ile gerçek zamanlı kayıt
- Gemini ile not özetleme ve anahtar kelime çıkarma

## 📁 Proje Yapısı

```
├── App.tsx                 # Ana uygulama
├── components/
│   ├── Sidebar.tsx         # Klasör menüsü
│   ├── NoteCard.tsx        # Not kartı
│   └── NoteEditor.tsx      # Not düzenleyici + AI özet
├── services/
│   ├── storageService.ts   # Firestore işlemleri
│   └── geminiService.ts    # Gemini özetleme
├── types.ts
└── constants.tsx
```

## 🚀 Çalıştırma

**Gereksinim:** Node.js 18+

```bash
npm install
cp .env.example .env.local   # GEMINI_API_KEY değerini kendi anahtarınla doldur
npm run dev
```

## 👩‍💻 Geliştiren

**Rabia Handil** · Bitlis Eren Üniversitesi, Bilgisayar Mühendisliği
