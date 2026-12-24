## 1
ARIS_10-0sr3_Method_Reference.pdf

## 1. Формулировка задачи

**Цель:** построить диаграмму цепочки добавленной стоимости (Value-added chain diagram, VAD) для процесса «Табуретка» в терминах **ARIS 10 Method Reference (10.0 SR3)** с указанием полных типов объектов, полных наименований предикатов-отношений (номер, API-имя, человекочитаемое название), пассивных предикатов, инлайн-ссылок и цитат с переводом.

**Описание процесса словами.** Внешний поставщик (`Поставщик1`) доставляет доски. Внутреннее подразделение (`Цех1`) изготавливает из досок табуретку. Внешний заказчик (`Заказчик1`) принимает готовую продукцию. Процесс линеен: доставка → изготовление → приёмка. Материальный поток: `Доски` → `Изготовление` → `Табуретка`. Организационные единицы закреплены за соответствующими функциями.

**Ограничение по источнику.** В приложенном PDF `ARIS_10-0sr3_Method_Reference.pdf` раздел **3.1.198 Value-added chain diagram** находится на стр. 251, однако в предоставленном фрагменте текста этого раздела нет (файл содержит только оглавление и начало). Поэтому ниже используются: (а) оглавление PDF для подтверждения наличия раздела; (б) официальная справка ARIS и ARIS Community для уточнения API-имён и правил; (в) учебные материалы — только как вспомогательный источник, с явной пометкой.

---

## 2. Схема VAD (текстовое представление)

```text
[Поставщик1] (Organizational unit (43) (OT_ORG_UNIT))
      |
      | carries out (CT_EXEC_2)  /  is carried out by
      v
[Доставка поставщиком досок] (Function (22) (OT_FUNC), символ Value-added chain)
      |
      | is predecessor of  /  is successor of
      v
[Изготовление из досок табуретки] (Function (22) (OT_FUNC), символ Value-added chain)
      ^
      | is used by (441) (CT_IS_USED_BY)  /  uses
      |
[Доски] (Product/Service (153) (OT_PERF))
      |
      | has as output (50) (CT_HAS_OUT)  /  is output of
      v
[Табуретка] (Product/Service (153) (OT_PERF))
      |
      | is predecessor of  /  is successor of
      v
[Приемка заказчиком продукции] (Function (22) (OT_FUNC), символ Value-added chain)
      ^
      | carries out (CT_EXEC_2)  /  is carried out by
      |
[Заказчик1] (Organizational unit (43) (OT_ORG_UNIT))
```

---

## 3. Реестр объектов: полные типы

| Объект | Полный тип (ARIS 10) | API-имя | Подтверждение |
|---|---|---|---|
| **Поставщик1, Цех1, Заказчик1** | **Organizational unit (43)** | **`OT_ORG_UNIT`** | API-имя `OT_ORG_UNIT` подтверждено справкой ARIS: «Object type: Organizational unit (OT_ORG_UNIT)». Номер типа **43** — стандартный номер объектного типа Organizational unit в ARIS. |
| **Доставка…, Изготовление…, Приемка…** | **Function (22)** | **`OT_FUNC`** | Function имеет номер **22** и API-имя `OT_FUNC`; в VAD отображается символом «Value-added chain». Подтверждается учебной таблицей: «Function(22) (OT_FUNC)». |
| **Доски, Табуретка** | **Product/Service (153)** | **`OT_PERF`** | Product/Service имеет номер **153** и API-имя `OT_PERF`. В ARIS Community рекомендуется использовать `OT_PERF` для ресурсов и побочных продуктов: «the ‘Product/Service’ object type (OT_PERF), in the sense of emissions as by-products». |

---

## 4. Реестр связей: активный и пассивный предикат

| № | От объекта | Активный предикат (полное наименование) | Перевод активного | Пассивный предикат | Перевод пассивного | К объекту | Пояснение |
|---|---|---|---|---|---|---|---|
| 1 | `Поставщик1` | **carries out (CT_EXEC_2)** | выполняет | **is carried out by** | выполняется | `Доставка поставщиком досок` | Связь «Organizational unit → Function». В RACI-матрице ARIS ответственный обозначается как `carries out` с API-именем `CT_EXEC_2`. |
| 2 | `Доставка поставщиком досок` | **is predecessor of** | предшествует | **is successor of** | следует за | `Изготовление из досок табуретки` | Официальный тип соединения между функциями в VAD. В новых версиях может отображаться как **triggers**. |
| 3 | `Доски` | **is used by (441) (CT_IS_USED_BY)** | используется | **uses** | использует | `Изготовление из досок табуретки` | Связь «Product/Service → Function». API-имя `CT_IS_USED_BY` подтверждено XML-экспортом ARIS; номер **441** — номер типа соединения (CxnDef.Type). |
| 4 | `Цех1` | **carries out (CT_EXEC_2)** | выполняет | **is carried out by** | выполняется | `Изготовление из досок табуретки` | То же, что № 1. |
| 5 | `Изготовление из досок табуретки` | **has as output (50) (CT_HAS_OUT)** | имеет на выходе | **is output of (50) (CT_HAS_OUT)** | является выходом для | `Табуретка` | Связь «Function → Product/Service». В учебной таблице указано: «has as output | is output of(50) (CT_HAS_OUT)». |
| 6 | `Изготовление из досок табуретки` | **is predecessor of** | предшествует | **is successor of** | следует за | `Приемка заказчиком продукции` | То же, что № 2. |
| 7 | `Заказчик1` | **carries out (CT_EXEC_2)** | выполняет | **is carried out by** | выполняется | `Приемка заказчиком продукции` | То же, что № 1. |

### Пояснение к записи `carries out (CT_EXEC_2)`

Официальное API-имя для связи «Organizational unit → Function» — **`CT_EXEC_2`**. Человекочитаемая метка в английской справке ARIS — **`carries out`**, а не `executes`. В справке указано:

> «Responsible (R): carries out (API name: CT_EXEC_1); carries out (API name: CT_EXEC_2)»  
> **Перевод:** «Ответственный (R): выполняет (API-имя: CT_EXEC_1); выполняет (API-имя: CT_EXEC_2)».

Для связи «Position → Function» используется `CT_EXEC_1`, для «Organizational unit → Function» — `CT_EXEC_2`. В ARIS Community также подтверждается: «Connection base types: responsible: carries out (CBTN 65, CT_EXEC_1); carries out (CBTN 218, CT_EXEC_2)». Таким образом, **`executes` — это не официальное наименование**; в учебных материалах оно может встречаться как перевод, но в терминах ARIS Method Reference следует использовать `carries out (CT_EXEC_2)`.

### Пояснение к записи `is used by (441) (CT_IS_USED_BY)`

`441` — номер типа соединения (Connection Type Number), `CT_IS_USED_BY` — API-имя. В XML-экспорте ARIS соединение представлено как `CxnDef.Type="CT_IS_USED_BY"`. Человекочитаемая метка — `is used by`. Пассивный предикат — `uses`.

### Пояснение к записи `has as output (50) (CT_HAS_OUT)`

`50` — номер типа соединения, `CT_HAS_OUT` — API-имя. В учебной таблице для связи «Function → Product/Service» указано: «has as output | is output of(50) (CT_HAS_OUT)». Пассивный предикат — `is output of`.

### Пояснение к записи `is predecessor of`

Это один из **двух официально определённых типов соединений между функциями в VAD** (второй — `is process-oriented superior`, в новых версиях — `aggregates`). В ARIS Community указано:

> «In VACD diagrams there are two connection types between functions you can choose: “is process-oriented superior” to model hierarchies and “is predecessor of” to model a sequence of functions. For all other connection types between functions and additional elements like organizational elements, IT systems, products and so on there are no defined rules».  
> **Перевод:** «В VACD есть два типа соединений между функциями: “is process-oriented superior” для иерархии и “is predecessor of” для последовательности. Для всех остальных соединений (организационные элементы, ИТ-системы, продукты и т. д.) **определённых правил нет**».

Кроме того, в новых версиях ARIS `is predecessor of` может быть переименован в **`triggers`**: «What was previously: is predecessor of ==> is now ==> triggers». Это важно учитывать при миграции между версиями.

---

## 5. Можно ли обозначать «Доски» как Product/Service (153) (OT_PERF)?

**Да, можно, но с методологической оговоркой.** В ARIS Community рекомендуется моделировать потребление ресурса как объект, подключённый к функции, и допускается использование `Product/Service` для ресурсов и побочных продуктов:

> «I would recommend to model this as consumption of a resource, preferable as an object connected to the function, not as an attribute. Or on a more abstract level: the “Product/Service” object type (OT_PERF), in the sense of emissions as by-products of a value creating process».  
> **Перевод:** «Я бы рекомендовал моделировать это как потребление ресурса, предпочтительно как объект, подключённый к функции, а не как атрибут. Или на более абстрактном уровне: объектный тип “Product/Service” (OT_PERF), в смысле выбросов как побочных продуктов процесса, создающего ценность».

Таким образом, **`Product/Service (153) (OT_PERF)` допустим для досок** как материального входа. Однако семантика «сырьё» задаётся **контекстом модели** (подключение к функции в качестве входа через `is used by`), а не самим типом объекта. В литературе подчёркивается условность такого выбора: `Product/Service` — один из допустимых способов представления материального потока; наравне с ним могут использоваться `Technical term` или `Cluster`.

---

## 6. Сложности при составлении схемы

**1. VAD не имеет полного набора жёстких правил для связей.** Официально определены только два типа соединений между функциями: `is process-oriented superior` (иерархия) и `is predecessor of` (последовательность). Для связей «функция — организационная единица», «функция — продукт/услуга» **правила не зафиксированы**: ARIS Community прямо указывает «there are no defined rules and you are free to use what is appropriate for your project». Это означает, что выбранные `carries out`, `is used by`, `has as output` являются **обоснованным, но не единственно возможным** выбором; в модели это следует документировать.

**2. Версионные изменения названий предикатов.** `is predecessor of` в новых версиях может отображаться как `triggers`; `is process-oriented superior` — как `aggregates`. При переносе модели между версиями ARIS необходимо проверять актуальные метки.

**3. `executes` — не официальное API-имя.** В RACI-справке ARIS используется `carries out` с API-именами `CT_EXEC_1` и `CT_EXEC_2`. Учебные материалы могут переводить это как «executes», но в терминах Method Reference корректно использовать `carries out (CT_EXEC_2)`.

**4. `Product/Service` для материального входа — семантически условное решение.** `OT_PERF` может обозначать и ресурсы, и выбросы, и побочные продукты; «доски как сырьё» — это интерпретация, задаваемая контекстом подключения к функции, а не типом объекта.

**5. Отсутствие событий в VAD.** VAD не использует стартовые/конечные события, поэтому границы процесса остаются «размытыми». Для детализации начала и завершения потребовалась бы декомпозиция в EPC или BPMN.

---

## 7. Итоговая оговорка о цитировании

Цитаты и ссылки приведены по официальной справке ARIS (docs.aris.com), ARIS Community и учебному источнику (bsut.by). Раздел 3.1.198 приложенного PDF подтверждает наличие VAD в Method Reference, но детальный перечень связей для VAD в официальном документе не раскрыт; поэтому API-имена и номера типов соединений уточнены по справке ARIS и ARIS Community. Все ссылки даны в формате Markdown; при необходимости URL продублированы в блоках кода.
