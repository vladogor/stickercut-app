# StickerCut — Контуры SVG для резки и печати за минуты

[![Try Online](https://img.shields.io/badge/Попробовать-онлайн-blue?style=for-the-badge)](https://app.stickercut.ru)
[![Website](https://img.shields.io/badge/Сайт-stickercut.ru-green?style=for-the-badge)](https://stickercut.ru)

> Сервис автоматической подготовки изображений к печати и плоттерной резке наклеек. Загрузите изображение — получите готовый SVG-контур для плоттера.

<!-- ![StickerCut Interface](images/hero-banner.png) -->

## Что делает СтикерКат

СтикерКат — веб-сервис, который автоматически подготавливает изображения к печати и плоттерной резке:

1. **Загрузите изображение** — PNG, JPG или PDF
2. **Система автоматически** находит объекты и удаляет фон
3. **Настройте параметры** — отступ контура, сглаживание кривых, чувствительность фона
4. **Скачайте результат** — готовый SVG или PDF для плоттера

Никаких ручных настроек в Illustrator. Никакого обведения контуров вручную. Результат за секунды.

<!-- ![Трассировка изображения — до и после](images/tracing-before-after.png) -->

## Возможности

| Функция | Описание |
|---------|----------|
| **Автоматическая трассировка** | Преобразование растрового изображения в векторный контур обрезки |
| **Удаление фона** | Интеллектуальное определение и удаление фона изображения |
| **Контур обрезки** | SVG-контур с настраиваемым отступом (offset) для плоттерной резки |
| **Режим наклеек** | Сплошной контур — идеально для печати и резки стикеров |
| **Режим трафарета** | Внутренние вырезы сохраняются — для трафаретной и лазерной резки |
| **Batch-обработка** | Обработка нескольких файлов одновременно, скачивание одним архивом |
| **Крупный формат** | Поддержка изображений до A0/A1 при 300 DPI |

## Поддерживаемые форматы

**Загрузка:** PNG, JPG, PDF — до 100 MB

**Экспорт:** SVG (векторные контуры), PDF (для печати)

## Как конвертировать PNG в SVG контур

1. Откройте [app.stickercut.ru](https://app.stickercut.ru)
2. Загрузите PNG или JPG изображение
3. Дождитесь автоматической обработки — объекты будут найдены, фон удалён
4. При необходимости настройте параметры: чувствительность фона, отступ контура, сглаживание
5. Нажмите «Скачать» — получите готовый SVG-файл с контуром обрезки

Подробнее: [PNG в SVG](docs/ru/png-v-svg.md) · [JPG в SVG](docs/ru/jpg-v-svg.md) · [Изображение в SVG](docs/ru/izobrazhenie-v-svg.md)

## Для кого

- **Типографии** — подготовка файлов для печати и плоттерной резки наклеек
- **Рекламные агентства** — быстрая векторизация макетов клиентов
- **Владельцы плоттеров** — готовые контуры обрезки для Silhouette, Cricut, Roland, Graphtec
- **Производство наклеек** — автоматические контуры обрезки без ручной обводки
- **Лазерная резка** — SVG-контуры для лазерных станков
- **Трафареты** — создание трафаретов из любого изображения
- **DIY и хобби** — декор, скрапбукинг, виниловые наклейки

## Почему не Illustrator или CorelDRAW

| | StickerCut | Illustrator | CorelDRAW | Inkscape |
|---|-----------|-------------|-----------|---------|
| Автоматическое удаление фона | ✅ | ❌ Вручную | ❌ Вручную | ❌ Вручную |
| Контур обрезки с offset | ✅ Автоматически | ❌ Вручную | ❌ Вручную | ❌ Вручную |
| Batch-обработка | ✅ | ❌ | ❌ | ❌ |
| Время на 1 файл | Секунды | 10–30 минут | 10–30 минут | 10–30 минут |
| Установка | Браузер | Desktop app | Desktop app | Desktop app |
| Стоимость | Бесплатно / ПРО | $22/мес | $30/год | Бесплатно |

СтикерКат не заменяет графические редакторы. Он решает одну конкретную задачу — **подготовку контуров обрезки** — и делает это быстрее и проще.

## Тарифы

### Любительский (бесплатно)
- 5 скачиваний в неделю
- До 5 заказов
- До 30 файлов в заказе
- Хранение заказов 30 дней

### ПРО
- **1 590 ₽/мес** при оплате за год
- **1 990 ₽/мес** при ежемесячной оплате
- Безлимитные скачивания
- Безлимитные заказы и файлы
- Массовое скачивание (ZIP)
- Авто-применение параметров
- Хранение заказов 1 год

Также доступны **пакеты скачиваний** — докупите нужное количество без подписки.

[Подробнее о тарифах →](https://app.stickercut.ru/subscription)

## Документация

### Конвертация форматов
- [PNG в SVG онлайн](docs/ru/png-v-svg.md) — конвертация PNG-изображений в SVG-контуры
- [JPG в SVG онлайн](docs/ru/jpg-v-svg.md) — конвертация JPG-изображений в SVG-контуры
- [Изображение в SVG](docs/ru/izobrazhenie-v-svg.md) — как преобразовать любое изображение в вектор
- [PDF в SVG контур](docs/ru/pdf-v-svg-kontur.md) — извлечение контуров из PDF-файлов

### Трассировка и векторизация
- [Трассировка изображения](docs/ru/trassirovka-izobrazheniya.md) — автоматическая трассировка в SVG
- [Векторизация изображения](docs/ru/vektorizatsiya-izobrazheniya.md) — онлайн-векторизация растровых изображений
- [Удаление фона](docs/ru/udalenie-fona.md) — удаление фона для подготовки к резке

### Контуры для резки
- [Контур для плоттера](docs/ru/kontur-dlya-plottera.md) — подготовка контуров для плоттерной резки
- [SVG для резки](docs/ru/svg-dlya-rezki.md) — готовые SVG-файлы для резки
- [Контур для наклеек](docs/ru/kontur-dlya-nakleek.md) — контуры обрезки для производства наклеек
- [Плоттерная резка контур](docs/ru/plotternaya-rezka-kontur.md) — всё о контурах для плоттерной резки
- [Трафарет из изображения](docs/ru/trafaret-iz-izobrazheniya.md) — создание трафаретов
- [SVG для лазерной резки](docs/ru/lazernaya-rezka-svg.md) — подготовка файлов для лазера

### Руководства
- [Как сделать контур наклейки](guides/ru/kak-sdelat-kontur-nakleyki.md)
- [Как подготовить файл для плоттера](guides/ru/kak-podgotovit-fajl-dlya-plottera.md)
- [Как векторизовать логотип](guides/ru/kak-vektorizovat-logotip.md)
- [Как сделать трафарет](guides/ru/kak-sdelat-trafaret.md)
- [Как удалить фон для резки](guides/ru/kak-udalit-fon-dlya-rezki.md)

### Примеры
- [Контур наклейки — пример](examples/sticker-contour-example.md)
- [SVG для лазерной резки — пример](examples/laser-cut-svg-example.md)
- [Виниловая резка — пример](examples/vinyl-cut-example.md)
- [Трафарет — пример](examples/stencil-example.md)

---

# 🇬🇧 StickerCut — Image to SVG Cut Path in Seconds

[![Try Online](https://img.shields.io/badge/Try-Online-blue?style=for-the-badge)](https://app.stickercut.ru)
[![Website](https://img.shields.io/badge/Website-stickercut.ru-green?style=for-the-badge)](https://stickercut.ru)

> Automatic image preparation for print-and-cut workflows. Upload an image — get a production-ready SVG cut path for your plotter.

## What StickerCut Does

StickerCut is a web service that automatically prepares images for printing and plotter cutting:

1. **Upload your image** — PNG, JPG, or PDF
2. **Automatic processing** — objects detected, background removed
3. **Adjust parameters** — contour offset, curve smoothing, background sensitivity
4. **Download result** — ready-to-cut SVG or PDF

No manual tracing in Illustrator. No drawing contours by hand. Results in seconds.

## Features

| Feature | Description |
|---------|-------------|
| **Auto tracing** | Convert raster images to vector cut paths automatically |
| **Background removal** | Intelligent background detection and removal |
| **Cut path generation** | SVG contour with adjustable offset for plotter cutting |
| **Sticker mode** | Solid contour — perfect for print-and-cut stickers |
| **Stencil mode** | Internal cutouts preserved — for stencil and laser cutting |
| **Batch processing** | Process multiple files at once, download as ZIP |
| **Large format** | Supports images up to A0/A1 at 300 DPI |

## Supported Formats

**Upload:** PNG, JPG, PDF — up to 100 MB

**Export:** SVG (vector contours), PDF (for print)

## How to Convert PNG/JPG to SVG Cut Path

1. Open [app.stickercut.ru](https://app.stickercut.ru)
2. Upload your PNG or JPG image
3. Wait for automatic processing — objects will be detected, background removed
4. Adjust parameters if needed: background sensitivity, contour offset, smoothing
5. Click "Download" — get a ready SVG file with cut contour

Learn more: [PNG to SVG](docs/en/png-to-svg.md) · [JPG to SVG](docs/en/jpg-to-svg.md) · [Image to SVG](docs/en/image-to-svg.md)

## Who It's For

- **Print shops** — preparing files for print-and-cut workflows
- **Sign makers & ad agencies** — fast vectorization of client artwork
- **Vinyl cutter owners** — ready cut paths for Silhouette, Cricut, Roland, Graphtec
- **Sticker production** — automatic cut contours without manual tracing
- **Laser cutting** — SVG contours for laser machines
- **Stencil makers** — create stencils from any image
- **DIY & crafts** — decor, scrapbooking, vinyl decals

## Why Not Illustrator or CorelDRAW

| | StickerCut | Illustrator | CorelDRAW | Inkscape |
|---|-----------|-------------|-----------|---------|
| Auto background removal | ✅ | ❌ Manual | ❌ Manual | ❌ Manual |
| Cut path with offset | ✅ Auto | ❌ Manual | ❌ Manual | ❌ Manual |
| Batch processing | ✅ | ❌ | ❌ | ❌ |
| Time per file | Seconds | 10–30 min | 10–30 min | 10–30 min |
| Installation | Browser | Desktop app | Desktop app | Desktop app |

StickerCut doesn't replace graphic editors. It solves one specific task — **preparing cut contours** — and does it faster and easier.

## Pricing

### Free
- 5 downloads per week
- Up to 5 projects
- Up to 30 files per project
- 30 days storage

### PRO
- **1,590 ₽/mo** (annual billing)
- **1,990 ₽/mo** (monthly billing)
- Unlimited downloads
- Unlimited projects and files
- Bulk download (ZIP)
- Auto-apply settings
- 1 year storage

Token packs are also available — buy individual downloads without a subscription.

[View pricing →](https://app.stickercut.ru/subscription)

## Documentation

### Format Conversion
- [PNG to SVG](docs/en/png-to-svg.md) — convert PNG images to SVG cut paths
- [JPG to SVG](docs/en/jpg-to-svg.md) — convert JPG images to SVG cut paths
- [Image to SVG](docs/en/image-to-svg.md) — convert any image to vector contours
- [PDF to SVG Contour](docs/en/pdf-to-svg-contour.md) — extract contours from PDF files

### Tracing & Vectorization
- [Auto Trace SVG](docs/en/auto-trace-svg.md) — automatic image tracing to SVG
- [Vectorize Image](docs/en/vectorize-image.md) — online raster-to-vector conversion
- [Background Removal](docs/en/background-removal.md) — remove background for cutting

### Cut Paths
- [SVG Cut Path](docs/en/svg-cut-path.md) — generate SVG files for cutting
- [Sticker Cut Contour](docs/en/sticker-cut-contour.md) — cut contours for sticker production
- [Vinyl Cutter SVG](docs/en/vinyl-cutter-svg.md) — SVG files for vinyl cutters
- [Contour for Plotter](docs/en/contour-for-plotter.md) — preparing contours for plotter cutting
- [Stencil Vectorization](docs/en/stencil-vectorization.md) — create stencils from images
- [Laser Cutting SVG](docs/en/laser-cutting-svg.md) — prepare files for laser cutting

### Guides
- [How to Make Sticker Contour](guides/en/how-to-make-sticker-contour.md)
- [How to Prepare File for Plotter](guides/en/how-to-prepare-file-for-plotter.md)
- [How to Vectorize a Logo](guides/en/how-to-vectorize-logo.md)
- [How to Make a Stencil](guides/en/how-to-make-stencil.md)
- [How to Remove Background for Cutting](guides/en/how-to-remove-background-for-cutting.md)

### Examples
- [Sticker Contour Example](examples/sticker-contour-example.md)
- [Laser Cut SVG Example](examples/laser-cut-svg-example.md)
- [Vinyl Cut Example](examples/vinyl-cut-example.md)
- [Stencil Example](examples/stencil-example.md)

---

**[🚀 Попробовать онлайн / Try Online →](https://app.stickercut.ru)**

© 2026 StickerCut · [stickercut.ru](https://stickercut.ru)
