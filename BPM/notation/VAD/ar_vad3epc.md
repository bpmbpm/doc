## 1
Сравнение моделирования доски и документа в EPC и VAD удобно начать с главного: **EPC — это детальная процессная нотация, где есть отдельные типы для документов и материалов, а VAD — нотация верхнего уровня, где таких специализированных типов нет, и их приходится заменять более общими объектами.**

Ниже — сводная таблица, а затем подробный разбор с примерами и предикатами.

---

### 📊 Сводная таблица: что есть в EPC, а чего нет в VAD

| Аспект | **EPC (детальная нотация)** | **VAD (нотация верхнего уровня)** |
| :--- | :--- | :--- |
| **Доска (материал)** | `Product/Service (153) (OT_PERF)` — как material type. В EPC (material flow) — стандартный объект. | `Product/Service (153) (OT_PERF)` — **есть**. Это основной тип для материалов. |
| **Документ (информация)** | **`Document`** и **`Information Carrier`** — отдельные специализированные типы. | **`Document` и `Information Carrier` отсутствуют** в стандартном списке объектов VAD. |
| **Чем заменить документ в VAD** | Не требуется. | `Cluster/Data model (14) (OT_CLST)` — как логический набор данных; `Technical term (58) (OT_TECH_TRM)` — как термин; `Class (90) (OT_CLS)` или `Package (187) (OT_PACK)` — менее точные варианты. |
| **Связь с `Function`** | `Document` / `Information Carrier` → `Function` (вход/выход); `Product/Service` → `Function` (вход/выход в material flow). | `Product/Service` → `Function`: `is used by`, `is consumed by`, `is input for`; `Function` → `Product/Service`: `has as output`, `produces`. `Cluster/Data model` / `Technical term` → `Function`: только `is input for` / `has as output`. |
| **Связь с `Organizational unit`** | `Organizational unit` может быть связана с `Document` (использует/предоставляет). С `Product/Service` прямой связи в EPC нет. | `Organizational unit` может быть напрямую связана с `Cluster/Data model` (`provides` / `is used by`). **С `Product/Service` прямой связи нет.** |

---

### 🪵 Доска как материальный объект

**В EPC:** Доска моделируется как `Product/Service (153) (OT_PERF)` с категорией **material type** (материальный тип). Это стандартный объект для EPC (material flow), который может быть входом или выходом функции. Связи с функцией — прямые (используется/производится).

**В VAD:** Доска тоже моделируется как `Product/Service (153) (OT_PERF)`. Для входа в функцию доступны предикаты `is used by`, `is consumed by` или `is input for`; для выхода — `has as output` или `produces`. **Прямой связи с `Organizational unit` у `Product/Service` в VAD нет** — только через функцию (`Organizational unit --carries out--> Function --is used by/has as output--> Product/Service`).

**Ключевое отличие:** в EPC доска может быть связана с событием (стартовым/конечным) через материальный поток, тогда как в VAD события отсутствуют, и связь идёт только с функцией.

---

### 📄 Документ как информационный объект

**В EPC:** Документ — это **отдельный специализированный тип** `Document` (или `Information Carrier`). Он используется как вход или выход функции. Для документа доступны прямые связи с `Function` (информационный поток) и с `Organizational unit` (кто использует/предоставляет документ).

**В VAD:** Типов `Document` и `Information Carrier` **нет**. Чтобы показать документ в VAD, приходится использовать **заменяющие типы**:
- **`Cluster/Data model (14) (OT_CLST)`** — если документ рассматривается как **логический набор данных** (например, «Список сотрудников» как коллекция записей). Связи с функцией: `is input for` / `has as output`.
- **`Technical term (58) (OT_TECH_TRM)`** — если документ используется как **термин предметной области** для именования. Связи с функцией: `is input for` / `has as output`.
- **`Class (90) (OT_CLS)`** — если документ — это **класс/структура данных** (например, «Накладная» как шаблон). Связи с функцией: `is input for` / `has as output`.
- **`Package (187) (OT_PACK)`** — **семантически не подходит** для документа: это контейнер группировки объектов модели, а не информационный носитель.

**Ключевое отличие:** в VAD документ не может быть показан как «носитель информации» (Document/Information Carrier). Он либо превращается в **набор данных** (`Cluster/Data model`), либо в **термин** (`Technical term`), либо в **класс** (`Class`). Это меняет семантику: вы моделируете не сам документ, а **данные/понятие/структуру**, которые с ним связаны.

---

### 🔗 Сравнение предикатов: доска vs. документ

| Направление | Доска (`Product/Service`) в VAD | Документ (`Cluster/Data model` или `Technical term`) в VAD |
| :--- | :--- | :--- |
| **Вход в функцию** | `is used by` / `uses(441)`; `is consumed by` / `consumes(443)`; `is input for` / `has as input(49)` | Только `is input for` / `has as input(49)` |
| **Выход из функции** | `has as output` / `is output of(50)`; `produces` / `is produced by(442)` | Только `has as output` / `is output of(50)` |
| **Связь с `Organizational unit`** | **Прямой связи нет** (только через функцию) | **Есть прямая связь**: `provides` / `is provided by(399)` и `is used by` / `uses(400)` (для `Cluster/Data model`) |

**Вывод:** в VAD **доска** (`Product/Service`) имеет **более богатый набор предикатов** для связи с функцией (включая `is used by` и `is consumed by`), но **не имеет прямой связи с организацией**. **Документ** (`Cluster/Data model`) имеет **прямую связь с организацией** (`provides` / `is used by`), но **только два предиката** для связи с функцией (`is input for` и `has as output`). Это не потому, что «документ важнее доски», а потому, что в метамодели VAD **информационный уровень (`Cluster`) и продуктовый уровень (`Product/Service`) по-разному связаны с организацией и функцией**.

---

### 💎 Итог

| Вопрос | EPC | VAD |
| :--- | :--- | :--- |
| **Доска** | `Product/Service` (material type) — есть | `Product/Service` — есть |
| **Документ** | `Document` / `Information Carrier` — есть | **Нет**; заменяется на `Cluster/Data model`, `Technical term` или `Class` |
| **Прямая связь доски с организацией** | Нет (только через функцию) | **Нет** (только через функцию) |
| **Прямая связь документа с организацией** | Есть (`Document` ↔ `Organizational unit`) | **Есть** (для `Cluster/Data model`: `provides` / `is used by`) |

Таким образом, **в EPC и доска, и документ имеют «родные» типы объектов**, а **в VAD документ вынужден «маскироваться» под `Cluster/Data model` или `Technical term`**, что меняет его семантику и набор доступных связей. Доска же в VAD сохраняет свой «родной» тип `Product/Service`, но теряет прямую связь с организацией, которая в EPC для документа была возможна. Это ключевое различие между детальной процессной нотацией (EPC) и нотацией верхнего уровня (VAD).

---

### 📚 Итоговый блок ссылок

```markdown
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide/en/Method-Manual.pdf)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS Community — Modeling information/data state](https://ariscommunity.com/users/m3b/2019-03-25-modeling-information-data-state#1)
[ARIS Community — How to represent an artefact in EPC](https://ariscommunity.com/users/konrad/2018-10-17-how-represent-artefact-epc#1)
[ARIS Community — technical terms or Document object](https://ariscommunity.com/users/innovation/2011-07-11-technical-terms-or-document-object#1)
[Учебный источник — Cluster и Technical term в VAD](https://studfile.net/preview/6354117/page:18/)
[Учебный источник — объекты EPC (Document, Information Carrier)](http://etd.lib.metu.edu.tr/upload/12617375/index.pdf#8)
```

## 2

Извините за задержку с инлайн-ссылками — исправляю. Ниже разбор с ссылками прямо в тексте.

Ключевое различие: **в EPC (material flow) «material type» — это отдельный объектный тип**, который можно выбрать в палитре и связать с функцией. **В VAD такого объектного типа нет**; там используется `Product/Service (153) (OT_PERF)`, который семантически может представлять material type, но не типизирован как отдельный «Material type».

---

## 1. Как доска моделируется в EPC (material flow)

В EPC (material flow) доска моделируется не как `Product/Service`, а как **отдельный объектный тип `Material type`**. В [METHOD MANUAL](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf#8) указано:

> «In addition to the object types of an EPC, the following object types are available in the 'EPC (material flow)': **Material type**, Packaging material type, Operating resource type…» — **«В дополнение к объектным типам EPC в “EPC (material flow)” доступны следующие объектные типы: Material type, Packaging material type, Operating resource type…»** .

Связь с функцией:

> «The **Material type** object type can be linked to the **Function** object type by means of an incoming or outgoing connection. In the case of an incoming connection, the materials that a function requires as input are defined. In this context, by selecting the corresponding connection type, you can define whether the function uses **none, part, or all** of the material» — **«Объектный тип Material type может быть связан с объектным типом Function входящим или исходящим соединением. Во входящем соединении определяются материалы, которые функция требует на входе. При этом, выбирая соответствующий тип соединения, можно определить, использует ли функция материал полностью, частично или не использует вовсе»** .

То есть в EPC (material flow) вы:
1. Создаёте объект типа **`Material type`** (например, «Доска»).
2. Соединяете его с `Function` входящей или исходящей связью.
3. При входящей связи выбираете, используется ли материал **полностью, частично или не используется**.

---

## 2. Можно ли в VAD указать `material type`?

**Отдельного объектного типа `Material type` в VAD нет.** В таблице объектов VAD (раздел 3.1.198 [ARIS_10-0sr3_Method_Reference.pdf](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)) присутствуют `Product/Service`, `Technical term`, `Cluster/Data model`, `Class`, `Package` и др., но **`Material type` в этом списке отсутствует**. Это подтверждается и [METHOD MANUAL](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf#8):

> «Products can be **material types**, operating resource types, technical operating supply types, and/or packaging material types, **all of which are familiar from the EPC (material flow)**, for example» — **«Продукты могут быть material types, operating resource types… — всё это знакомо, например, из EPC (material flow)»** .

То есть `material type` — это **категория внутри `Product/Service`**, а не отдельный тип VAD. В VAD вы создаёте объект типа `Product/Service (153) (OT_PERF)` и **семантически** обозначаете его как material type (через имя «Доска», атрибуты или контекст связей).

---

## 3. Сравнение: EPC (material flow) vs VAD для доски

| Аспект | EPC (material flow) | VAD |
|---|---|---|
| **Объектный тип для доски** | **`Material type`** (отдельный тип)  | **`Product/Service (153) (OT_PERF)`**; отдельного `Material type` нет  |
| **Связь с `Function`** | Входящая/исходящая связь; можно указать, используется ли материал **полностью, частично или не используется**  | `is input for` / `has as input(49)`, `is used by` / `uses(441)`, `is consumed by` / `consumes(443)`, `has as output` / `is output of(50)`, `produces` / `is produced by(442)` |
| **Семантика «material type»** | Задаётся **типом объекта** | Задаётся **контекстом** (имя, атрибуты, связи) внутри `Product/Service` |
| **Уровень детализации** | Детальный (процессный) | Верхний (value-added chain) |

**Вывод:** в EPC (material flow) «material type» — это **родной объектный тип**, который явно указывает, что объект является материалом. В VAD такого типа нет; `Product/Service` — это **более общий тип**, который может представлять и material type, и готовый продукт, и услугу. Поэтому в VAD «Доска» как `Product/Service` семантически корректна, но требует **оговорки**, что это именно material type, а не готовый продукт или услуга.

---

## 4. Итог

- **В EPC (material flow)** доска — это **`Material type`**, отдельный объектный тип, связанный с `Function` входящей/исходящей связью с выбором «полностью / частично / не используется» .
- **В VAD** отдельного `Material type` нет; используется **`Product/Service (153) (OT_PERF)`**, который может семантически представлять material type .
- **Нельзя сказать, что в VAD «нельзя указывать material type»** — можно, но не через отдельный тип объекта, а через **семантику `Product/Service`** (имя, атрибуты, контекст связей).

---

### Итоговый блок ссылок

```markdown
[METHOD MANUAL (PDF)](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf#8)
[EPC (material flow) — определение из стандарта](https://stormbpmn.com/ea-registry/aris/artifacts/epc-material-flow#1)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
```

## 3
Для Product/Service (153) (OT_PERF) - укажи какие атрибуты доступны (как в VAD так и в EPC)

Привожу запрошенную выписку с переводом и перечень атрибутов `Product/Service (153) (OT_PERF)`, доступных в VAD и EPC.

---

## 1. Выписка и перевод: «используется полностью, частично или не используется»

Фраза находится в **ARIS 10 Method Manual**, раздел **3.4.1.10. EPC (material flow)**. Оригинал:

> “The **Material type** object type can be linked to the **Function** object type by means of an incoming or outgoing connection. In the case of an incoming connection, the materials that a function requires as input are defined. In this context, by selecting the corresponding connection type, you can define whether the function uses **none, part, or all** of the material. An outgoing connection specifies the material types created by the function.”

**Перевод:**

> «Объектный тип **Material type** может быть связан с объектным типом **Function** посредством входящего или исходящего соединения. В случае входящего соединения определяются материалы, которые функция требует в качестве входа. При этом, выбирая соответствующий **тип соединения**, можно определить, использует ли функция **ничего, часть или весь** материал. Исходящее соединение определяет типы материалов, создаваемые функцией».

Ключевой момент: «none, part, or all» — это **не отдельный атрибут**, а **выбор типа входящего соединения (connection type)** между `Material type` и `Function`. То есть при создании входящей связи вы выбираете один из типов, который семантически означает: материал не используется, используется частично или используется полностью. Это относится именно к **EPC (material flow)**, где `Material type` — «родной» объектный тип для материалов.

---

## 2. Атрибуты `Product/Service (153) (OT_PERF)` в VAD и EPC

`Product/Service` — это единый объектный тип. Набор его атрибутов **не различается между VAD и EPC**: он определяется метамоделью объекта, а не типом диаграммы. Различия касаются **контекста использования** (в EPC (material flow) чаще применяется `Material type`, а `Product/Service` — в VAD, EPC и продуктовых моделях).

### 2.1. Общие атрибуты (доступны для всех объектов, включая `Product/Service`)

К общим атрибутам объекта в ARIS относятся:

- **Name** (наименование);
- **Description/Definition** (описание/определение);
- **Remark/Example** (замечание/пример);
- **Identifier** (идентификатор);
- **Full name** (полное имя);
- **Type** (тип);
- **Creator** (создатель).

Эти атрибуты перечислены в учебных и справочных материалах по ARIS как общие для объектов модели. В API ARIS им соответствуют, например, `AT_NAME`, `AT_DESC`, `AT_STATE_1`.

### 2.2. Специальные атрибуты `Product/Service`: Simulation (capacity resource)

`Product/Service` может выступать как **capacity resource** (ресурс с ёмкостью). Для этого используются атрибуты группы **Simulation**:

| Атрибут | Назначение | Значение по умолчанию / диапазон |
|---|---|---|
| **Minimum capacity** | Минимальная ёмкость; `Current capacity` не может стать меньше этого значения | +∞ (integer 0…+∞) |
| **Maximum capacity** | Максимальная ёмкость; `Current capacity` не может стать больше этого значения | +∞ (integer 0…+∞) |
| **Startup capacity** | Начальная ёмкость на старте симуляции | 0 |
| **Current capacity** | Текущая ёмкость; рассчитывается автоматически в ходе симуляции | — |

Эти атрибуты доступны для `Product/Service` в **любой модели**, где объект используется как ресурс с ёмкостью, — включая VAD и EPC.

### 2.3. Атрибут `Quantity` на связи (connection attribute)

Помимо атрибутов самого объекта, при связи `Function` ↔ `Product/Service` может использоваться **атрибут соединения `Quantity`** (группа Simulation). Он управляет тем, насколько изменяется ёмкость ресурса при выполнении функции:

> “You can control the quantity by which it is increased using the **Quantity connection attribute** of the Simulation attribute type group. If the Quantity attribute has not been specified, the capacity of the resource is not increased when the function is carried out.”

**Перевод:** «Вы можете управлять величиной, на которую увеличивается ёмкость, используя **атрибут соединения Quantity** группы Simulation. Если атрибут Quantity не задан, ёмкость ресурса не увеличивается при выполнении функции».

Именно этот атрибут (в сочетании с выбранным типом связи `is consumed by` / `is used by` / `is input for`) определяет, **как именно** расходуется или изменяется ёмкость ресурса.

### 2.4. Атрибут `Sales product` (для продуктовых моделей)

В контексте продуктовых моделей (Product allocation diagram, Product tree) у `Product/Service` может использоваться атрибут **Sales product** — он идентифицирует продукт или услугу, предлагаемые компанией на рынке. Этот атрибут не является частью «ядра» VAD/EPC, но доступен для `Product/Service` в соответствующих моделях.

---

## 3. Краткое резюме

- **«None, part, or all»** — это выбор **типа входящего соединения** между `Material type` и `Function` в **EPC (material flow)**, а не отдельный атрибут.
- **`Product/Service (153) (OT_PERF)`** имеет:
  - **общие атрибуты** (Name, Description, Remark/Example и др.);
  - **Simulation-атрибуты** (Minimum capacity, Maximum capacity, Startup capacity, Current capacity) — как capacity resource;
  - **атрибут соединения `Quantity`** — для управления изменением ёмкости;
  - **Sales product** — в продуктовых моделях.
- Набор атрибутов **не зависит от того, используется ли `Product/Service` в VAD или EPC**: это единый объектный тип.

---

### Итоговый блок ссылок

```markdown
[ARIS 10 Method Manual — EPC (material flow), Material type, none/part/all](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf#6)
[ARIS Help — Capacity resources (Minimum/Maximum/Startup/Current capacity)](https://docs.aris.com/)
[ARIS Community — Input/output Relationships, Quantity connection attribute](https://ariscommunity.com/)
[Учебный источник — атрибуты Product/Service (capacity)](https://study.urfu.ru/Aid/Publication/88/1/Aris.pdf#4)
[ARIS Repository API — общие атрибуты (Name, Description)](https://docs.aris.com/)
```

