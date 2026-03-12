# Laser Cutting SVG: Wooden Holiday Decorations

# RU: Деревянные праздничные украшения --- пример лазерной резки

Мастерская декора «Лесная» готовит серию новогодних ёлочных игрушек из фанеры 3 мм. Дизайнер создал набор иллюстраций --- снежинки, ёлки, олени --- но все рисунки в растровом формате. Для лазерного станка нужны векторные контуры в SVG.

## Задача

Преобразовать 8 растровых иллюстраций (PNG, чёрно-белые силуэты на прозрачном фоне) в SVG-файлы с контурами для лазерной резки. Размер каждой игрушки --- 70--90 мм. В каждой должно быть отверстие для подвеса.

## Процесс

1. **Подготовка исходников.** Дизайнер убедился, что все 8 иллюстраций имеют прозрачный фон, чистые контуры и достаточный размер (1000 px по большей стороне). Каждое изображение уже содержало маленький кружок --- отверстие для ленты.

2. **Загрузка и обработка.** Файлы загружены в [app.stickercut.ru](https://app.stickercut.ru) по одному. Для каждого:
   - Удаление фона не потребовалось (фон прозрачный)
   - Выбран режим векторизации для создания всех контуров, включая внутренние вырезы
   - Детализация --- средняя (достаточно для плавных кривых, без избыточных узлов)
   - Сглаживание --- высокое (лазер хорошо справляется с плавными линиями)

3. **Проверка мелких элементов.** Особое внимание уделено снежинкам --- они содержат тонкие лучи. В превью проверено, что все лучи сохранены и не слиплись друг с другом. Минимальная ширина элемента --- 2 мм, что допустимо для лазерной резки фанеры.

4. **Экспорт.** Все 8 файлов скачаны в SVG. Каждый содержит замкнутые контуры, готовые для лазерного станка.

5. **Подготовка к резке.** В программе лазера (RDWorks) SVG-файлы импортированы, масштабированы до нужного размера и скомпонованы на листе фанеры 600 \u00D7 400 мм.

## Результат

- 8 уникальных дизайнов ёлочных игрушек, готовых к серийной лазерной резке
- Время подготовки всех 8 файлов: ~5 минут (вместо 2--3 часов ручной трассировки)
- Чистые контуры без лишних узлов --- лазер режет без рывков и задержек
- Все мелкие элементы (лучи снежинок, рога оленей) сохранены

## Использованные настройки

| Параметр | Значение |
|---|---|
| Формат исходников | PNG, ~1000 px, прозрачный фон |
| Режим | Векторизация |
| Удаление фона | Не потребовалось |
| Детализация | Средняя |
| Сглаживание | Высокое |
| Формат экспорта | SVG |

---

# EN: Wooden Holiday Decorations --- Laser Cutting Example

A craft workshop called "Forest" is producing a series of plywood Christmas ornaments (3 mm birch plywood). The designer created a set of illustrations --- snowflakes, trees, reindeer --- but all files are raster. The laser cutter needs vector contours in SVG.

## Task

Convert 8 raster illustrations (PNG, black-and-white silhouettes on transparent backgrounds) into SVG files with contours for laser cutting. Each ornament is 70--90 mm. Each must include a small hole for a hanging ribbon.

## Process

1. **Source preparation.** The designer confirmed all 8 illustrations had transparent backgrounds, clean edges, and adequate size (1000 px on the longest side). Each image already included a small circle for the ribbon hole.

2. **Upload and processing.** Files were uploaded to [app.stickercut.ru](https://app.stickercut.ru) one at a time. For each:
   - Background removal was not needed (already transparent)
   - Vectorization mode selected to capture all contours, including internal cutouts
   - Detail level set to medium (smooth curves without excessive nodes)
   - Smoothing set to high (lasers handle smooth paths well)

3. **Fine detail check.** Special attention was paid to the snowflake designs, which have thin rays. The preview confirmed all rays were preserved and didn't merge together. Minimum element width was 2 mm --- acceptable for laser cutting plywood.

4. **Export.** All 8 files downloaded as SVG. Each contains closed contour paths ready for the laser.

5. **Cutting preparation.** In the laser software (RDWorks), the SVG files were imported, scaled to the target size, and arranged on a 600 x 400 mm plywood sheet.

## Result

- 8 unique ornament designs ready for batch laser cutting
- Total file preparation time: ~5 minutes (instead of 2--3 hours manual tracing)
- Clean contours with no excess nodes --- the laser cuts without stuttering or pausing
- All fine details (snowflake rays, reindeer antlers) preserved accurately

## Settings Used

| Parameter | Value |
|---|---|
| Source format | PNG, ~1000 px, transparent background |
| Mode | Vectorization |
| Background removal | Not needed |
| Detail level | Medium |
| Smoothing | High |
| Export format | SVG |

## Попробуйте / Try It

**[Открыть СтикерКат / Open StickerCut](https://app.stickercut.ru)**

## Связанные материалы / Related Pages

- [Как подготовить файл для плоттера](../guides/ru/kak-podgotovit-fajl-dlya-plottera.md) | [How to Prepare a File for Plotter](../guides/en/how-to-prepare-file-for-plotter.md)
- [Как векторизовать логотип](../guides/ru/kak-vektorizovat-logotip.md) | [How to Vectorize a Logo](../guides/en/how-to-vectorize-logo.md)
- [Пример: трафарет](stencil-example.md)
