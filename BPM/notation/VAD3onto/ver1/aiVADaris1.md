## aris VAD
- https://alice.yandex.ru/?share=97bb71b4-e3b6-abee-e4ac-543d856c17ab
- ARIS VAD https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1 
- VAD и SIPOC как два вида одной модели https://github.com/bpmbpm/doc/blob/main/BPM/notation/comparison/DFD/ver1b.md

also:
- https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/aiVAD/ver1c.md
- dia [VAD comparison/DFD/ver1a](https://github.com/bpmbpm/doc/blob/main/BPM/notation/comparison/DFD/ver1a.md#vad-%D1%81%D0%BB%D0%B5%D0%B2%D0%B0-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BE)

## 1 in
вопрос в духе таблиц «типы объектов × типы связей» из Method Manual — проверю по источникам, чтобы не переврать номера и списки.  
Уточню по первоисточникам — таблица допустимых типов объектов для связи 49 нужна точная.  
Метод Reference — тот источник, где таблица Connection types целиком. Проверю его копию на GitHub.  
Важная оговорка сразу: полный перечень допустимых пар «тип объекта × тип связи» живёт в ARIS Method Reference (том 2, ~5000 страниц, пп. 3.2.x), а не в Method Manual. Прямую копию этого PDF по открытым ссылкам мне вытащить не удалось (Software AG свои ссылки переставляла, архивируемые копии обрезаны), поэтому ниже — перечень по методологии ARIS (Method Manual, русский перевод методов ARIS 4.1, материалы ARIS Community), где спорные места я помечаю. Формат строки, как вы и задали: **класс (субъект) — прямой предикат — обратный предикат — класс (объект)**.

## Строка таблицы, о которой идёт речь

```
Function (22) (OT_FUNC) — has as input (49) — is input of — XX
Функция (22)            — имеет как вход     — является входом у — XX
```

Числа в скобках — внутренние идентификаторы ARIS: 22 — тип объекта Function (OT_FUNC), 49 — тип связи (аналогично 43 — activates, как в разборе «Семантика и синтаксис» [habr, Semantic BPM](https://habr.com/ru/articles/795883/)). ARIS хранит оба направления как отдельные типы связей: со стороны объекта существует парная строка «XX — is input for — Function» — поэтому в онтологии это одна инверсивная пара предикатов.

## Перечень XX — что может быть входом функции

| Класс (ARIS) | Перевод | Обратный предикат | Характеристика |
|---|---|---|---|
| Cluster | Кластер (данных) | is input of / является входом у | Группировка атрибутов — «бизнес-объект» в логическом смысле: «Данные заказа», «Мастер-данные клиента». Вход данных без привязки к носителю. Именно так в классических примерах ARIS: функция «Обработать заказ» имеет входом кластер «Данные заказа» [Инструментарий ARIS (Весть-МетаТехнология)](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf) |
| Information carrier | Носитель информации | is input of | Форма доставки данных: документ, список, квитанция, e-mail, база данных, файл, телефон. Показывает, *на чём* лежит информация; в связке «кластер слева, документ рядом» — штатный приём eEPC [pvsm: eEPC](https://www.pvsm.ru/biznes-processy/26573) |
| Entity type | Тип сущности | is input of | Элемент модели данных eERM (структура БД). Используется, когда важна структура данных, а не форма документа |
| Product/service | Продукт/услуга | is input of | Материальный или нематериальный результат предшествующего шага. Method Manual прямо описывает: продукт/услуга, порождённая функцией, используется «в сочетании с человеческими и техническими ресурсами как вход для последующих процедур» [Method Manual, docs.aris.com](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf) |
| Material type | Тип материала | is input of | В моделях материальных потоков (eEPC с потоком материалов, диаграмма материалов). ARIS Community: тип материала связывается с функцией «входящим» соединением — определяется, какой материал функция требует как вход [ARIS Community: EPC Model Type](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect) |
| Technical term | Технический термин | is input of | Термин предметной области из модели технических терминов; Method Manual: они применяются «в цепочках процессов для отображения входных/выходных данных функции» [Method Manual](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf) |
| Knowledge object | Объект знаний | is input of | Единица знаний из моделей управления знаниями (раздел 7 Method Manual); вход в функции обработки знаний |
| Information object | Информационный объект | is input of | Обобщённый класс для документооборота в VAD — тот, что мы использовали в примере «Заявление» (заявл.Создано/Согл/Утв) [Semantic BPM. VAD — Хабр](https://habr.com/ru/articles/828266/) |

## Чего в списке нет — и это важно для вашей онтологии

- **Event (18, OT_EVT)** — не может быть XX для «has as input». Событие связано с функцией парой activates / is activated by (43). Это та самая граница словарей, о которой мы говорили: событие — изменение состояния, а не данные-вход.
- **Organizational unit, Position, Person type, Role** — не входы, а исполнители: carries out / is carried out by. В ARIS их связей с функцией несколько (carries out, accepts, contributes to), что для VAD избыточно, как верно отмечено в разборе VAD-онтологии [Хабр, 828266](https://habr.com/ru/articles/828266/).
- **Application system type** — не вход, а поддержка: supports / is supported by.

## Ограничения по точности

Состав XX зависит от **типа модели** и **метод-фильтра**: для VAD (п. 3.2.128 Method Reference) базовый набор — Information object/Information carrier, Cluster, Product/service; расширенные (Material type, Knowledge object, Technical term, Entity type) появляются в FAD — «диаграмме описания функций (вход/выход)» и родственных моделях. Точную построчную таблицу для вашей версии я верифицировать по внешним источникам не смогла — предлагаю проверить в вашей копии Method Reference (раздел 3.2, таблица Value-added chain diagram) за 5 минут, это и есть первоисточник для домен/range ваших триплетов.

Для Turtle-онтологии это даёт такую декларацию:

```turtle
:hasAsInput a owl:ObjectProperty ;
    rdfs:domain :Function ;
    rdfs:range [
        owl:unionOf (
            :Cluster :InformationCarrier :InformationObject
            :EntityType :ProductService :MaterialType
            :TechnicalTerm :KnowledgeObject ) ] ;
    owl:inverseOf :isInputOf .
```

Если пришлёте фрагмент таблицы из вашей версии Method Reference (скриншот или текст строки), я сверю перечень и поправлю domain/range точно.

## 2 out
Есть и общее, и отличия. Сразу оговорка: полную таблицу «тип объекта × тип связи» даёт только ARIS Method Reference, а по открытым источникам я вижу картину по Method Manual и материалам ARIS Community — спорные места помечаю.

## Тот же формат строки, но связь другая

```
Function (22) (OT_FUNC) — has output of (839) — is output of — XX
Функция (22)            — имеет как выход     — является выходом у — XX
```

Сначала заметка по идентификатору: у входа и выхода **разные типы связи с разными номерами**. По данным ARIS Community, «has output of / is output of» — это CT_HAS_OUTPUT_OF, идентификатор **839** [ARIS Community: Input/output Relationships](https://ariscommunity.com/users/terry-bunes/2019-09-11-inputoutput-relationships). Так что «has as output (49)» — вероятно, опечатка: 49 вы указали для входа, а выход живёт под своим номером. В онтологии это всё равно одна инверсивная пара, но два разных предиката.

## Перечень XX для has output of

| Класс (ARIS) | Перевод | Обратный предикат | Характеристика |
|---|---|---|---|
| Cluster / Data model | Кластер (данных) / модель данных | is output of | Бизнес-объект, порождённый функцией: «Данные заказа». В классическом примере Method Manual функция «Обработать заказ» создаёт выходом именно кластер [Method Manual 10.0 SR6](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf) |
| Information carrier | Носитель информации | is output of | Форма доставки: документ, список, файл. Выход-носитель, если важен не смысл, а носитель |
| Entity type | Тип сущности | is output of | Элемент модели данных eERM; выход на уровне структуры БД |
| Product/service | Продукт/услуга | is output of | **Ключевое отличие от входного списка.** Method Manual: «Выполнение функции "Принять заказ клиента" породило продукт/услугу, которая используется — в сочетании с человеческими и техническими ресурсами — как вход для последующих процедур». Продукт/услуга — это прежде всего *результат* функции, а Method Manual прямо связывает состояния окружения объектов именно с продуктами/услугами [Method Manual, docs.aris.com](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf) |
| Material type | Тип материала | is output of | Выход материального потока (диаграммы материалов); по умолчанию материал чаще вход, но выход тоже допустим |
| Technical term | Технический термин | is output of | Термин предметной области; в цепочках процессов отображает и входные, и выходные данные функции |
| Knowledge object | Объект знаний | is output of | Порождённая единица знаний (модели управления знаниями) |
| ERM attribute | Атрибут ERM | is output of | **Второе отличие.** В контексте симуляции связь «has output of» соединяет функцию с атрибутом ERM и оператором присваивания (:=, +, −, ×): функция устанавливает значение атрибута, которым «токен» несётся по процессу [ARIS Community: Input/output Relationships](https://ariscommunity.com/users/terry-bunes/2019-09-11-inputoutput-relationships) |

## Чем выход отличается от входа

1. **Product/service — «выходной» класс по определению.** В ARIS продукт/услуга — то, что функция *создаёт*; на входе он встречается реже (как передаваемая промежуточная услуга). Вход же семантически тяготеет к Cluster/Information carrier.
2. **ERM attribute на стороне выхода.** Со входа функция атрибут читает, на выход — присваивает (оператор в атрибуте связи). На стороне входа атрибут ERM работает через условия проверки, а не через «has input» с оператором.
3. **Симуляционный контекст.** Для выхода определена ещё связь «produces» к Capacity resource (количество через атрибут Quantity) — про потребление/производство ресурсов, отдельно от потока данных [ARIS Community](https://ariscommunity.com/users/terry-bunes/2019-09-11-inputoutput-relationships).
4. **Event по-прежнему запрещён.** Состояние-результат («Order confirmed») в ARIS описывается не связью «has output of», а через события (activates/leads to) или через продукт/услугу как носитель состояния. Это та же граница словарей, что мы обсуждали для входа.

Для Turtle это даёт симметричное расширение вашего domain/range:

```turtle
:hasAsOutput a owl:ObjectProperty ;
    rdfs:domain :Function ;
    rdfs:range [
        owl:unionOf (
            :Cluster :InformationCarrier :InformationObject
            :EntityType :ProductService :MaterialType
            :TechnicalTerm :KnowledgeObject :ERMAttribute ) ] ;
    owl:inverseOf :isOutputOf .
```

Если хотите, сверю обе строки (input и output) по вашей копии Method Reference — пришлите фрагмент таблицы, и я сведу перечень к точному составу для вашего фильтра.

## 3

Дай комментарии по:
- Product/Service is consumed by (consumes) Function
- Product/Service is produced by (обратный предикат produces) Function

---

Вы затронули пару, которая стоит к «has as input / has output of» ближе всего по смыслу, но семантически — это другая связь с другим назначением. Разложу по слоям.

## Строки в вашем формате

| Субъект | Прямой предикат | Перевод | Обратный предикат | Перевод | Объект |
|---|---|---|---|---|---|
| Product/service | is consumed by | потребляется | consumes | потребляет | Function |
| Product/service | is produced by | производится | produces | производит | Function |

Заметьте асимметрию направлений, которую вы сами и отметили: в паре «is consumed by / consumes» активная форма стоит у Function (функция потребляет продукт), в паре «is produced by / produces» — тоже у Function (функция производит продукт). Со стороны субъекта Product/service обе связи пассивные. В учебнике по ARIS это видно прямо: у объекта Product/Service типы связей — «is consumed by (исходящие) или produces (входящие)» [Руководство лр ARIS](https://bpm.ucoz.ru/_ld/0/65_Aris.pdf). Идентификаторы CT у этой пары я по открытым источникам не верифицировала — их надёжно достать только из Method Reference.

## Главное отличие от is input for / has output of

Эти две пары описывают **разные потоки**:

- **is input for / has as output** — поток *данных/информации*: что функция читает и что порождает как информацию (Cluster, Information carrier, Information object и т. д. — тот список XX, что мы разобрали).
- **is consumed by / produces** — поток *ресурса*: продукт/услуга как расходуемая или накапливаемая сущность. На связи живёт атрибут **Quantity** — сколько единиц передаётся, — а у самого объекта Product/Service есть атрибуты ёмкости: minimum capacity, maximum capacity, startup capacity и current capacity, которая при симуляции уменьшается при «consumes» и растёт при «produces» [Руководство лр ARIS](https://bpm.ucoz.ru/_ld/0/65_Aris.pdf). Когда ёмкость падает ниже минимума, управление передаётся на начальное событие — это уже логика моделирования ресурсов, а не документооборота.

Проще всего так: **input/output отвечает на вопрос «какая информация обрабатывается», consumes/produces — «что физически расходуется и что производится, в каком количестве»**. Функция «Комплектовать заказ» имеет входом данные остатков (is input for) и одновременно потребляет товар как продукт (is consumed by, Quantity = 1 шт.). Это два независимых утверждения об одном шаге.

## Связь с состояниями из Method Manual

Здесь интересно пересечение с тем, что мы уже цитировали. Method Manual говорит: «состояния, существующие в окружении объектов, например, в рамках заказа клиента, представлены продуктами/услугами» и «выполнение функции "Принять заказ клиента" породило продукт/услугу, которая используется — в сочетании с человеческими и техническими ресурсами — как вход для последующих процедур» [Method Manual, docs.aris.com](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf).

Отсюда важный методологический вывод для вашей онтологии: **заявл.Создано / заявл.Согл / заявл.Утв можно моделировать двумя способами**, и ARIS легализует оба:

1. **Как Information object** (наш выбор в VAD) — тогда работают предикаты `is input for` / `has as output`, и в таблице связей они сидят в строках Input/Output.
2. **Как Product/service-состояния** (канон Product/Service view) — тогда цепочка читается через `produces` / `is consumed by`: «Оформление сотрудником» produces заявл.Создано, «Согласование руководителем» consumes заявл.Создано и produces заявл.Согл, и т. д.

Вариант 2 ближе к экономической природе документа («потребили согласованное заявление — произвели утверждённое»), вариант 1 — к документообороту. В ARIS оба сосуществуют, потому что Product/Service view — отдельная из пяти проекций ARIS-архитектуры [ARIS: Architecture and Reference Models](https://www.researchgate.net/publication/221585916_ARIS_Architecture_and_Reference_Models_for_Business_Process_Management). Смешивать их в одной модели не стоит — иначе одно и то же «заявл.Согл» окажется в двух классах с разными предикатами без правила, какое когда применять.

## Где живут consumes/produces и где их нет

- Это связи **диаграммы обмена продуктами/услугами** (Product/Service exchange diagram, п. 4.5.1 Method Manual) и симуляционных моделей — та же ветка, где General resource соединяется с функцией через produces с атрибутом Quantity [Руководство лр ARIS](https://bpm.ucoz.ru/_ld/0/65_Aris.pdf).
- В **VAD их нет**: канон Value-added chain diagram (п. 3.2.128 Method Reference) использует is predecessor of / is input for / has as output / carries out. Если в вашей онтологии VAD — отдельный класс модели, то consumes/produces в его grammar не входят, как и Event.

## Следствие для Turtle-онтологии

Предикаты объявляются так же, как для input/output:

```turtle
:isConsumedBy a owl:ObjectProperty ;
    rdfs:domain :ProductService ;
    rdfs:range :Function ;
    owl:inverseOf :consumes .

:isProducedBy a owl:ObjectProperty ;
    rdfs:domain :ProductService ;
    rdfs:range :Function ;
    owl:inverseOf :produces .
```

А вот атрибут Quantity на связи — это то место, где чистый RDF спотыкается: у триплета нельзя «повесить» число. Нужна реификация — промежуточный узел:

```turtle
:c1 a :Consumption ;
    :product :Заявл_Согл ;
    :function :Утверждение_директором ;
    :quantity 1 .
```

Либо, если количество всегда 1 и вас не интересует симуляция, можно обойтись без Quantity и считать consumes/produces простыми объектными свойствами — для документных процессов типа вашего заявления это обычно и делают.

Итоговое правило словаря, в свете всего разбора: **данные — через input/output, ресурсы и состояния с количеством — через consumes/produces, события — через activates/leads to, исполнители — через carries out**. Четыре несмешиваемые пары, у каждой свой класс на другом конце.

Если хотите, покажу наш пример «Согласование заявления» целиком во втором прочтении — с заявл.* как Product/service-состояниями через produces/consumes, чтобы оба варианта онтологии лежали рядом и можно было выбрать.

## 4
 Продукт - это вроде как выход, почему он на входе:
- Product/Service is consumed by (consumes) Function
- Product/Service is input for (has as input) Function

---

Интуиция «продукт = выход» верна ровно наполовину, и в этом вся хитрость. Разложим.

## Продукт живёт между функциями, а не при одной

Product/service — не «выход вообще», а **передаваемая ценность**: то, что одна функция создаёт (produces), а следующая — использует (consumes). Цепочка производства построена именно из этих передач. Method Manual формулирует это прямо: «выполнение функции "Принять заказ клиента" породило продукт/услугу, которая используется — в сочетании с человеческими и техническими ресурсами — как вход для последующих процедур» [Method Manual](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf). То есть у одного и того же объекта две роли: выход у производителя, вход у потребителя. Направление взгляда решает, какой предикат читать.

## «Input» и «consumes» — не синонимы, а разные потоки

Здесь и корень путаницы. В ARIS обе связи существуют одновременно и описывают **разное**:

| | is input for (has as input) | is consumed by (consumes) |
|---|---|---|
| Что течёт | Данные, информация о продукте | Сам продукт как ресурс |
| Что происходит | Функция **читает** — исходный объект цел и остаётся | Функция **расходует** — исходный объект преобразуется/исчезает, вместо него возникает новый |
| Тип объекта | Cluster, Information carrier, Information object… | Product/service |
| Атрибут | Нет (информацию не «меряют в штуках») | Quantity (сколько единиц) |
| Метафора | Спецификация, по которой пекут | Мука, которую тратят |

Пекарный пример: у функции «Выпечь хлеб» входом `has as input` будет *рецепт* (данные — прочли и оставили на месте), а `consumes` — *мука* (потратили, она больше не существует как мука). Бумажное заявление ложится ровно так же: руководитель не «читает» заявл.Создано и не отдаёт его назад — он его **израсходовал**, преобразовав в заявл.Согл. Существующее состояние документа уничтожается, рождается новое. Это и есть consumption.

## Итоговая картина для нашего примера

```
:Сотрудник_function    :produces    :заявл_Создано .
:заявл_Создано         :isConsumedBy :Согласование .
:Согласование          :produces    :заявл_Согл .
:заявл_Согл            :isConsumedBy :Утверждение .
:Утверждение           :produces    :заявл_Утв .
```

Каждое состояние документа — Produced у предыдущей функции и Consumed у следующей. Никакого противоречия: «вход» здесь — не противоположность «выхода», а его продолжение у следующего шага.

## Почему это различие не мелочь

1. **Симуляция.** ARIS именно на consumes/produces считает ёмкости: current capacity падает при потреблении, растёт при производстве, и когда ёмкость ниже минимума, управление возвращается на начальное событие [Руководство ARIS](https://bpm.ucoz.ru/_ld/0/65_Aris.pdf). Информация через is input for в этих расчётах не участвует — её не «расходуют».
2. **Идентичность объекта.** При is input for объект на входе и объект-носитель информации — одна и та же сущность, она просто прочитана. При consumes объект-вход и объект-выход — **разные** состояния (заявл.Согл ≠ заявл.Утв). Для вашей онтологии это значит: модель consumes/produces честно выражает смену состояний документа, а is input for — нет.
3. **Не путать с составным «входом-данными о продукте».** Если функция работает *со сведениями* о товаре (проверяет остатки по БД), это is input for с Cluster/Information carrier. Если она *тратит* сам товар — consumes с Product/service. Одновременность обеих связей у одной функции — норма, как в примере с комплектацией заказа.

### input vs consumes
вход vs потребляет  
Короткий ответ на «почему продукт на входе»: потому что «вход» — это позиция в потоке, а не тип сущности. Продукт стоит на выходе у того, кто его произвёл, и на входе у того, кто его израсходовал; а «input» и «consumes» различаются не направлением, а тем, что поток с данными неуничтожим, а поток с ресурсом — нет.

Если хотите, могу свести все четыре пары (input/output, consumes/produces, activates/leads to, carries out) в одну итоговую таблицу словаря ARIS-типов — она закроет весь разбор.

## 4
Собираю весь разбор в один словарь.

## Итоговая таблица словаря ARIS-типов

Формат строки, как договаривались: **класс (субъект) — прямой предикат — обратный предикат — класс (объект)**.

| Субъект | Прямой предикат | Перевод | Обратный предикат | Перевод | Объект |
|---|---|---|---|---|---|
| Function | is predecessor of | является предшественником | follows | следует за | Function |
| Information object | is input for | является входом для | has as input | имеет как вход | Function |
| Function | has output of | имеет как выход | is output of | является выходом у | Information object |
| Product/service | is consumed by | потребляется | consumes | потребляет | Function |
| Function | produces | производит | is produced by | производится | Product/service |
| Event | activates | активирует | is activated by | активируется | Function |
| Function | leads to | ведёт к | is triggered by | инициируется | Event |
| Position / Organizational unit | carries out | выполняет | is carried out by | выполняется | Function |

## Характеристика каждой пары

| Пара | Поток | Что происходит | Атрибут связи | Классы-партнёры | Где встречается |
|---|---|---|---|---|---|
| is predecessor of / follows | Последовательность | Задаёт порядок функций в цепочке | Нет | Function | VAD (основа диаграммы) |
| is input for / has as input | Данные | Функция **читает**: объект цел и остаётся на месте | Нет | Information object, Cluster, Information carrier, Entity type, Technical term, Knowledge object | VAD, eEPC, FAD |
| has output of / is output of | Данные | Функция **порождает** информацию | Нет (в симуляции — оператор присваивания с ERM attribute) | То же + ERM attribute | VAD, eEPC, FAD |
| is consumed by / consumes | Ресурс | Функция **расходует**: исходное состояние преобразуется/исчезает | Quantity (сколько единиц); current capacity у объекта падает | Product/service | Product/Service exchange diagram, симуляция |
| produces / is produced by | Ресурс | Функция **создаёт** новое состояние | Quantity; current capacity растёт | Product/service | Product/Service exchange diagram, симуляция |
| activates / is activated by | Управление (событие → функция) | Событие запускает функцию | Нет | Event | eEPC |
| leads to / is triggered by | Управление (функция → событие) | Выполнение функции порождает событие | Нет | Event | eEPC |
| carries out / is carried out by | Исполнение | Кто выполняет функцию | Нет | Position, Organizational unit (также Person type, Role) | VAD (нижний ряд), eEPC, FAD |

## Правило несмешиваемости

Четыре пары описывают четыре несмешиваемых потока — это правило словаря, которое закрывает весь разбор:

1. **Данные** — через input/output: информация неуничтожима, её читают и порождают.
2. **Ресурс** — через consumes/produces: состояние расходуется и создаётся, есть количество.
3. **События** — через activates/leads to: изменение состояния, а не данные и не ресурс.
4. **Исполнители** — через carries out: роли, не потоки.

Одна функция в общей модели может одновременно иметь все виды связей: читать данные, расходовать продукт, порождать событие — и выполняться должностью. Ошибка — подменять один поток другим: «заявл.Согл» как Event (это не событие, а состояние документа — Information object или Product/service), «мука» как is input for (это ресурс — consumes), руководитель как поток данных (это исполнитель — carries out).

## Наш пример во всех четырёх прочтениях

Триплеты «Согласования заявления» — по одной паре на строку:

```
# Последовательность (VAD)
:Оформление_сотрудником  :isPredecessorOf :Согласование_руководителем .
:Согласование_руководителем :isPredecessorOf :Утверждение_директором .

# Данные (VAD)
:заявл_Создано :isInputFor :Согласование_руководителем .
:Согласование_руководителем :hasOutputOf :заявл_Согл .
:заявл_Согл   :isInputFor :Утверждение_директором .
:Утверждение_директором :hasOutputOf :заявл_Утв .

# Ресурс/состояния (Product/Service view — второе прочтение того же документа)
:Оформление_сотрудником :produces    :заявл_Создано .
:заявл_Создано          :isConsumedBy :Согласование_руководителем .
:Согласование_руководителем :produces :заявл_Согл .
:заявл_Согл             :isConsumedBy :Утверждение_директором .
:Утверждение_директором :produces    :заявл_Утв .

# События (eEPC — третье прочтение)
:заявл_Создано_зафиксировано :activates :Согласование_руководителем .
:Согласование_руководителем :leadsTo :заявл_Согл_зафиксировано .
:заявл_Согл_зафиксировано   :activates :Утверждение_директором .

# Исполнители (везде)
:Сотрудник    :carriesOut :Оформление_сотрудником .
:Руководитель :carriesOut :Согласование_руководителем .
:Директор     :carriesOut :Утверждение_директором .
```

Обратите внимание: строки «Данные» и «Ресурс» — два легальных прочтения **одного и того же** заявл.*. Выбираете одно per модель: в VAD — Information object с input/output, в Product/Service view — Product/service с consumes/produces. Строка «События» живёт только в eEPC: там документ превращается в события «состояние зафиксировано», и пары меняются — это та самая граница словарей из начала разбора.

## Turtle-скелет всего словаря

```turtle
# Поток последовательности
:isPredecessorOf owl:inverseOf :follows .          # Function ↔ Function

# Поток данных
:isInputFor  owl:inverseOf :hasAsInput .           # IO ↔ Function
:hasOutputOf owl:inverseOf :isOutputOf .           # Function ↔ IO

# Поток ресурса
:isConsumedBy owl:inverseOf :consumes .            # Product/Service ↔ Function
:isProducedBy owl:inverseOf :produces .            # Function ↔ Product/Service

# Поток событий
:activates owl:inverseOf :isActivatedBy .          # Event ↔ Function
:leadsTo   owl:inverseOf :isTriggeredBy .          # Function ↔ Event

# Исполнение
:carriesOut owl:inverseOf :isCarriedOutBy .        # Position/OU ↔ Function
```

Этого словаря достаточно, чтобы SIPOC и VAD были выборками над одной онтологией, eEPC — расширением с Event, а Product/Service view — альтернативным прочтением документных состояний. Если двинетесь к верификации по Method Reference — пришлите фрагмент таблицы типов связей вашей версии, и я сверю идентификаторы CT для всех восьми предикатов.

## 5
Аксиомы:
- MI-Object is input for (has as input) Function
- MI-Object is output of (has as output) Function
- Role carries out (is carried out by) Function
- Function is predecessor of (follows) Function

Где «MI-Object» = material or informational object (материальный или информационный объект) – как обобщение Продукт/услуга, Кластер (данных), Объект знаний, Информационный объект и других элементов, которые могут быть одновременно на Входе и Выходе функции, т.е. быть аргументом и значением функции. 

---

Обобщение удачное, и вот почему: оно чинит ровно ту асимметрию, которая мешала сопоставлению с SIPOC. У канонического ARIS вход-данные (Cluster, Information object) и вход-ресурс (Product/service) живут в разных классах, а SIPOC этого различия не делает — в его Input колонке лежит и сырьё, и сведения. Ваш MI-Object делает словарь и SIPOC-семантику совпадающими по охвату. И формула «аргумент и значение функции» — математически чистая: `isInputFor` и `isOutputOf` теперь симметричны относительно одного класса, как у настоящей функции f: MI → MI.

Что добавил бы я.

## 1. Сохранить след различия «данные vs ресурс» как метку, а не предикат

Склеивая классы, вы теряете различие между «прочитал и оставил целым» (is input for) и «израсходовал» (is consumed by). Для SIPOC это неважно, но для эволюции онтологии — потеря. Дешёвое решение: не заводить пару consumes/produces, а повесить на MI-Object булев признак:

```turtle
:MIObject a owl:Class .
:заявл_Создано a :MIObject ; :consumable false .
:Комплект_заказа a :MIObject ; :consumable true .
```

Позже, если появится симуляция или материальные потоки, признак поднимет пару consumes/produces без переименования всего словаря. Заявл.* при этом корректно остаются разными MI-Object'ами: заявл.Согл ≠ заявл.Утв, тождество состояний не разрушается.

## 2. Двух пар не хватает для полного покрытия колонок SIPOC

С вашими четырьмя парами закрываются Process, Input, Output и порядок шагов. Но Supplier и Customer остаются без предикатов: SIPOC-поставщик может вообще не выполнять никаких функций (внешняя организация), и сводить его к `carries out` нельзя. Предлагаю добрать пару:

| Субъект | Прямой предикат | Перевод | Обратный предикат | Перевод | Объект |
|---|---|---|---|---|---|
| Supplier (Role/OU/внешний) | supplies | поставляет | is supplied by | поставляется | MI-Object |
| Customer (Role/OU/внешний) | receives | получает | is received by | получен от/кем | MI-Object |

Это не канонические CT из Method Reference — ваше расширение, и так честно и назвать. Зато колонки SIPOC ложатся целиком: Supplier — это субъект `supplies` для входов строки, Customer — субъект `receives` для выходов. Заметьте симметрию с вашим «предшествующий»-приёмом: связь Supplier→Input восстанавливается из таблицы позиционно, но фиксируется явно тем же способом, что и порядок.

Важный побочный эффект: `supplies`/`receives` вносят идентичность объектов, которой у SIPOC не было. «Руководитель supplies заявл.Согл» + «Директор receives заявл.Согл» — это уже утверждённая связность «один документ», а не совпадение имён.

## 3. Ввести иерархию классов, а не плоский MI-Object

Чтобы не потерять ARIS-верифицируемость (то, что метод-фильтр делает запрещёнными неправильные пары), сделайте MI-Object суперклассом:

```turtle
:MIObject a owl:Class .
:InformationObject  rdfs:subClassOf :MIObject .
:Cluster            rdfs:subClassOf :MIObject .
:InformationCarrier rdfs:subClassOf :MIObject .
:ProductService     rdfs:subClassOf :MIObject .
:KnowledgeObject    rdfs:subClassOf :MIObject .
:MaterialType       rdfs:subClassOf :MIObject .

:isInputFor  owl:inverseOf :hasAsInput ;
             rdfs:domain :MIObject ; rdfs:range :Function .
:isOutputOf  owl:inverseOf :hasAsOutput ;
             rdfs:domain :MIObject ; rdfs:range :Function .
```

Тогда SIPOC-выборка работает по суперклассу (SPARQL с `rdfs:subClassOf*`), а проверка корректности конкретных экземпляров — по подклассам. Если однажды понадобится отличить документ от материала в запросе — это уже будет, а не придётся перестраивать.

## 4. Две мелочи по терминологии и границе словаря

- Имя MI-Object оправдано, но у него есть почти-двойник в литературе — **business object / business entity**. Если планируете публиковать онтологию, стоит одним комментарием зафиксировать соответствие: MI-Object ≈ business object (у Шеера обе группы — «объекты» в данных и продуктовом видах архитектуры).
- Граница с eEPC сохраняется: Event по-прежнему не является MI-Object, потому что событие не бывает ни аргументом, ни значением функции — оно её запускает (`activates`). Ваш отбор это уже подразумевает, просто зафиксируйте явно: заявл.Согл — MI-Object, «заявление согласовано» — Event, и это разные узлы.

## Итоговый словарь сопоставления SIPOC ↔ VAD

| SIPOC-колонка | Предикат | Субъект → Объект |
|---|---|---|
| Process | (класс Function) | строка → Function |
| № / Предшествующий | is predecessor of | Function → Function |
| Input | is input for | MI-Object → Function |
| Output | is output of | MI-Object → Function |
| Supplier | supplies | Supplier → MI-Object |
| Customer | receives | Customer ← MI-Object |
| (нет аналога в SIPOC) | carries out | Role → Function |

Последняя строка — напоминание: VAD несёт на одну пару больше, чем SIPOC; Position в базовом SIPOC не живёт. Так что ваша выгрузка «SIPOC → онтология → VAD» будет полной, а обратная («VAD → SIPOC») — с потерей исполнителей, если не добавить им колонку (SIPOC-R-стиль).

Собрать всё это в один Turtle-файл с SIPOC- и VAD-выборками (два SPARQL-запроса над одной базой)?

## 6
собери таблицу с указанными четырьмя аксиомами.   
В шапке таблицы укажи Source object type (subject) | Relationship type (active) | Relationship type (passive) | Target object type (RDF-object) | Comment
В поле Comment дай краткий комментарий к аксиоме.  

---

## Словарь: четыре аксиомы

| Source object type (subject) | Relationship type (active) | Relationship type (passive) | Target object type (RDF-object) | Comment |
|---|---|---|---|---|
| MI-Object | is input for | has as input | Function | Вход функции: MI-Object как аргумент. Данные читаются, объект остаётся цел; материал — расходуется (признак `consumable true`) |
| MI-Object | is output of | has as output | Function | Выход функции: MI-Object как значение. Порождается функцией; может совпадать с входом следующей (цепочка «аргумент → значение») |
| Role | carries out | is carried out by | Function | Исполнитель: должность/роль выполняет функцию. В SIPOC аналога нет — пары carry out нет в колонках; теряется при обратной трансляции VAD → SIPOC |
| Function | is predecessor of | follows | Function | Порядок шагов: явная связь, а не позиция строки. То, чего нет в базовом SIPOC и что появляется при добавлении колонок № / Предшествующий |

## Наш пример — напомню словами

Три процесса, один документ «Заявление», три его состояния. Сотрудник оформляет заявление по шаблону и подписывает — возникает **заявл.Создано**. Руководитель согласует: принимает заявл.Создано, производит **заявл.Согл**. Директор утверждает: принимает заявл.Согл, производит **заявл.Утв**. На этом документная цепочка завершена.

## Пример в табличной форме той же структуры

| Source object type (subject) | Relationship type (active) | Relationship type (passive) | Target object type (RDF-object) | Comment |
|---|---|---|---|---|
| Шаблон заявления | is input for | has as input | Оформление сотрудником | Внешний MI-Object; единственный вход, не являющийся чьим-то выходом |
| заявл.Создано | is output of | has as output | Оформление сотрудником | Значение функции оформления — первое состояние документа |
| заявл.Создано | is input for | has as input | Согласование руководителем | Тот же объект, вторая роль: аргумент согласования. Тождество «выход = вход» фиксируется явно |
| заявл.Согл | is output of | has as output | Согласование руководителем | Второе состояние документа |
| заявл.Согл | is input for | has as input | Утверждение директором | Аргумент утверждения |
| заявл.Утв | is output of | has as output | Утверждение директором | Итоговое состояние; далее в примере не потребляется |
| Сотрудник | carries out | is carried out by | Оформление сотрудником | Роль-исполнитель первого шага |
| Руководитель | carries out | is carried out by | Согласование руководителем | Роль-исполнитель второго шага |
| Директор | carries out | is carried out by | Утверждение директором | Роль-исполнитель третьего шага |
| Оформление сотрудником | is predecessor of | follows | Согласование руководителем | Порядок: 1 → 2 |
| Согласование руководителем | is predecessor of | follows | Утверждение директором | Порядок: 2 → 3 |

## Схема в mermaid

```mermaid
flowchart TB
    subgraph DOC["Документы (MI-Object)"]
        direction LR
        SH["Шаблон заявления"] ~~~ D1["заявл.Создано"] ~~~ D2["заявл.Согл"] ~~~ D3["заявл.Утв"]
    end
    subgraph FUN["Функции (Function)"]
        direction LR
        P1["Оформление<br/>сотрудником"] ==>|"is predecessor of (follows)"| P2["Согласование<br/>руководителем"] ==>|"is predecessor of (follows)"| P3["Утверждение<br/>директором"]
    end
    subgraph ROLES["Исполнители (Role)"]
        direction LR
        O1["Сотрудник"] ~~~ O2["Руководитель"] ~~~ O3["Директор"]
    end

    SH -->|"is input for (has as input)"| P1
    P1 -->|"is output of (has as output)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"is output of (has as output)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"is output of (has as output)"| D3

    O1 -->|"carries out (is carried out by)"| P1
    O2 -->|"carries out (is carried out by)"| P2
    O3 -->|"carries out (is carried out by)"| P3
```

Структура каноническая: документы сверху, функции в среднем ряду слева направо, исполнители снизу; на каждой стрелке активная связь, в скобках пассивная. Единственная оговорка — та же, что и раньше: dagre расставляет ранги сам, поэтому три ряда получаются приближённо, а не жёстко закреплёнными (в ARIS-инструменте ряды фиксированы). Невидимые связи `~~~` внутри подграфов служат только для разравнивания узлов в ряду.

Дальше по плану — собрать это в Turtle с двумя SPARQL-выборками (SIPOC и VAD над одной базой)?

## 6.1
Был хороший вариант: https://github.com/bpmbpm/doc/blob/main/BPM/notation/comparison/DFD/ver1a.md#vad-%D1%81%D0%BB%D0%B5%D0%B2%D0%B0-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BE
функции и Исполнители в одном subgraph

Готово — документы вынесены в отдельный верхний блок, функции и исполнители объединены в один:

```mermaid
flowchart TB
    subgraph DOC["Документы (MI-Object)"]
        direction LR
        SH["Шаблон заявления"] ~~~ D1["заявл.Создано"] ~~~ D2["заявл.Согл"] ~~~ D3["заявл.Утв"]
    end

    subgraph PROCESS["Функции (Function) и Исполнители (Role)"]
        P1["Оформление<br/>сотрудником"]
        P2["Согласование<br/>руководителем"]
        P3["Утверждение<br/>директором"]
        O1["Сотрудник"]
        O2["Руководитель"]
        O3["Директор"]

        P1 ==>|"is predecessor of (follows)"| P2
        P2 ==>|"is predecessor of (follows)"| P3

        O1 -->|"carries out (is carried out by)"| P1
        O2 -->|"carries out (is carried out by)"| P2
        O3 -->|"carries out (is carried out by)"| P3
    end

    SH -->|"is input for (has as input)"| P1
    P1 -->|"is output of (has as output)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"is output of (has as output)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"is output of (has as output)"| D3
```

Пара примечаний к вёрстке:

- связи `carries out` теперь идут внутри общего блока — Руководитель и Директор окажутся рядом со своими функциями, потому что dagre группирует соседей-источников стрелок;
- блоки функций всё ещё вытянутся слева направо благодаря двойным связям `is predecessor of` — структуру цепочки это сохраняет;
- невидимые связи `~~~` остались только в верхнем ряду документов.

Если Руководитель и Директор визуально «прилипнут» не к тем функциям — это ограничение автовёрстки dagre, а не семантики; модель в триплетах от раскладки не зависит. Могу также отдать вариант с принудительным ранжированием (`direction TB` внутри вложенного subgraph), если текущая компоновка не понравится.

## 6.2
сделай один subgraph direction LR для функций.

Готово — внутри объединённого блока задан `direction LR`, функции вытянутся слева направо, а исполнители встанут под своими функциями:

```mermaid
flowchart TB
    subgraph DOC["Документы (MI-Object)"]
        direction LR
        SH["Шаблон заявления"] ~~~ D1["заявл.Создано"] ~~~ D2["заявл.Согл"] ~~~ D3["заявл.Утв"]
    end

    subgraph PROCESS["Функции (Function) и Исполнители (Role)"]
        direction LR
        P1["Оформление<br/>сотрудником"] ==>|"is predecessor of (follows)"| P2["Согласование<br/>руководителем"] ==>|"is predecessor of (follows)"| P3["Утверждение<br/>директором"]

        O1["Сотрудник"]
        O2["Руководитель"]
        O3["Директор"]
        O1 -->|"carries out (is carried out by)"| P1
        O2 -->|"carries out (is carried out by)"| P2
        O3 -->|"carries out (is carried out by)"| P3
    end

    SH -->|"is input for (has as input)"| P1
    P1 -->|"is output of (has as output)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"is output of (has as output)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"is output of (has as output)"| D3
```

Одна оговорка по движку mermaid: если subgraph имеет связи с внешними узлами (а у нас они есть — стрелки к документам), `direction LR` внутри блока может игнорироваться, и dagre свернёт компоновку по направлению внешних рёбер. Это известная особенность, а не ошибка в диаграмме. Если рендерер всё-таки вытянет блок по вертикали, рабочий приём — цепочку `is predecessor of` оставить одной строкой (как здесь), она сама «тянет» функции в горизонталь независимо от subgraph.

Семантика при переверстке не изменилась: все 11 триплетов на месте — 6 по входам/выходам, 2 по порядку, 3 по исполнителям.

## 6.3
Понял вас — один-единственный subgraph PROCESS, без отдельного блока документов; всё внутри него:

```mermaid
flowchart TB
    subgraph PROCESS["Функции (Function), Исполнители (Role) и Документы (MI-Object)"]
        direction LR

        P1["Оформление<br/>сотрудником"] ==>|"is predecessor of (follows)"| P2["Согласование<br/>руководителем"] ==>|"is predecessor of (follows)"| P3["Утверждение<br/>директором"]

        O1["Сотрудник"]
        O2["Руководитель"]
        O3["Директор"]
        O1 -->|"carries out (is carried out by)"| P1
        O2 -->|"carries out (is carried out by)"| P2
        O3 -->|"carries out (is carried out by)"| P3

        SH["Шаблон заявления"]
        D1["заявл.Создано"]
        D2["заявл.Согл"]
        D3["заявл.Утв"]

        SH -->|"is input for (has as input)"| P1
        P1 -->|"is output of (has as output)"| D1
        D1 -->|"is input for (has as input)"| P2
        P2 -->|"is output of (has as output)"| D2
        D2 -->|"is input for (has as input)"| P3
        P3 -->|"is output of (has as output)"| D3
    end
```

Что изменилось структурно: остался один контейнер PROCESS, документы больше не вынесены в отдельный подграф — все 13 узлов и 11 триплетов внутри него.

По компоновке честная оговорка: в одном subgraph ранги узлов определяют только рёбра, поэтому «документы строго сверху» гарантировать нельзя — узлы без связей (или с конфликтующими направлениями) dagre размещает по своей логике. Если нужно принудительно разровнять узлы по горизонтали, добавьте невидимые связи между документами (SH ~~~ D1 ~~~ D2 ~~~ D3) — они вытянут их в ряд, но не нарисуют линий. Скажите, если добавить.

## 6.4 
Вот плоский вариант — без единого subgraph, все узлы и связи на верхнем уровне:

```mermaid
flowchart LR
    O1["Сотрудник"]
    SH["Шаблон заявления"]
    P1["Оформление<br/>сотрудником"]
    D1["заявл.Создано"]
    O2["Руководитель"]
    P2["Согласование<br/>руководителем"]
    D2["заявл.Согл"]
    O3["Директор"]
    P3["Утверждение<br/>директором"]
    D3["заявл.Утв"]

    O1 -->|"carries out (is carried out by)"| P1
    SH -->|"is input for (has as input)"| P1
    P1 ==>|"is predecessor of (follows)"| P2
    P1 -->|"is output of (has as output)"| D1
    D1 -->|"is input for (has as input)"| P2
    O2 -->|"carries out (is carried out by)"| P2
    P2 ==>|"is predecessor of (follows)"| P3
    P2 -->|"is output of (has as output)"| D2
    D2 -->|"is input for (has as input)"| P3
    O3 -->|"carries out (is carried out by)"| P3
    P3 -->|"is output of (has as output)"| D3
```

Что происходит с компоновкой без subgraph:

- направление всего графа теперь задаёт только цепочка `is predecessor of` — она «тянет» функции слева направо, и это работает надёжнее, чем `direction` внутри подграфа;
- dagre раскладывает узлы по рангам от входов: слева исполнители и шаблон, затем функции, а документы оказываются **между** функциями — это честный конвейер «выход одной функции = вход следующей», никаких искусственных рядов;
- «документы строго сверху» и «исполнители строго снизу» при автовёрстке не гарантировать: их дают только рёбра. Если захотите вернуть ряды без subgraph, единственный рычаг — невидимые связи `~~~`, стягивающие узлы в горизонталь (например, O1 ~~~ SH и D1 ~~~ O2 ~~~ D2 ~~~ O3 ~~~ D3) — скажите, добавлю.

Семантика прежняя: все 13 узлов и 11 триплетов словаря (6 вход/выход, 2 порядок, 3 исполнители) на месте, подписи стрелок — активная связь, в скобках пассивная.

## 6.5

Собрал: каждая функция — своя карточка-подграф, внутри неё сверху функция, ниже стрелка-предикат, внизу исполнитель; документы — верхним блоком, как в ранней версии. Направление исполнительной стрелки, как вы задали: из функции к исполнителю — на стрелке пассивная «is carried out by», активная «carries out» в скобках (это инверсия нашей прежней конвенции — направление теперь от Function):

```mermaid
flowchart TB
    subgraph DOC["Документы (MI-Object)"]
        direction LR
        SH["Шаблон заявления"] ~~~ D1["заявл.Создано"] ~~~ D2["заявл.Согл"] ~~~ D3["заявл.Утв"]
    end

    subgraph PROCESS["Функции (Function) и Исполнители (Role)"]

        subgraph C1[" "]
            P1["Оформление<br/>сотрудником"] -->|"is carried out by (carries out)"| O1["Сотрудник"]
        end

        subgraph C2[" "]
            P2["Согласование<br/>руководителем"] -->|"is carried out by (carries out)"| O2["Руководитель"]
        end

        subgraph C3[" "]
            P3["Утверждение<br/>директором"] -->|"is carried out by (carries out)"| O3["Директор"]
        end

        P1 ==>|"is predecessor of (follows)"| P2
        P2 ==>|"is predecessor of (follows)"| P3
    end

    SH -->|"is input for (has as input)"| P1
    P1 -->|"is output of (has as output)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"is output of (has as output)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"is output of (has as output)"| D3
```

Что здесь устроено и что упирается в движок:

- **карточка = subgraph**: внутри неё ребро `Функция → Исполнитель` несёт подпись-предикат, поэтому «ниже предикат, внизу исполнитель» соблюдается структурой, а не только текстом. Стрелка связей `is predecessor of` выходит именно из узла функции — как вы просили;
- **документы** — отдельный блок DOC сверху, связи input/output между блоками сохранены все шесть;
- **компоновка честная оговорка**: в mermaid карточки нельзя одновременно держать вертикальными и гарантированно разложить их функции слева направо — при общем `TB` карточки пойдут в ленту вниз, а блок DOC может «перетянуться» рёбрами выходов. Если рендерер соберёт не так, как хочется, скажите — переверну общий граф в `LR` (тогда исполнитель встанет справа от функции, а не снизу) или уберу внешние рёбра из карточек, чтобы `direction` внутри них сработал.

Семантика не тронута: 13 узлов, 11 триплетов; единственное концептуальное изменение — исполнительная стрелка теперь направлена от функции (пассивная форма на стрелке), что и отражено в подписи.

## 6.6
Сделай на основе этого:
```mermaid
flowchart LR
classDef io fill:#dbeafe,stroke:#1d4ed8
classDef fn fill:#dcfce7,stroke:#15803d
classDef org fill:#fef3c7,stroke:#b45309

SH["Шаблон заявления<br/>IO"]:::io
D1["заявл.Создано<br/>IO"]:::io
D2["заявл.Согл<br/>IO"]:::io
D3["заявл.Утв<br/>IO"]:::io

P1["Оформление сотрудником<br/>VAE, Function"]:::fn
P2["Согласование руководителем<br/>VAE, Function"]:::fn
P3["Утверждение директором<br/>VAE, Function"]:::fn

O1["Сотрудник<br/>Position"]:::org
O2["Руководитель<br/>Position"]:::org
O3["Директор<br/>Position"]:::org

SH -->|"is input for (has as input)"| P1
P1 -->|"has output of (is output of)"| D1
D1 -->|"is input for (has as input)"| P2
P2 -->|"has output of (is output of)"| D2
D2 -->|"is input for (has as input)"| P3
P3 -->|"has output of (is output of)"| D3

P1 ==>|"is predecessor of (follows)"| P2
P2 ==>|"is predecessor of (follows)"| P3

P1 -.->|"is carried out by (обратная: carries out)"| O1
P2 -.->|"is carried out by (обратная: carries out)"| O2
P3 -.->|"is carried out by (обратная: carries out)"| O3
```

---

Взял вашу основу, доработал три вещи: выровнял документы и исполнителей в свои ленты невидимыми связями (без subgraph), привёл подпись класса документов к словарю (MI-Object вместо IO) и сохранил ваши цвета и стиль стрелок:

```mermaid
flowchart LR
    classDef io fill:#dbeafe,stroke:#1d4ed8
    classDef fn fill:#dcfce7,stroke:#15803d
    classDef org fill:#fef3c7,stroke:#b45309

    SH["Шаблон заявления<br/>MI-Object"]:::io
    D1["заявл.Создано<br/>MI-Object"]:::io
    D2["заявл.Согл<br/>MI-Object"]:::io
    D3["заявл.Утв<br/>MI-Object"]:::io

    P1["Оформление сотрудником<br/>VAE, Function"]:::fn
    P2["Согласование руководителем<br/>VAE, Function"]:::fn
    P3["Утверждение директором<br/>VAE, Function"]:::fn

    O1["Сотрудник<br/>Position"]:::org
    O2["Руководитель<br/>Position"]:::org
    O3["Директор<br/>Position"]:::org

    SH -->|"is input for (has as input)"| P1
    P1 -->|"has output of (is output of)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"has output of (is output of)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"has output of (is output of)"| D3

    P1 ==>|"is predecessor of (follows)"| P2
    P2 ==>|"is predecessor of (follows)"| P3

    P1 -.->|"is carried out by (обратная: carries out)"| O1
    P2 -.->|"is carried out by (обратная: carries out)"| O2
    P3 -.->|"is carried out by (обратная: carries out)"| O3

    SH ~~~ D1 ~~~ D2 ~~~ D3
    O1 ~~~ O2 ~~~ O3
```

Что даёт каждая правка:

- **невидимые связи** `SH ~~~ D1 ~~~ D2 ~~~ D3` и `O1 ~~~ O2 ~~~ O3` раскладывают документы и исполнителей в горизонтальные ленты, синхронно с цепочкой функций — каждый документ и каждый исполнитель оказывается примерно под/над «своей» функцией. Линий они не рисуют;
- **MI-Object** в подписях узлов — чтобы схема соответствовала нашему словарю (ваш класс-обобщение), а не сокращению IO, которое осталось только в цвете;
- всё остальное — ваша основа без изменений: направление `LR`, толстые стрелки порядка, пунктир исполнителей от функции (пассивная на стрелке, активная в скобках), триплеты — те же 11.

Семантика по-прежнему целиком в триплетах, компоновка — только синтаксис. Если при рендере ленты всё же перемешаются, следующий рычаг — убрать `~~~` у шаблона (он единственный, кто цепляется не к функции) — скажите, поправлю.

## 6.7

Вы правы — причина в моих невидимых связях-выравнивателях: цепочки `~~~` между документами и между исполнителями меняли ранги узлов, и dagre переставил исполнителей выше функций. Убираю их — ваша раскладка восстанавливается:

```mermaid
flowchart LR
    classDef io fill:#dbeafe,stroke:#1d4ed8
    classDef fn fill:#dcfce7,stroke:#15803d
    classDef org fill:#fef3c7,stroke:#b45309

    SH["Шаблон заявления<br/>MI-Object"]:::io
    D1["заявл.Создано<br/>MI-Object"]:::io
    D2["заявл.Согл<br/>MI-Object"]:::io
    D3["заявл.Утв<br/>MI-Object"]:::io

    P1["Оформление сотрудником<br/>VAE, Function"]:::fn
    P2["Согласование руководителем<br/>VAE, Function"]:::fn
    P3["Утверждение директором<br/>VAE, Function"]:::fn

    O1["Сотрудник<br/>Position"]:::org
    O2["Руководитель<br/>Position"]:::org
    O3["Директор<br/>Position"]:::org

    SH -->|"is input for (has as input)"| P1
    P1 -->|"has output of (is output of)"| D1
    D1 -->|"is input for (has as input)"| P2
    P2 -->|"has output of (is output of)"| D2
    D2 -->|"is input for (has as input)"| P3
    P3 -->|"has output of (is output of)"| D3

    P1 ==>|"is predecessor of (follows)"| P2
    P2 ==>|"is predecessor of (follows)"| P3

    P1 -.->|"is carried out by (обратная: carries out)"| O1
    P2 -.->|"is carried out by (обратная: carries out)"| O2
    P3 -.->|"is carried out by (обратная: carries out)"| O3
```

Отличие от моей прошлой версии — только отсутствие двух цепочек `~~~`; всё остальное (цвета, классы MI-Object в подписях, направления и подписи стрелок) сохранено. Семантика по-прежнему те же 11 триплетов, исполнители возвращены вниз под свои функции.

Если в вашем рендерере и без цепочек что-то поплывёт — скажите, какой рендерер используете (mermaid.live, VS Code, Confluence), подстрою код под него.



