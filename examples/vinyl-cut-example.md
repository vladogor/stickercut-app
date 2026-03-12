# Vinyl Cutting: Vehicle Decals for a Delivery Fleet

# RU: Виниловые наклейки на автопарк доставки --- пример

Служба доставки «Стрела» брендирует свои фургоны. Нужно вырезать логотип компании из самоклеящегося винила и нанести на 20 автомобилей. Логотип есть только в растровом формате --- JPG на белом фоне, скачанный с сайта компании.

## Задача

Из JPG-логотипа (1800 \u00D7 600 px, белый фон) получить SVG-контур для резки самоклеящегося винила на плоттере. Финальный размер наклейки: 400 \u00D7 130 мм.

## Процесс

1. **Загрузка.** Менеджер открыл [app.stickercut.ru](https://app.stickercut.ru) и загрузил JPG-файл логотипа.

2. **Удаление фона.** Поскольку логотип на белом фоне, включено автоматическое удаление фона. Система корректно отделила тёмный логотип от белого фона.

3. **Режим обработки.** Выбрана векторизация --- для виниловой резки нужны контуры всех букв и графических элементов логотипа, а не просто внешняя обводка.

4. **Настройка параметров.** Установлена высокая детализация (логотип содержит текст, который должен остаться читаемым) и среднее сглаживание (баланс между точностью и плавностью линий).

5. **Проверка.** В превью проверено, что все буквы названия «СТРЕЛА» читаемы, стрелка в логотипе имеет чёткие углы, внутренние вырезы букв (А, Е) корректны.

6. **Экспорт и резка.** SVG-файл скачан, импортирован в SignCut Pro, масштабирован до 400 мм по ширине. Логотип вырезан из чёрного глянцевого винила на плоттере Roland.

## Результат

- 20 комплектов виниловых наклеек для автопарка (по 2 наклейки на автомобиль --- левый и правый борт)
- Время подготовки файла: ~40 секунд
- Все буквы чёткие, линии плавные --- наклейки выглядят как заводская маркировка
- Экономия: не пришлось заказывать векторизацию у дизайнера (обычно 1 500--3 000 \u20BD)

## Использованные настройки

| Параметр | Значение |
|---|---|
| Формат исходника | JPG, 1800 \u00D7 600 px |
| Удаление фона | Да (белый фон) |
| Режим | Векторизация |
| Детализация | Высокая |
| Сглаживание | Среднее |
| Формат экспорта | SVG |

---

# EN: Vehicle Decals for a Delivery Fleet --- Vinyl Cutting Example

A delivery service called "Arrow" is branding its fleet of vans. The company logo needs to be cut from adhesive vinyl and applied to 20 vehicles. The only available logo file is a JPG on a white background, downloaded from the company website.

## Task

From a JPG logo (1800 x 600 px, white background), produce an SVG contour for cutting adhesive vinyl on a plotter. Final decal size: 400 x 130 mm.

## Process

1. **Upload.** The fleet manager opened [app.stickercut.ru](https://app.stickercut.ru) and uploaded the JPG logo file.

2. **Background removal.** Since the logo has a white background, automatic background removal was enabled. The system cleanly separated the dark logo from the white background.

3. **Processing mode.** Vectorization was selected --- for vinyl cutting, contours of all letters and graphic elements are needed, not just an outer outline.

4. **Parameter tuning.** Detail level set to high (the logo contains text that must remain legible). Smoothing set to medium (balancing accuracy with smooth cutting lines).

5. **Preview check.** Verified that all letters in "ARROW" are legible, the arrow graphic has crisp angles, and internal cutouts in letters (A, R) are correct.

6. **Export and cut.** The SVG was downloaded, imported into SignCut Pro, and scaled to 400 mm wide. The logo was cut from black glossy vinyl on a Roland plotter.

## Result

- 20 sets of vinyl decals for the fleet (2 decals per vehicle --- left and right sides)
- File preparation time: ~40 seconds
- All letters crisp, lines smooth --- the decals look factory-applied
- Cost savings: no need to commission manual vectorization from a designer (typically 1,500--3,000 RUB)

## Settings Used

| Parameter | Value |
|---|---|
| Source format | JPG, 1800 x 600 px |
| Background removal | Yes (white background) |
| Mode | Vectorization |
| Detail level | High |
| Smoothing | Medium |
| Export format | SVG |

## Попробуйте / Try It

**[Открыть СтикерКат / Open StickerCut](https://app.stickercut.ru)**

## Связанные материалы / Related Pages

- [Как подготовить файл для плоттера](../guides/ru/kak-podgotovit-fajl-dlya-plottera.md) | [How to Prepare a File for Plotter](../guides/en/how-to-prepare-file-for-plotter.md)
- [Как удалить фон для резки](../guides/ru/kak-udalit-fon-dlya-rezki.md) | [How to Remove Background for Cutting](../guides/en/how-to-remove-background-for-cutting.md)
- [Пример: наклейки](sticker-contour-example.md)
