# Sticker Production Workflow: Custom Brand Sticker Batch

# RU: Производство брендированных наклеек --- пример рабочего процесса

Небольшая кофейня «Зерно» заказала партию фигурных наклеек со своим логотипом для наклеивания на стаканы и упаковку. Дизайнер нарисовал логотип, но отдал файл только в PNG. Нужно подготовить контуры резки для партии из 500 наклеек.

## Задача

Из растрового логотипа (PNG, 2000 \u00D7 1400 px, прозрачный фон) получить SVG-файл с контуром резки для плоттера. Наклейки --- 60 \u00D7 40 мм, с белой обводкой 2 мм вокруг логотипа.

## Процесс

1. **Загрузка файла.** Менеджер кофейни открыл [app.stickercut.ru](https://app.stickercut.ru) и загрузил PNG-файл логотипа. Поскольку фон уже прозрачный, удаление фона не потребовалось.

2. **Настройка контура.** Установлен отступ контура 2 мм --- это создаёт белое поле вокруг логотипа, которое защищает изображение от неточности реза и придаёт наклейке аккуратный вид.

3. **Настройка сглаживания.** Выбрано среднее сглаживание. Логотип содержит и плавные кривые (форма кофейного зерна), и текстовый элемент --- среднее сглаживание сохраняет детали, но делает линию достаточно гладкой для плоттера.

4. **Проверка превью.** В режиме предварительного просмотра менеджер убедился, что контур корректно обходит все элементы логотипа, включая выступающий хвостик буквы «З» в названии.

5. **Экспорт.** Файл скачан в формате SVG для импорта в Roland CutStudio --- программу плоттера, который используется в типографии.

6. **Печать и резка.** Типография напечатала логотипы на листах виниловой плёнки, импортировала SVG-контур, выровняла его с печатью по меткам совмещения и запустила плоттерную резку.

## Результат

- 500 фигурных наклеек 60 \u00D7 40 мм, готовых к наклеиванию
- Время на подготовку контура: ~30 секунд (вместо 20 минут ручной обводки)
- Контур идеально совпал с печатью --- ни одна наклейка не ушла в брак из-за смещения реза

## Использованные настройки

| Параметр | Значение |
|---|---|
| Формат исходника | PNG, 2000 \u00D7 1400 px |
| Удаление фона | Не потребовалось (прозрачный фон) |
| Отступ контура | 2 мм |
| Сглаживание | Среднее |
| Формат экспорта | SVG |

---

# EN: Custom Brand Sticker Batch --- Workflow Example

A small coffee shop called "Grain" ordered a batch of die-cut stickers featuring their logo for cups and packaging. The designer delivered the logo as a PNG only. The task: prepare cut contours for a run of 500 stickers.

## Task

From a raster logo (PNG, 2000 x 1400 px, transparent background), produce an SVG file with a plotter-ready cut contour. Sticker size: 60 x 40 mm with a 2 mm white border around the logo.

## Process

1. **File upload.** The shop manager opened [app.stickercut.ru](https://app.stickercut.ru) and uploaded the PNG logo. Since the background was already transparent, no background removal was needed.

2. **Contour offset.** Set to 2 mm --- this creates a white margin around the logo that protects the printed image from slight cut misalignment and gives the sticker a clean, finished look.

3. **Smoothing.** Set to medium. The logo contains both smooth curves (the coffee bean shape) and a text element --- medium smoothing preserves detail while keeping the cut path smooth enough for the plotter blade.

4. **Preview check.** In the preview, the manager verified that the contour correctly traced all elements of the logo, including a decorative tail on one of the letters.

5. **Export.** Downloaded as SVG for import into Roland CutStudio --- the plotter software used by the print shop.

6. **Print and cut.** The print shop printed the logos on sheets of vinyl, imported the SVG contour, aligned it with the printed sheet using registration marks, and ran the plotter cut.

## Result

- 500 die-cut stickers, 60 x 40 mm, ready for application
- Contour preparation time: ~30 seconds (instead of 20 minutes manual tracing)
- Perfect print-to-cut alignment --- zero waste from misaligned cuts

## Settings Used

| Parameter | Value |
|---|---|
| Source format | PNG, 2000 x 1400 px |
| Background removal | Not needed (transparent background) |
| Contour offset | 2 mm |
| Smoothing | Medium |
| Export format | SVG |

## Попробуйте / Try It

**[Открыть СтикерКат / Open StickerCut](https://app.stickercut.ru)**

## Связанные материалы / Related Pages

- [Как сделать контур наклейки](../guides/ru/kak-sdelat-kontur-nakleyki.md) | [How to Make a Sticker Cut Contour](../guides/en/how-to-make-sticker-contour.md)
- [Как удалить фон для резки](../guides/ru/kak-udalit-fon-dlya-rezki.md) | [How to Remove Background for Cutting](../guides/en/how-to-remove-background-for-cutting.md)
- [Пример: виниловая резка](vinyl-cut-example.md)
