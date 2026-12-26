# MT-Script | Scientific Publishing Tools

**Работа с формулами в научных книгах, журналах и учебниках.**

[English](https://github.com/mt-script/.github/blob/main/profile/README.md) · **Русский**

[Сайт](https://mtscript.ru) · [YouTube](https://www.youtube.com/@mt-script) · [Связаться с разработчиком](mailto:mvlad48@gmail.com)

Мы разрабатываем инструменты для Windows, которые помогают работать с математическими формулами, шрифтами и научными документами в **Microsoft Word, настольном MathType, Adobe InDesign и LaTeX**. Программы предназначены для подготовки рукописей, сохранения редактируемости формул и сокращения повторяющихся операций при вёрстке.

## Выберите инструмент для своей задачи

| Задача | Инструмент | Версия |
|---|---|---|
| Размещать, редактировать, выравнивать и пакетно обрабатывать формулы MathType в InDesign; обмениваться LaTeX/MathML и превращать подходящие простые формулы в текст. | [MT-Script](https://github.com/mt-script/MT-Script) | **1.0.0.4** |
| Преобразовать собственные формулы Word OMML в редактируемые объекты MathType с сохранением отдельной копии DOCX. | [DocxMathType](https://github.com/mt-script/DocxMathType) | **1.0.0.7** |
| Перенести рукопись LaTeX в InDesign через IDML или получить проект LaTeX из публикации IDML. | [IDMLBridge](https://github.com/mt-script/IDMLBridge) | **0.2.21.0** |
| Настроить FontInfo и кодировки Byte для MathType; подготовить совместимые копии шрифтов на основе рисунков исходных глифов. | [MathTypeFontManager](https://github.com/mt-script/MathTypeFontManager) | **1.0.0.34** |
| Восстановить редактируемые объекты MathType, если формулы в DOCX стали картинками, но пригодные математические данные сохранились. | [MTDocxRecovery](https://github.com/mt-script/MTDocxRecovery) | **1.0.0.11** |

## Руководства и скачивание

| Продукт | Руководства с иллюстрациями | Официальная страница скачивания |
|---|---|---|
| MT-Script | [Русский](https://github.com/mt-script/MT-Script/blob/main/docs/guide.ru.md) · [English](https://github.com/mt-script/MT-Script/blob/main/docs/guide.en.md) | [Полный комплект для Windows](https://mtscript.ru/mtscript/download/ru) |
| DocxMathType | [Русский](https://github.com/mt-script/DocxMathType/blob/main/docs/guide.ru.md) · [English](https://github.com/mt-script/DocxMathType/blob/main/docs/guide.en.md) | [Скачать](https://mtscript.ru/documents/item/ru/docxmathtype#docxmathtype-download) |
| IDMLBridge | [Русский](https://github.com/mt-script/IDMLBridge/blob/main/docs/guide.ru.md) · [English](https://github.com/mt-script/IDMLBridge/blob/main/docs/guide.en.md) | [Скачать](https://mtscript.ru/documents/item/ru/idmlbridge#idmlbridge-download) |
| MathTypeFontManager | [Русский](https://github.com/mt-script/MathTypeFontManager/blob/main/docs/guide.ru.md) · [English](https://github.com/mt-script/MathTypeFontManager/blob/main/docs/guide.en.md) | [Скачать](https://mtscript.ru/documents/item/ru/mathtypefontmanager#mathtypefontmanager-download) |
| MTDocxRecovery | [Русский](https://github.com/mt-script/MTDocxRecovery/blob/main/docs/guide.ru.md) · [English](https://github.com/mt-script/MTDocxRecovery/blob/main/docs/guide.en.md) | [Скачать](https://mtscript.ru/documents/item/ru/mtdocxrecovery#mtdocxrecovery-download) |

В репозиториях размещены **документация и снимки интерфейса**. Репозиторий MT-Script также содержит опубликованные исходные тексты скриптов ExtendScript. Исполняемые файлы и исходники закрытых приложений здесь не хранятся. **Команда GitHub «Code → Download ZIP» скачивает материалы репозитория; полный рабочий комплект программы нужно получать с сайта.**

## Несколько типовых сценариев

- **Формулы Word → InDesign:** преобразуйте OMML через DocxMathType, проверьте результат в Word, затем используйте MT-Script для работы с формулами в InDesign.
- **Формулы превратились в картинки:** попробуйте MTDocxRecovery, если сохранились данные MTEF, MathML или LaTeX. Программа не распознаёт формулы по пикселям и не выполняет OCR.
- **LaTeX ↔ InDesign:** используйте IDMLBridge с необходимыми файлами проекта и шаблоном IDML для направления LaTeX → IDML. Проверьте результат преобразования, вёрстку и формулы.
- **Кириллица или другие национальные символы в MathType отображаются неправильно:** проверьте шрифт и его соответствия в MathTypeFontManager. Для создания совместимого шрифта исходник должен содержать нужные глифы. В руководстве описан режим Byte; поддержка кодировки Word ещё разрабатывается.

## Доступность и лицензирование

**DocxMathType, IDMLBridge и MTDocxRecovery можно скачивать и использовать бесплатно.** Для MT-Script нужна собственная лицензия. В MathTypeFontManager просмотр, диагностика и ручная настройка доступны без лицензии MT-Script; создание нового семейства OTF + ENC требует действующей лицензии MT-Script. Подробности приведены в руководствах и [актуальных условиях MT-Script](https://mtscript.ru/mtscript/buy/ru).

Требования к установленным программам зависят от выбранной операции. Лицензии MathType, Microsoft Word, Adobe InDesign и права на исходные шрифты в комплект не входят. Лицензия open source репозиториям не назначена; сведения о публикации приведены в `NOTICE.md` каждого продукта.

## Поддержка и демонстрации

Посетите [mtscript.ru](https://mtscript.ru), откройте [канал MT-Script](https://www.youtube.com/@mt-script) или напишите на [mvlad48@gmail.com](mailto:mvlad48@gmail.com). Для сообщения об ошибке укажите версию инструмента, версии используемых программ, точный текст сообщения и небольшой воспроизводимый пример. Вопросы о лицензии и активации направляйте разработчику лично.

Это независимые продукты, дополняющие MathType и Adobe InDesign. Они не аффилированы с Adobe или Maths for More S.L. (WIRIS), не спонсируются и не одобрены этими компаниями. MathType — зарегистрированный товарный знак Maths for More S.L.; Adobe и InDesign — товарные знаки или зарегистрированные товарные знаки Adobe. Остальные названия и товарные знаки принадлежат соответствующим правообладателям.
