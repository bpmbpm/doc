## 1

Соберу обобщение, но сначала быстро проверю, что есть из родственных исследований — чтобы не тянуть из головы.
## Обобщение: VAD и SIPOC как два вида одной модели

Обе сущности описывают одну и ту же семантику: шаги, их входы и выходы, роли по краям. Разница — в том, *какие* предикаты выражены явно, а какие восстанавливаются по правилам чтения. Пример тот же: три процесса, один документ «Заявление», три состояния (заявл.Создано → заявл.Согл → заявл.Утв).

### VAD (табличная форма, канон ARIS)

| № | Предшествующий | Input | Function | Output | Position |
|---|---|---|---|---|---|
| 1 | — | Шаблон заявления | Оформление сотрудником | заявл.Создано | Сотрудник |
| 2 | 1 | заявл.Создано | Согласование руководителем | заявл.Согл | Руководитель |
| 3 | 2 | заявл.Согл | Утверждение директором | заявл.Утв | Директор |

Предикаты читаются напрямую: Input → `is input for` (является входом для), Output → `has as output` (имеет как выход), Предшествующий → `is predecessor of` (является предшественником), Position → `carries out` (выполняет).

### SIPOC (наш пример, без Кадровой службы и Дело (архив))

| Supplier | Input | Process | Output | Customer |
|---|---|---|---|---|
| — | Шаблон заявления | Оформление сотрудником | заявл.Создано | Руководитель |
| Сотрудник | заявл.Создано | Согласование руководителем | заявл.Согл | Директор |
| Руководитель | заявл.Согл | Утверждение директором | заявл.Утв | — |

Обратите внимание на пустые ячейки: условие примера не содержит ни поставщика шаблона, ни потребителя итогового состояния — и таблица честно это показывает. Это в миниатюре демонстрирует сильную сторону SIPOC: он «заточен» на фиксацию границ и неявных участников, которых автор условия забыл упомянуть. [```2```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)[```5```](https://checkroi.ru/blog/sipoc-diagramma/)

## Предикаты SIPOC: аналоги в терминах ARIS

Если кодировать позиции колонок предикатами, получаются такие пары (прямой — обратный):

| Колонка SIPOC | Прямой предикат | Перевод | Обратный предикат | Перевод | Ближайший аналог в ARIS |
|---|---|---|---|---|---|
| Supplier | :hasSupplier | имеет поставщика | :isSupplierOf | является поставщиком | Прямого нет; роль близка к Position + `carries out` |
| Input | :hasInput | имеет вход | :isInputOf | является входом для | `is input for` / `has as input` |
| Process | :hasStep | имеет шаг | :isStepOf | является шагом | Function (VAE) |
| Output | :hasOutput | имеет выход | :isOutputOf | является выходом для | `has as output` / `is output of` |
| Customer | :hasCustomer | имеет потребителя | :isCustomerOf | является потребителем | Прямого нет; роль близка к приёмнику потока |
| Порядок строк | — (нет в базовом SIPOC) | — | — | — | `is predecessor of` / `follows` |

## Отличия базового SIPOC от VAD

1. **Предикаты принадлежат процессу целиком, а не строке-шагу.** В каноническом SIPOC пять колонок описывают один процесс: входы-выходы собираются суммарно по всем 4–7 шагам, и нет привязки «какой выход породил какой шаг». В VAD-таблице Input/Output привязаны к конкретной Function. [```4```](https://elma365.com/ru/baza-znaniy/sipoc/)[```5```](https://checkroi.ru/blog/sipoc-diagramma/)
2. **Нет отношения порядка.** Последовательность шагов — не связь, а соглашение о чтении; перестановка строк меняет смысл таблицы, но в самой таблице это ничем не закреплено.
3. **Исполнитель не выделен классом.** Он либо не отражается вовсе, либо прячется в текст колонки Process («указать ответственных, исполнителей» — это уже дополнение методики, а не базовый формат). [```2```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)
4. **Идентичность объектов не фиксируется.** «заявл.Согл» в Output строки 2 и Input строки 3 — один и тот же документ по конвенции «совпадение имён», а не по явной связи.

### Но: добавляем № и Предшествующий — получаем фактически VAD

Как только к SIPOC добавлены колонки «№» и «Предшествующий» (или одна колонка «Предыдущая операция» — так в статье Semantic BPM вводится свойство `hasPrec` для случая ветвлений), исчезают все четыре отличия: шаги становятся строками с собственной семантикой, порядок становится явной связью, входы-выходы привязываются к шагам. Таблица SIPOC-с-порядком изоморфна VAD-таблице выше: то же множество триплетов, другая компоновка. Именно на этом стоит ARIS SmartDesign: одна таблица связей → схемы в EPC и VAD как разные «синтаксические обёртки» единой семантики. [```3```](https://habr.com/ru/articles/795883/)[```6```](https://habr.com/ru/articles/810851/)

## Родственные исследования того же подхода

- **bpmbpm/SemanticBPM (GitHub)** — прямое продолжение статьи: прототипы VAD-LD-svg (рисование VAD с парсингом svg → RDF), LD-editVAD, AutoVAD from RDF (генерация VAD-схемы по RDF, в том числе вариант «таблица → триплеты → схема»). [```7```](https://github.com/bpmbpm/SemanticBPM)
- **Semantic BPM. Семантика и синтаксис бизнес-процессов (Хабр)** — теоретическая рамка: одно смысловое описание процесса, представимое в SIPOC, VAD, EPC; семантическая верификация триплетов по онтологии; таблица Object types × Connection types ARIS как готовые тройки. [```3```](https://habr.com/ru/articles/795883/)
- **Kluza, Wisniewski и коллеги, «Spreadsheet-based Business Process Modeling»** — та же идея, но до BPMN: таблица со строками-задачами и колонками Order/Who/Condition превращается в модель BPMN без явного задания шлюзов (они восстанавливаются программированием в ограничениях). [```11```](https://www.annals-csis.org/Volume_8/pliks/376.pdf)[```14```](https://www.semanticscholar.org/paper/Spreadsheet-based-Business-Process-modeling-Kluza-Wisniewski/a5e5798de25e668a23484b76a27c656a1824385d)
- **«Spreadsheets as Interoperability Solution…» (MDPI Applied Sciences, 2019)** — развитие того же подхода: таблица как универсальный промежуточный формат между нотациями (BPMN, UML AD и др.), с алгоритмом CSV → граф → BPMN XML. [```12```](https://www.mdpi.com/2076-3417/9/2/345)
- **Sholiq и коллеги** — генерация BPMN из текстовых требований через ту же табличную прослойку. [```13```](https://lbeifits.wordpress.com/wp-content/uploads/2022/11/sholiqkingsaud.pdf)
- **BPMNGen (Business & Information Systems Engineering, 2025–2026)** — свежая ветка: таблица заменяется LLM — генерация BPMN прямо из описания на естественном языке, с оценкой качества против эксперта. Логика та же («неструктурированное → промежуточное представление → формальная схема»), только прослойка изменилась. [```15```](https://link.springer.com/article/10.1007/s12599-025-00983-x)

Общий комментарий: все эти работы сходятся на той же идее, что и ваш triplestore-подход — носителем семантики должно быть машиночитаемое представление (таблица или RDF), а графические нотации — синтаксическими обёртками поверх него.

## Близкие нотации того же класса (без событий, И/ИЛИ/XOR)

- **IDEF0** — функции с входами/выходами/управлением/механизмами; нет событий и ветвлений. По сути структурный аналог VAD, как и отмечают в обзорах нотаций. [```8```](https://stormbpmn.com/blog/bpm/kak-opisat-biznes-process-obzor-i-sravnenie-metodologij)
- **SIPOC / COPIS** — таблица «с высоты птичьего полёта»; COPIS — та же таблица, заполненная в обратном порядке. [```5```](https://checkroi.ru/blog/sipoc-diagramma/)
- **SIPOC-R** — SIPOC с шестой колонкой требований потребителя (CTQ). [```5```](https://checkroi.ru/blog/sipoc-diagramma/)
- **Turtle diagram (ISO 9001)** — «черепаха»: центральный процесс и вокруг Input/Output, методы, ресурсы, компетенции, показатели; построена по мотивам SIPOC, добавляет ресурсы и метрики. [```16```](https://mitti.com/topics/turtle-diagram)[```17```](https://www.concentricglobal.co/blog/sipocvturtle)
- **VSM (Value Stream Mapping), макроуровень** — цепочка создания ценности с потоками; без логики ветвлений на верхнем уровне.
- **RACI-матрица** — не нотация схемы, но тот же «позиционный» приём: роль участника кодируется положением ячейки в строке, как колонка в SIPOC.
- **VAD в Business Studio** — практическая реализация с функциями VAD, связями предшествования и автоматическим формированием списков входов-выходов (документ — выход одного процесса и вход следующего). [```10```](https://www.businessstudio.ru/help/docs/current/doku.php/ru/manual/creating_model/built_in_editor/vad_notation)

## Источники (markdown)

- [bpmbpm/SemanticBPM — GitHub](https://github.com/bpmbpm/SemanticBPM)
- [Semantic BPM. Семантика и синтаксис бизнес-процессов — Хабр](https://habr.com/ru/articles/795883/)
- [ВРМ. Смарт-инструменты «Таблица → Схема». Рестайлинг ARIS SmartDesign — Хабр](https://habr.com/ru/articles/810851/)
- [Kluza, Wisniewski — Spreadsheet-based Business Process Modeling (PDF)](https://www.annals-csis.org/Volume_8/pliks/376.pdf)
- [Spreadsheets as Interoperability Solution for Business Process Representation — MDPI](https://www.mdpi.com/2076-3417/9/2/345)
- [Automatically Generating BPMN 2.0 Process Models from Natural Language Descriptions — Springer](https://link.springer.com/article/10.1007/s12599-025-00983-x)
- [Нотация VAD — справка Business Studio](https://www.businessstudio.ru/help/docs/current/doku.php/ru/manual/creating_model/built_in_editor/vad_notation)
- [Turtle Diagram — Mitti/SafetyCulture](https://mitti.com/topics/turtle-diagram)

Если полезно, могу свести это обобщение в одну онтологию: классы Function, InformationObject, Position, Supplier, Customer и предикаты с domain/range в Turtle — чтобы SIPOC и VAD стали просто двумя SPARQL-выборками над одной базой.

## 1.1
DMAIC

если нет ветвлений
