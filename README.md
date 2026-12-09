# Nöbetçi Eczane

Türkiye haritası ve il listesi üzerinden il seçerek nöbetçi eczane sorgulamak için hazırladığım arayüz. Context API ile, herhangi bir nöbetçi eczane API'si entegre edilebilecek şekilde basit tutuldu.

## Özellikler

- Etkileşimli Türkiye haritası üzerinden il seçimi
- Liste görünümü ve il adına göre arama (Türkçe karakter duyarlı)
- Harita ↔ liste görünümü arasında geçiş
- Seçilen il için Ant Design modal penceresi
- Context API ile seçilen ilin uygulama genelinde paylaşılması

## Teknolojiler

React, Vite, Tailwind CSS, Ant Design, React Router, Axios, turkey-map-react

## Çalıştırma

```bash
npm install
npm run dev
```

> Not: Eczane verisi için herhangi bir API henüz bağlanmamıştır; il verisi `src/data.js` içindedir.
