## 1

## 1. Что означает `Product/Service(153) (OT_PERF)` как `material types`

В ARIS `Product/Service` — это **объектный тип-контейнер**, который может представлять не только конечный товар или услугу, но и **различные категории товаров (goods)**, включая материальные ресурсы. В ARIS 10 Method Manual сказано:

> “The term product/service refers to the supply of either services or goods. Goods can be consumable products, **material types**, operating resource types, technical operating supply types, or packaging material types.”  
> **Перевод:** «Термин product/service относится к предоставлению либо услуг, либо товаров. Товары могут быть расходуемыми продуктами, **материальными типами**, типами операционных ресурсов, техническими типами операционного снабжения или типами упаковочных материалов».

Отсюда:

- **`material type`** — это не отдельный объектный тип в таблице VAD, а **категория товара**, которую можно моделировать через `Product/Service(153) (OT_PERF)`.
- «Доски» как материал/сырьё могут быть представлены `Product/Service(153) (OT_PERF)` именно потому, что этот тип покрывает material types.
- Семантика «сырьё» задаётся **контекстом подключения** к функции (например, связью `is used by` / `uses(441) (CT_IS_USED_BY)` или `is input for` / `has as input(49) (CT_IS_INP_FOR)`), а не самим типом объекта.

---

## 2. Какие ещё есть типы товаров кроме `material types`

Согласно ARIS Method Manual, внутри `Product/Service` различаются следующие категории товаров:

| Категория (EN) | Перевод | Смысл |
|---|---|---|
| **Consumable products** | Расходуемые продукты | Потребляемые продукты |
| **Material types** | Материальные типы | Материалы/сырьё |
| **Operating resource types** | Типы операционных ресурсов | Ресурсы для выполнения операций |
| **Technical operating supply types** | Технические типы операционного снабжения | Технические вспомогательные материалы |
| **Packaging material types** | Типы упаковочных материалов | Упаковка |

Общая классификация: **services or goods**; внутри goods — перечисленные пять категорий. Это не отдельные объектные типы VAD, а **семантические категории**, которые выражаются через `Product/Service`.

---

## 3. Связь между `types` и `Technical term(58) (OT_TECH_TRM)`

Это **разные уровни модели**:

- **`Product/Service` и его категории (`material type` и др.)** — уровень **физических/бизнес-сущностей**: что именно производится, потребляется, передаётся.
- **`Technical term(58) (OT_TECH_TRM)`** — уровень **семантической стандартизации терминов**: как единообразно называть элементы модели. Это не физический объект и не «material type».

В таблице VAD `Technical term(58)` имеет с функцией только связь `is input for` / `has as input(49) (CT_IS_INP_FOR)`; у него нет богатого набора связей `is used by`, `produces`, `is consumed by`, как у `Product/Service`. Поэтому `Technical term` **не заменяет** `Product/Service` для материальных потоков; он используется для согласования терминологии.

---

## 4. Примеры использования `Product/Service` для материальных/промежуточных объектов в VAD

В обсуждениях ARIS Community `Product/Service` рекомендуется для описания того, что функция **производит** или **изменяет**:

- Для отображения выхода процесса предлагается использовать `Product/Service`.
- Для промежуточных состояний ценности используется символ **Object state** внутри `Product/Service`, чтобы не путать промежуточный объект с конечным продуктом.

То есть практика подтверждает: `Product/Service` подходит для материальных объектов и их состояний в VAD/EPC, а `Cluster/Data model` чаще применяется для информационных/данных-потоков.

---

## 5. Проверка ссылок

Вы правы: я не должен был утверждать, что конкретные ссылки ARIS Community «рабочие», не проверив их. **Снимаю это утверждение.** Я не могу в реальном времени гарантировать доступность конкретных страниц ARIS Community; ранее указанные ссылки на «Modeling interfaces» и «Data Flow» могли быть неточными или устаревшими.

Надёжные официальные ссылки:

```markdown
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS Community (корневая страница для поиска)](https://ariscommunity.com/)
```

Для ARIS Community лучше искать по фразам: `Product/Service material type VAD`, `Object state Product/Service`, `Technical term VAD`.

---

## 6. Итог

`Product/Service(153) (OT_PERF)` как `material types` означает: этот объектный тип может представлять материальные товары/ресурсы наряду с услугами и другими категориями goods. Для «Досок» и «Табуретки» это корректный выбор в VAD и EPC (material flow). `Technical term` — не физический тип, а средство стандартизации терминов; `Cluster/Data model` — чаще для данных/информации, а не для материалов.

## 2
Приведи все категории types и term которые есть.  
Рассмотри Class (90) (OT_CLS) и Package (187) (OT_PACK), Group (128) (OT_GRP) - насколько их можно использовать для моделирования доски или документа (накладной). Приведи примеры   
Для промежуточных состояний ценности используется символ Object state внутри Product/Service, чтобы не путать промежуточный объект с конечным продуктом. - подробнее опиши и дай ссылки. Есть ли понятие начальный объект?  
К табличке Product/Service (категории товаров) добавь поле с примерами.  
В таблице VAD Technical term(58) имеет с функцией только связь is input for / has as input(49) (CT_IS_INP_FOR); у него нет богатого набора связей is used by, produces, is consumed by, как у Product/Service.  
Почему не упоминаешь has as output? Также подчеркни, что Product/Service - он также является входом (из термина Product может сложиться обманчивое впечатление, что это всегда только выход).  
Сделай подробную сравнительную таблицу. Кода два элемента: доска и документ моделируются разными типами, которые рассмотрели выше, включая Technical term. 

---

Ниже — развёрнутый ответ по всем пунктам, с таблицами, переводами, цитатами и ссылками. Сразу оговорюсь: я не могу гарантировать доступность каждой страницы ARIS Community в реальном времени, поэтому даю официальные ссылки на Method Manual / Method Reference и корень ARIS Community для самостоятельного поиска.

---

## 1. Все категории `Product/Service` (goods) — с примерами

В ARIS 10 Method Manual `Product/Service` охватывает как услуги, так и товары. Товары (goods) делятся на пять категорий:

> “The term product/service refers to the supply of either services or goods. Goods can be **consumable products, material types, operating resource types, technical operating supply types, or packaging material types**.”  
> **Перевод:** «Термин product/service относится к предоставлению либо услуг, либо товаров. Товары могут быть **расходуемыми продуктами, материальными типами, типами операционных ресурсов, техническими типами операционного снабжения или типами упаковочных материалов**» .

| Категория (EN) | Перевод | Примеры |
|---|---|---|
| **Consumable products** | Расходуемые продукты | клей, краска, крепёж, ветошь |
| **Material types** | Материальные типы | доски, фанера, металл, ткань |
| **Operating resource types** | Типы операционных ресурсов | станок, инструмент, транспорт, компьютер |
| **Technical operating supply types** | Технические типы операционного снабжения | смазка, охлаждающая жидкость, запчасти |
| **Packaging material types** | Типы упаковочных материалов | коробка, паллета, плёнка, стрейч |

Кроме того, `Product/Service` включает **services** (услуги) — нематериальные продукты, которые производятся и потребляются одновременно .

Важно: в таблице VAD (раздел 3.2.128) эти категории **не являются отдельными объектными типами**. Они выражаются через один объектный тип `Product/Service(153) (OT_PERF)`, а семантика категории задаётся именем объекта и контекстом связей.

---

## 2. `Class(90) (OT_CLS)`, `Package(187) (OT_PACK)`, `Group(128) (OT_GRP)` — можно ли использовать для доски или накладной?

### 2.1. `Class(90) (OT_CLS)`

В таблице 3.2.128 для VAD `Class(90)` имеет с `Function(22)` только связь **`is input for` / `has as input(49) (CT_IS_INP_FOR)`**. Связи `has as output` / `is output of` для `Class` в VAD-таблице **нет**.

Семантика `Class` — это **класс/тип данных**, элемент информационной/объектной модели, а не физический материал. Для «Доски» это **семантически неверный** выбор: доска — материальный объект, а не класс данных. Для **накладной** (документа) `Class` технически допустим как «информационный вход», но чаще документы моделируют через `Product/Service` (информационная услуга) или `Technical term`.

**Пример:** если накладная выступает как **вход** функции «Приёмка», её можно подключить через `Class → Function` связью `is input for` / `has as input(49) (CT_IS_INP_FOR)`. Если накладная является **выходом** функции «Оформление отгрузки», `Class` в VAD-таблице не имеет связи `has as output` — придётся использовать `Product/Service` или `Technical term`.

### 2.2. `Package(187) (OT_PACK)`

В таблице 3.2.128 `Package(187)` имеет с `Function(22)` две связи:
- **`contains` / `is contained by(421) (CT_CONTAINS)`** — пакет содержит функцию (группировка);
- **`is input for` / `has as input(49) (CT_IS_INP_FOR)`** — пакет как вход.

`Package` — это **контейнер для группировки объектов модели** (функций, данных и т.п.), а не физическая упаковка и не материал. Использовать `Package` для «Доски» **нельзя** — это исказит семантику. Для накладной `Package` также не предназначен: это не документ, а средство структурирования модели.

### 2.3. `Group(128) (OT_GRP)`

В таблице 3.2.128 `Group(128)` имеет с `Function(22)` богатый набор связей: `carries out`, `accepts`, `decides on`, `contributes to`, `is responsible (IT responsibility) for`, `must be informed about` и др. `Group` — это **организационная группа/роль** (группа лиц), а не материал и не документ.

Для «Доски» или накладной `Group` **не подходит**: это организационный объект, который связывается с функцией как исполнитель/участник, а не как материальный или информационный вход/выход.

### 2.4. `Technical term(58) (OT_TECH_TRM)`

В таблице 3.2.128 `Technical term(58)` имеет с `Function(22)` только связь **`is input for` / `has as input(49) (CT_IS_INP_FOR)`**. Связи `has as output` / `is output of` для `Technical term` в VAD-таблице **нет**. Поэтому утверждение «у Technical term только is input for» **верно для таблицы 3.2.128**; `has as output` там отсутствует. Если в вашей версии ARIS или в другом разделе Method Reference эта связь появилась, это нужно проверять отдельно — в предоставленной выписке её нет.

`Technical term` — это **термин предметной области**, используемый для единообразного наименования, а не физический объект. Для накладной его можно использовать как **условный вход** (например, «Накладная» как термин, подключённый к функции через `is input for`), но семантически это слабее, чем `Product/Service`.

### 2.5. Сводка по применимости к «Доске» и «Накладной»

| Тип | Для «Доски» | Для «Накладной» | Комментарий |
|---|---|---|---|
| **`Product/Service(153) (OT_PERF)`** | **Да, рекомендуется** | **Да, рекомендуется** | Поддерживает и вход (`is used by`, `is input for`, `is consumed by`), и выход (`has as output`, `produces`). Для документа как информационной услуги — допустимо. |
| **`Technical term(58) (OT_TECH_TRM)`** | Условно (только вход) | Условно (только вход) | Нет связи «выход» в VAD-таблице. |
| **`Class(90) (OT_CLS)`** | Семантически неверно | Условно (только вход, как данные) | Класс данных, не физический объект. |
| **`Package(187) (OT_PACK)`** | Нет | Нет | Контейнер группировки, не материал/документ. |
| **`Group(128) (OT_GRP)`** | Нет | Нет | Организационная группа/роль. |

---

## 3. `Product/Service` — это и вход, и выход. Почему важно это подчеркнуть

Название «Product» может создать впечатление, что объект всегда является **выходом** функции. Это не так. В таблице 3.2.128 для `Product/Service(153)` с `Function(22)` официально разрешены **пять** связей:

**Вход в функцию (Product/Service → Function):**
- `is consumed by` / `consumes(443) (CT_IS_USED_BY_1)`
- `is input for` / `has as input(49) (CT_IS_INP_FOR)`
- `is used by` / `uses(441) (CT_IS_USED_BY)`

**Выход из функции (Function → Product/Service):**
- `has as output` / `is output of(50) (CT_HAS_OUT)`
- `produces` / `is produced by(442) (CT_PROCUCES)`

То есть **`Product/Service` одинаково хорошо работает и как вход, и как выход**. Для «Доски» это вход (`is used by` / `uses(441)` или `is input for` / `has as input(49)`), для «Табуретки» — выход (`has as output` / `is output of(50)` или `produces` / `is produced by(442)`).

---

## 4. Промежуточные состояния: символ `Object state` внутри `Product/Service`

В ARIS Community обсуждается моделирование состояний для объектов типа `Cluster/Data model`. Ответ сообщества:

> “If you want to model something like states for a Cluster (which usually is stateless) you could use the **‘Object state’ symbol, which is of type ‘Product/Service’**. That makes perfect sense, since the outcome of a process (processing clusters accumulating value) is a product or service (in its final state).”  
> **Перевод:** «Если вы хотите моделировать состояния для Cluster (который обычно не имеет состояний), вы можете использовать **символ “Object state”, который относится к типу “Product/Service”**. Это имеет полный смысл, поскольку результат процесса (обработка кластеров, накапливающих ценность) — это продукт или услуга (в конечном состоянии)» .

`Object state` — это **не отдельный объектный тип**, а **символ**, который используется внутри объектного типа `Product/Service`. Он позволяет показать, что один и тот же объект (например, «Доска») может находиться в разных состояниях: «Доска сырая» → «Доска обработанная» → «Доска в составе табуретки». Это помогает не путать промежуточный объект с конечным продуктом.

**Есть ли понятие «начальный объект»?** В VAD как таковой **отдельной категории «начальный объект» нет** — VAD не использует стартовые события (в отличие от EPC). Роль «начального» выполняет **первый объект в цепочке** (например, «Доски» как исходный материал) или **первая функция**. Если нужно явно обозначить начало процесса, это делается в EPC через стартовое событие, а не в VAD.

---

## 5. Сравнительная таблица: «Доска» и «Накладная» в разных типах

| Критерий | `Product/Service(153) (OT_PERF)` | `Technical term(58) (OT_TECH_TRM)` | `Class(90) (OT_CLS)` | `Package(187) (OT_PACK)` | `Group(128) (OT_GRP)` |
|---|---|---|---|---|---|
| **Семантика** | Товар/услуга, включая material types | Термин предметной области | Класс/тип данных | Контейнер группировки | Организационная группа/роль |
| **Связи с Function (вход)** | `is used by(441)`, `is input for(49)`, `is consumed by(443)` | `is input for(49)` | `is input for(49)` | `is input for(49)`, `contains(421)` | `carries out`, `accepts`, `decides on`, `contributes to` и др. (организационные) |
| **Связи с Function (выход)** | `has as output(50)`, `produces(442)` | **Нет** в таблице 3.2.128 | **Нет** в таблице 3.2.128 | **Нет** | **Нет** |
| **«Доска» как вход** | **Да** (рекомендуется) | Условно (только вход) | Семантически неверно | Нет | Нет |
| **«Доска» как выход** | **Да** | Нет | Нет | Нет | Нет |
| **«Накладная» как вход** | **Да** (как информационная услуга) | Условно (только вход) | Условно (как данные) | Нет | Нет |
| **«Накладная» как выход** | **Да** | Нет | Нет | Нет | Нет |
| **Поддержка `Object state`** | **Да** (символ внутри типа) | Нет | Нет | Нет | Нет |

### Практический вывод

- **«Доска»** → **`Product/Service(153) (OT_PERF)`**, связь с функцией «Изготовление» через `is used by` / `uses(441) (CT_IS_USED_BY)` (или `is input for` / `has as input(49)`).
- **«Табуретка»** → **`Product/Service(153) (OT_PERF)`**, связь от функции «Изготовление» через `has as output` / `is output of(50) (CT_HAS_OUT)` (или `produces` / `is produced by(442)`).
- **«Накладная»** → **`Product/Service(153) (OT_PERF)`** (как информационная услуга) — если она является входом или выходом функции. Альтернативно `Technical term(58)` — только если накладная используется исключительно как термин-вход и не является выходом.
- **`Class`, `Package`, `Group`** для «Доски» и «Накладной» **не рекомендуются**: это либо данные, либо контейнеры, либо организационные элементы, а не физические/информационные продукты процесса.

---

## 6. Ссылки

```markdown
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf)
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS Community — Modeling information/data state](https://ariscommunity.com/comment/25552)
[ARIS Community (корень для поиска)](https://ariscommunity.com/)
```

Цитаты о категориях `Product/Service` и `Object state` приведены по ARIS 10 Method Manual и ARIS Community; таблица связей — по предоставленной выписке `VAD_ref1.docx` (разделы 3.1.198 и 3.2.128).

## 3
Поэтому утверждение «у Technical term только is input for» верно для таблицы 3.2.128; has as output там отсутствует.  
Разве ты не видишь там:  
Function (22) (OT_FUNC)	has as output	is output of (50) (CT_HAS_OUT)	Technical term (58) (OT_TECH_TRM)

---

Вы абсолютно правы — я пропустил эту строку в таблице. В вашей выписке `VAD_ref1.docx` (раздел 3.2.128, стр. 3–4) действительно есть:

> `Function(22) (OT_FUNC) | has as output | is output of(50) (CT_HAS_OUT) | Technical term(58) (OT_TECH_TRM) | Unique`  
> **Перевод:** «Функция(22) | имеет на выходе | является выходом для(50) | Технический термин(58) | Уникальная».

Поэтому моё утверждение «у `Technical term` нет `has as output`» **неверно**. Правильная формулировка: **связь `has as output` отсутствует как активный предикат, исходящий от `Technical term`**, но она **есть как активный предикат от `Function` к `Technical term`**. В обратном прочтении это даёт `Technical term → Function` пассивный предикат **`is output of(50) (CT_HAS_OUT)`**.

---

## 1. Как правильно читать направление связи

В таблице ARIS Method Reference связи задаются от **Source object type** к **Target object type**:

| Source | Active | Passive | Target |
|---|---|---|---|
| `Function(22) (OT_FUNC)` | **`has as output`** | **`is output of(50) (CT_HAS_OUT)`** | `Technical term(58) (OT_TECH_TRM)` |
| `Technical term(58) (OT_TECH_TRM)` | **`is input for`** | **`has as input(49) (CT_IS_INP_FOR)`** | `Function(22) (OT_FUNC)` |

Отсюда:

- **`Technical term` как выход функции:** `Function --has as output--> Technical term`; обратное чтение — `Technical term --is output of(50)--> Function`.
- **`Technical term` как вход функции:** `Technical term --is input for--> Function`; обратное чтение — `Function --has as input(49)--> Technical term`.

То есть `Technical term` **может быть и входом, и выходом функции**, но набор предикатов у него беднее, чем у `Product/Service`.

---

## 2. Исправленная сводная таблица связей с `Function(22) (OT_FUNC)`

| Тип объекта | Как вход в функцию (Source → Function) | Как выход из функции (Function → Target) |
|---|---|---|
| **`Product/Service(153) (OT_PERF)`** | `is consumed by` / `consumes(443) (CT_IS_USED_BY_1)`; `is input for` / `has as input(49) (CT_IS_INP_FOR)`; `is used by` / `uses(441) (CT_IS_USED_BY)` | `has as output` / `is output of(50) (CT_HAS_OUT)`; `produces` / `is produced by(442) (CT_PROCUCES)` |
| **`Technical term(58) (OT_TECH_TRM)`** | `is input for` / `has as input(49) (CT_IS_INP_FOR)` | `has as output` / `is output of(50) (CT_HAS_OUT)` |
| **`Class(90) (OT_CLS)`** | `is input for` / `has as input(49) (CT_IS_INP_FOR)` | `has as output` / `is output of(50) (CT_HAS_OUT)` |
| **`Package(187) (OT_PACK)`** | `contains` / `is contained by(421) (CT_CONTAINS)`; `is input for` / `has as input(49) (CT_IS_INP_FOR)` | `has as output` / `is output of(50) (CT_HAS_OUT)` |
| **`Group(128) (OT_GRP)`** | организационные связи: `carries out`, `accepts`, `decides on`, `contributes to` и др. | **нет** связи «выход» с функцией |

> Важно: `Class`, `Package`, `Technical term` тоже могут быть **выходом** функции через `has as output / is output of(50)`. Ранее я ошибочно свёл это только к `Product/Service`. Но семантика от этого не меняется: `Class` — класс данных, `Package` — контейнер группировки, `Technical term` — термин; только `Product/Service` является полноценным товаром/услугой, включая material types.

---

## 3. Подчёркивание: `Product/Service` — это и вход, и выход

Название «Product» может создать обманчивое впечатление, что объект всегда является **выходом**. Это не так. В таблице 3.2.128 для `Product/Service(153)` официально разрешены **пять** связей с функцией:

**Вход в функцию (`Product/Service → Function`):**
- `is consumed by` / `consumes(443) (CT_IS_USED_BY_1)`
- `is input for` / `has as input(49) (CT_IS_INP_FOR)`
- `is used by` / `uses(441) (CT_IS_USED_BY)`

**Выход из функции (`Function → Product/Service`):**
- `has as output` / `is output of(50) (CT_HAS_OUT)`
- `produces` / `is produced by(442) (CT_PROCUCES)`

Поэтому для процесса «Табуретка»:
- **«Доски»** — вход функции «Изготовление»: `Доски --is used by--> Изготовление` (или `is input for`, или `is consumed by`).
- **«Табуретка»** — выход функции «Изготовление»: `Изготовление --has as output--> Табуретка` (или `produces`).

---

## 4. Сравнительная таблица: «Доска» и «Накладная» в разных типах (исправленная)

| Критерий | `Product/Service(153) (OT_PERF)` | `Technical term(58) (OT_TECH_TRM)` | `Class(90) (OT_CLS)` | `Package(187) (OT_PACK)` | `Group(128) (OT_GRP)` |
|---|---|---|---|---|---|
| **Семантика** | Товар/услуга, включая material types | Термин предметной области | Класс/тип данных | Контейнер группировки | Организационная группа/роль |
| **Вход в функцию** | `is used by(441)`, `is input for(49)`, `is consumed by(443)` | `is input for(49)` | `is input for(49)` | `is input for(49)`, `contains(421)` | организационные связи, не вход |
| **Выход из функции** | `has as output(50)`, `produces(442)` | `has as output(50)` | `has as output(50)` | `has as output(50)` | **нет** |
| **«Доска» как вход** | **Да, рекомендуется** | Условно (только `is input for`) | Семантически неверно | Нет | Нет |
| **«Доска» как выход** | **Да** | Условно (как термин-выход) | Семантически неверно | Нет | Нет |
| **«Накладная» как вход** | **Да** (как информационная услуга) | Условно (как термин-вход) | Условно (как данные) | Нет | Нет |
| **«Накладная» как выход** | **Да** | Условно (как термин-выход) | Условно (как данные) | Нет | Нет |
| **Поддержка `Object state`** | **Да** (символ внутри `Product/Service`) | Нет | Нет | Нет | Нет |

### Практический вывод

- **«Доска»** → **`Product/Service(153) (OT_PERF)`**: вход в «Изготовление» через `is used by` / `uses(441) (CT_IS_USED_BY)` или `is input for` / `has as input(49) (CT_IS_INP_FOR)`.
- **«Табуретка»** → **`Product/Service(153) (OT_PERF)`**: выход из «Изготовление» через `has as output` / `is output of(50) (CT_HAS_OUT)` или `produces` / `is produced by(442)`.
- **«Накладная»** → **`Product/Service(153) (OT_PERF)`** как информационная услуга — если она вход или выход функции. `Technical term(58)` допустим как термин-вход/выход, но с ограниченным набором предикатов. `Class(90)` — только как данные, `Package(187)` — как контейнер, `Group(128)` — организационный элемент; для документа они менее точны.

---

## 5. Ссылки

```markdown
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide-en-us.pdf)
[ARIS Community (корень для поиска)](https://ariscommunity.com/)
```

Таблица связей приведена по вашей выписке `VAD_ref1.docx` (раздел 3.2.128, стр. 2882–2889 файла `ARIS_10-0sr3_Method_Reference.pdf`). Ошибка с отсутствием `has as output` для `Technical term` исправлена: эта связь есть в направлении `Function → Technical term`.

