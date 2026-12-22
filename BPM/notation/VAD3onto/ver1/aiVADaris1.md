## aris VAD
- https://alice.yandex.ru/?share=97bb71b4-e3b6-abee-e4ac-543d856c17ab
- https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1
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

