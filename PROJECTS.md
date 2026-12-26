# Talven project index / Каталог проектов

100 native utility previews (0.2.0): **71 Rust · 29 C++**. For English documentation, open the repository README; Russian documentation is in README.ru.md.

100 нативных утилит. В каждой опубликованы исходники, документация и проверки. Визуальный UI и Windows runtime ещё не полностью проверены; ограничения перечислены в README.

## Системы и диагностика

**Systems and PC diagnostics**

| Project | Language | Назначение |
|---|---|---|
| [MoveGuard](https://github.com/okosus045/MoveGuard) | Rust | Предварительная карта ссылок на перемещаемую папку. |
| [LagDetective](https://github.com/okosus045/LagDetective) | C++ | Последняя минута нагрузки перед зависанием. |
| [DiskTrace](https://github.com/okosus045/DiskTrace) | C++ | Рост файлов и признаки открытых дескрипторов. |
| [ChangeJournal](https://github.com/okosus045/ChangeJournal) | C++ | Сравнение снимков драйверов, программ и настроек. |
| [PowerLeak](https://github.com/okosus045/PowerLeak) | C++ | Сравнение заряда и признаков пробуждений. |
| [CableCheck](https://github.com/okosus045/CableCheck) | C++ | Наблюдаемые параметры USB и сравнение снимков. |
| [AudioDoctor](https://github.com/okosus045/AudioDoctor) | C++ | Диагностика локальных аудиоустройств и виртуальных кабелей. |
| [DriveHealth](https://github.com/okosus045/DriveHealth) | C++ | Показания состояния дисков без нагрузочных тестов. |
| [BootDiary](https://github.com/okosus045/BootDiary) | C++ | Сведения о времени загрузки и выключения. |
| [DisplayInfo](https://github.com/okosus045/DisplayInfo) | C++ | Параметры мониторов и проверка EDID. |
| [ProcessMap](https://github.com/okosus045/ProcessMap) | C++ | Дерево процессов с индивидуальными метриками. |
| [FileLockInspector](https://github.com/okosus045/FileLockInspector) | C++ | Признаки использования выбранного файла процессами. |
| [AppCompatDoctor](https://github.com/okosus045/AppCompatDoctor) | C++ | Статическая диагностика архитектуры PE и DLL-импортов. |
| [UpdateLens](https://github.com/okosus045/UpdateLens) | C++ | Сравнение запусков двух доверенных программ. |
| [FocusLedger](https://github.com/okosus045/FocusLedger) | C++ | Добровольный локальный учёт времени приложений. |
| [FolderTreemap](https://github.com/okosus045/FolderTreemap) | C++ | Карта размеров файлов и папок. |
| [OpenFix](https://github.com/okosus045/OpenFix) | C++ | Определение формата и целостности файла. |
| [Talven-FreeAV](https://github.com/okosus045/Talven-FreeAV) | Rust | Дополнительный локальный сканер файлов с опциональным ClamAV. |
| [ServicePulse](https://github.com/okosus045/ServicePulse) | C++ | Наблюдение за состояниями выбранных служб. |

## Сеть

**Networking**

| Project | Language | Назначение |
|---|---|---|
| [FixMyInternet](https://github.com/okosus045/FixMyInternet) | C++ | Диагностика DNS, шлюза и HTTPS. |
| [ServerPassport](https://github.com/okosus045/ServerPassport) | C++ | Сравнение DNS/TLS/SSH-наблюдений до и после миграции. |
| [WiFiSurvey](https://github.com/okosus045/WiFiSurvey) | C++ | История доступных показателей Wi-Fi. |
| [NetBudget](https://github.com/okosus045/NetBudget) | C++ | Счётчики байтов и скорости локального интерфейса. |
| [PortWatch](https://github.com/okosus045/PortWatch) | C++ | Признаки локально слушающих/связанных TCP/UDP-портов. |

## Данные и безопасность файлов

**Data and file safety**

| Project | Language | Назначение |
|---|---|---|
| [BeforeReset](https://github.com/okosus045/BeforeReset) | Rust | Проверка выбранных резервных копий перед сбросом. |
| [CopyProof](https://github.com/okosus045/CopyProof) | Rust | Сравнение папок и переносимые SHA-256-манифесты. |
| [SendCheck](https://github.com/okosus045/SendCheck) | Rust | Предварительная проверка папок и ZIP перед отправкой. |
| [CacheProof](https://github.com/okosus045/CacheProof) | Rust | Карта кэшей и доказательств воспроизводимости. |
| [PathCheck](https://github.com/okosus045/PathCheck) | Rust | Ограничения путей и конфликтов имён разных ОС. |
| [RenamePlan](https://github.com/okosus045/RenamePlan) | Rust | Предпросмотр пакетных переименований. |
| [ConfigDiff](https://github.com/okosus045/ConfigDiff) | Rust | Структурное сравнение JSON/TOML/INI с маскированием. |
| [TableDoctor](https://github.com/okosus045/TableDoctor) | Rust | Аудит качества CSV/TSV. |
| [DataSlice](https://github.com/okosus045/DataSlice) | Rust | Разбиение таблиц с учётом логических строк и байтов. |
| [DataMasker](https://github.com/okosus045/DataMasker) | Rust | Выборочное удаление и маскирование столбцов. |
| [JsonWorkbench](https://github.com/okosus045/JsonWorkbench) | Rust | Строгий разбор и дерево JSON; локальная Schema. |
| [RepoCleanroom](https://github.com/okosus045/RepoCleanroom) | Rust | Локальный поиск распространённых секретов перед публикацией. |

## Изображения, дизайн и звук

**Images, design and audio**

| Project | Language | Назначение |
|---|---|---|
| [PhotoJourney](https://github.com/okosus045/PhotoJourney) | Rust | Поиск похожих и точных копий фото. |
| [PrivacyPreview](https://github.com/okosus045/PrivacyPreview) | Rust | Локальная непрозрачная редакция скриншотов и OCR. |
| [ScreenDiff](https://github.com/okosus045/ScreenDiff) | Rust | Попиксельное сравнение и тепловая карта. |
| [PhotoContactSheet](https://github.com/okosus045/PhotoContactSheet) | Rust | Печатные контактные листы из фото. |
| [PrintProof](https://github.com/okosus045/PrintProof) | Rust | Расчёт полей, обрезки и эффективного DPI. |
| [ImageBudget](https://github.com/okosus045/ImageBudget) | Rust | Подбор размера и качества изображения. |
| [ScreenshotFinder](https://github.com/okosus045/ScreenshotFinder) | Rust | Поиск пользовательских скриншотов локальным OCR. |
| [ColorVisionPreview](https://github.com/okosus045/ColorVisionPreview) | Rust | Приближённые модели восприятия цвета для дизайна. |
| [PaletteHarvest](https://github.com/okosus045/PaletteHarvest) | Rust | Извлечение цветовой палитры из изображения. |
| [ContrastLens](https://github.com/okosus045/ContrastLens) | Rust | Расчёт контраста и подбор альтернативных цветов. |
| [MetaScrub](https://github.com/okosus045/MetaScrub) | Rust | Проверка метаданных изображения и новый чистый PNG. |
| [VideoFrameSheet](https://github.com/okosus045/VideoFrameSheet) | Rust | Контактный лист кадров локального видео. |
| [MediaDoctor](https://github.com/okosus045/MediaDoctor) | C++ | Техническая диагностика локального видео/аудио. |
| [AudioLevel](https://github.com/okosus045/AudioLevel) | Rust | Статистика peak/RMS PCM WAV без воспроизведения. |
| [FontScope](https://github.com/okosus045/FontScope) | Rust | Покрытие Unicode и метаданные шрифтов. |

## Документы и текст

**Documents and text**

| Project | Language | Назначение |
|---|---|---|
| [TextLens](https://github.com/okosus045/TextLens) | Rust | Невидимые Unicode-символы и предпросмотр нормализации. |
| [DocDiff](https://github.com/okosus045/DocDiff) | Rust | Сравнение текстов со скрытым по умолчанию содержимым отчёта. |
| [KeyboardRescue](https://github.com/okosus045/KeyboardRescue) | Rust | Исправление текста, набранного не в той раскладке. |
| [LinkAudit](https://github.com/okosus045/LinkAudit) | Rust | Проверка локальных ссылок и якорей Markdown/HTML. |
| [MarkdownOutline](https://github.com/okosus045/MarkdownOutline) | Rust | Иерархия заголовков и экспорт оглавления. |
| [PDFProof](https://github.com/okosus045/PDFProof) | Rust | Проверка структуры и признаков активных элементов PDF. |
| [PaperArrange](https://github.com/okosus045/PaperArrange) | Rust | Перестановка, выбор и объединение страниц PDF. |
| [SubtitleFix](https://github.com/okosus045/SubtitleFix) | Rust | Проверка и сдвиг таймингов субтитров. |
| [MailInspect](https://github.com/okosus045/MailInspect) | Rust | Локальная структура EML и метаданные вложений. |
| [LogLens](https://github.com/okosus045/LogLens) | Rust | Группировка ошибок журнала с эвристическим маскированием. |

## Время и повседневные инструменты

**Time and everyday tools**

| Project | Language | Назначение |
|---|---|---|
| [CalendarLint](https://github.com/okosus045/CalendarLint) | Rust | Проверка локальных iCalendar-событий и временных конфликтов. |
| [TimeZoneDesk](https://github.com/okosus045/TimeZoneDesk) | Rust | Перевод часовых поясов и пересечение рабочего времени. |
| [DeadlineDesk](https://github.com/okosus045/DeadlineDesk) | Rust | Расчёт календарных и рабочих дней. |
| [CronDesk](https://github.com/okosus045/CronDesk) | Rust | Вычисление будущих моментов cron без создания заданий. |
| [ReceiptDesk](https://github.com/okosus045/ReceiptDesk) | Rust | Локальные OCR-кандидаты и ручная проверка чека. |
| [QRInspect](https://github.com/okosus045/QRInspect) | Rust | Локальное декодирование и структурный анализ QR-ссылок. |
| [QRComposer](https://github.com/okosus045/QRComposer) | Rust | Локальная генерация QR для публичного текста. |

## Разработка и игры

**Development and games**

| Project | Language | Назначение |
|---|---|---|
| [BuildAnywhere](https://github.com/okosus045/BuildAnywhere) | Rust | Проверка сборок в новых путях и чистом окружении. |
| [WorldAudit](https://github.com/okosus045/WorldAudit) | C++ | Проверка структуры регионов Minecraft Java без изменений. |

## Дополнительные утилиты

**Additional utilities**

| Project | Language | Назначение |
|---|---|---|
| [BookmarkAudit](https://github.com/okosus045/BookmarkAudit) | Rust | Аудит локального HTML-экспорта закладок. |
| [BoxIndex](https://github.com/okosus045/BoxIndex) | Rust | Локальный инвентарь вещей и печатные этикетки. |
| [CertPeek](https://github.com/okosus045/CertPeek) | C++ | Проверка выбранного X.509-сертификата и срока действия. |
| [ChapterDesk](https://github.com/okosus045/ChapterDesk) | Rust | Редактор меток глав и таймкодов. |
| [ChecklistProof](https://github.com/okosus045/ChecklistProof) | Rust | Сверка ожидаемых файлов и SHA-256. |
| [DownloadProof](https://github.com/okosus045/DownloadProof) | Rust | Проверка загруженных файлов по SHA-256/512. |
| [FileSplitProof](https://github.com/okosus045/FileSplitProof) | Rust | Разбиение и восстановление файла с контролем SHA-256. |
| [FolderRecipes](https://github.com/okosus045/FolderRecipes) | Rust | Предпросмотр правил организации папки без перемещения. |
| [FrameTimeChart](https://github.com/okosus045/FrameTimeChart) | Rust | Оценка P95/1% low по CSV времени кадров. |
| [GameCrashReader](https://github.com/okosus045/GameCrashReader) | Rust | Локальная диагностика журналов Fabric. |
| [LabelSheet](https://github.com/okosus045/LabelSheet) | Rust | Печатный лист этикеток A4/Letter. |
| [PhotoDateMap](https://github.com/okosus045/PhotoDateMap) | Rust | Группировка выбранных фотографий по дате EXIF. |
| [ReadabilityLens](https://github.com/okosus045/ReadabilityLens) | Rust | Статистика читаемости текста. |
| [RecipeScaler](https://github.com/okosus045/RecipeScaler) | Rust | Масштабирование ингредиентов точными дробями. |
| [RouteView](https://github.com/okosus045/RouteView) | C++ | Сравнение локальных снимков таблицы маршрутизации. |
| [SafeBulkEdit](https://github.com/okosus045/SafeBulkEdit) | Rust | Пакетная замена текста в новых копиях. |
| [SafePaste](https://github.com/okosus045/SafePaste) | Rust | Статический анализ командного текста без выполнения. |
| [SheetDiff](https://github.com/okosus045/SheetDiff) | Rust | Сравнение CSV по уникальному ключу. |
| [SheetPivot](https://github.com/okosus045/SheetPivot) | Rust | Сводные таблицы и точная Decimal-агрегация. |
| [TableJoin](https://github.com/okosus045/TableJoin) | Rust | Объединение CSV по уникальному ключу. |
| [TextSearchDesk](https://github.com/okosus045/TextSearchDesk) | Rust | Поиск текста в явно выбранной папке. |
| [ThermalDiary](https://github.com/okosus045/ThermalDiary) | C++ | Анализ экспортированных CSV датчиков. |
| [TimecodeDesk](https://github.com/okosus045/TimecodeDesk) | Rust | Точный расчёт SMPTE, включая drop-frame. |
| [ToolShelf](https://github.com/okosus045/ToolShelf) | Rust | Локальный каталог первых 70 утилит и их хешей. |
| [USBFormatAdvisor](https://github.com/okosus045/USBFormatAdvisor) | C++ | Проверка совместимости файлового набора перед форматированием (без форматирования). |
| [UnitPad](https://github.com/okosus045/UnitPad) | Rust | Точный перевод единиц, дробная арифметика. |
| [VideoCropPlanner](https://github.com/okosus045/VideoCropPlanner) | Rust | Предпросмотр соотношений сторон на выбранном кадре. |
| [VolumeFit](https://github.com/okosus045/VolumeFit) | Rust | Расчёт упаковки прямоугольных объектов по осям. |
| [WindowRescue](https://github.com/okosus045/WindowRescue) | C++ | Диагностика расположения окон без перемещения. |
| [XMLWorkbench](https://github.com/okosus045/XMLWorkbench) | Rust | Безопасный структурный просмотр XML. |

