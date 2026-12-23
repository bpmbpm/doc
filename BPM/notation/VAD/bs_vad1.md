link  
- https://github.com/bpmbpm/doc/tree/main/METAMODEL/PROCESS 
  - function
- https://github.com/bpmbpm/doc/blob/main/METAMODEL/PROCESS/fun2/scheer_idef0ai.md 

## 1
Вернемся к Product/Service и проблеме 
- Organizational unit provides (is provided by) Cluster/Data model 
- Cluster/Data model is used by (uses) Organizational unit

Дай более подробное разъяснение Cluster/Data model vs Product/Service  
Product - это же например бруски для изготовления табуретки? тогда это материальный объект. Ведь больше нечего применить для физических заготовок на производстве.  
Также странная связка материального Product с явно нематериальным Service.  
Дай больше цитат и разбери пример производства табуретки vs непроизводственная услуга, при этом в формализме непроизводственная услуга используй  Cluster/Data model и provides (is provided by) Cluster/Data \ Cluster/Data model is used by (uses).

---

Хороший вопрос — он бьёт в самое тонкое место онтологии ARIS. Соберу первоисточники и разберу на примере табуретки.
Найду первоисточники по разделу 4.5 Method Manual и русскому переводу — там есть нужные определения.
Разобрал по первоисточникам. Здесь действительно ключ ко всей асимметрии, и ваша интуиция про бруски указывает на реальное напряжение в методе. Разбираю подробно.

## 1. Что на самом деле определяет ARIS: Product/Service — это не вещь, а состояние

Прямая цитата Method Manual (раздел о Product/Service view):

> «The states that exist in the objects' environment, for example, within the scope of the customer order, are represented by products/services. The term product/service refers to the supply of either goods or services. Services that create and provide information are information services. Products/Services also include the provision of financial resources»
> — «Состояния, которые существуют в окружении объектов, например в рамках работы с заказом клиента, представляются продуктами/услугами. Термин product/service относится к поставке как товаров, так и услуг. Услуги, создающие и предоставляющие информацию, — это информационные услуги. К продуктам/услугам относится и предоставление финансовых ресурсов» [```7```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)[```6```](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf)

И вторая, о механике:

> «Carrying out the Accept customer order function has generated a product/service that is used — in combination with human and technical resources — as an input for processing subsequent procedures»
> — «Выполнение функции "Принять заказ клиента" сгенерировало продукт/услугу, который используется — в сочетании с человеческими и техническими ресурсами — как вход для последующих процедур» [```6```](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf)

То есть **Product/Service в ARIS — это результат функции как новое состояние объекта труда**, а не физический предмет как таковой. Обратите внимание, как метод определяет «что является продуктом»: поставка товара, услуга, информационная услуга, предоставление финансовых ресурсов. Это все — *события-результаты* («товар поставлен», «клиент проконсультирован», «ресурс предоставлен»), а не вещи.

Ваша формулировка «Product — это бруски» требует уточнения. В ARIS сами **бруски как физические предметы живут не в Product/Service view** — их родной дом это **моделирование потоков материалов** (Method Manual: раздел 4.2.1.5 «Material flow modeling — Material diagram» во взгляде данных и 4.4.1.6 «Material flow modeling» во взгляде процесса; рус. перевод — «Диаграмма материалов» и «eEPC с потоком материалов»). В Product/Service view попадает именно **состояние**: «Заготовка выпилена», «Табуретка собрана», «Табуретка отгружена». Иллюстрация из производственного разбора ARIS на КиберЛенинке: «Продуктом производства является изделие УЗ дальномер. Продуктом разработки является полный комплект КД УЗ дальномера и разработанное для него программное обеспечение» — то есть и физическое изделие, и комплект документации оба выступают «продуктами» разных процессов. [```7```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)[```6```](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf)[```23```](https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris)

Отсюда и ответ на «странную связку» материального Product с нематериальным Service: она странная только если считать Product вещью. Как только Product = состояние результата, «товар» и «услуга» перестают быть разнородными — оба есть «степень готовности объекта труда после функции». В презентации ARIS Community это сведено к одному вопросу: Product/Service view отвечает на вопрос **«Why is it done?»** (зачем выполняется процесс) — потому что продукт и есть смысловая цель функции. [```21```](https://s3-eu-west-1.amazonaws.com/arisexpress/community2/documents/urelation/BPM-ARIS_Part2.pdf)

## 2. Cluster/Data model — что это по методу

Цитата Method Manual (data view):

> «Cluster/Data model is a logical representation of a set of entity types and relationship types of the data model required to describe a complex object. Apart from entity and relationship types, the Cluster/Data models themselves can also be included in other Cluster/Data models. Unlike entity and relationship types, clusters can be arranged in any hierarchy, which above all supports the "top-down" approach for building data models» [```7```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)

А практика сообщества фиксирует его роль в процессах: «Business objects are used to model the data flowing in or out of a process step. To model business objects in ARIS, the object type Cluster should be used exclusively, for example to attach them to process steps in EPC» — «бизнес-объекты, текущие на вход/выход шага процесса, моделируются типом Cluster; Technical term для входов/выходов использовать нельзя, потому что терм не является информационным объектом». [```13```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)

Итого: **Cluster — информационный объект, носитель данных, который может «путешествовать» между субъектами**. Именно поэтому у него есть субъектные связи: `provides` (кто дал) и `is used by` (кто взял) — документы и данные в отличие от состояний имеют отправителя и получателя.

## 3. Пример: производство табуретки (VAD-фрагмент в предикатах)

Здесь видна расстановка ролей: физическое состояние — Product/Service, документы-спутники — Cluster.

```turtle
### --- Субъекты ---
:Лесозаготовитель  a :OrgUnit .
:ЦехСтолярки       a :OrgUnit .
:МебельныйМагазин  a :OrgUnit .

### --- Product/Service: состояния объекта труда (только с функциями!) ---
:ЦехСтолярки :produces      :ЗаготовкаВыпилена .      # CT_PROCUCES (442)
:ЗаготовкаВыпилена :isInputFor :СобратьТабуретку .    # CT_IS_INP_FOR (49)
:СобратьТабуретку  :produces   :ТабуреткаСобрана .     # CT_PROCUCES (442)
:СобратьТабуретку  :hasAsOutput :ТабуреткаСобрана .    # CT_HAS_OUT (50)

### --- Cluster/Data model: документы-сопровождение (субъектные связи) ---
:Лесозаготовитель :provides    :НакладнаяНаБруски .   # CT_PROVIDES (399)
:НакладнаяНаБруски :isInputFor :РаспилитьБруски .     # CT_IS_INP_FOR (49)
:ТоварнаяНакладная :isUsedBy   :МебельныйМагазин .    # CT_IS_USED_OF (400)
:ТоварнаяНакладная :isInputFor :ОтгрузитьТабуретку .  # CT_IS_INP_FOR (49)
```

Заметьте: **сами бруски нигде не «связаны с магазином»** — магазин получает связь с *товарной накладной* (кластером), а физическое превращение брусков в табуретку выражено цепочкой состояний продукта. Это и есть ответ ARIS на вопрос «куда деть физический объект»: вещь проходит процесс как смена состояний, а между субъектами курсирует её бумажный (информационный) двойник.

## 4. Непроизводственная услуга: формализация через Cluster + provides/uses

Теперь сценарий, о котором вы просите: например, «Консультирование клиента по финансовому регулированию». Здесь результата-вещи нет вообще, и вы вправе вести всю модель во взгляде данных:

```turtle
### --- Субъекты ---
:Клиент       a :OrgUnit .        # внешний (в BS — «Внешняя оргединица»)
:Консалтинг   a :OrgUnit .

### --- Вход: запрос клиента ---
:Клиент     :provides      :ЗапросНаКонсультацию .   # CT_PROVIDES (399)
:ЗапросНаКонсультацию :isInputFor :ПровестиКонсультацию .  # CT_IS_INP_FOR (49)

### --- Выход: заключение ---
:ПровестиКонсультацию :hasAsOutput :КонсультационноеЗаключение . # CT_HAS_OUT (50)
:КонсультационноеЗаключение :isUsedBy :Клиент .              # CT_IS_USED_OF (400)
```

Читается: клиент предоставляет запрос → запрос является входом функции → функция имеет на выходе заключение → заключение используется клиентом. Полный цикл «обмена» замкнут средствами только data view. Это ровно та логика, которую вы видели в примере Репина в Business Studio: «Клиенты» связаны с «Заявкой», «Счётом», «УПД» — все они кластеры.

## 5. Обоснование и критика такого подхода

**За (методологическое обоснование).**

- Это соответствует принципу разделения взглядов ARIS: «Декомпозиция бизнес-процесса на отдельные типы моделей уменьшает степень его сложности за счёт исключения из рассмотрения взаимосвязей между компонентами процесса, относящихся к другу типу моделей». Услуга как информационный результат естественно живёт во взгляде данных — заключение, отчёт, акт и есть её носитель. [```6```](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf)
- Для большинства непроизводственных процессов (финансы, консалтинг, госуслуги, страхование) «продукт» и есть документ/запись в системе — тогда Cluster не approximation, а точная модель.
- Это практический стандарт: даже в YaSM-карте процессов все входы/выходы — «ARIS objects of type Cluster/Data model», их назначение — «illustrate the information flows between the processes». [```22```](https://yasm.com/en/media/User-Manual-YaSM-Process-Map-ARIS.pdf)

**Против (где подход ломается).**

1. **Потеря семантики ценности.** Cluster отвечает на вопрос «какая информация ходит», но не «зачем процесс». Если в модели только кластеры, из VAD исчезает сам предмет нотации — цепочка *добавленной стоимости*: невидно, что именно стало «лучше» для клиента. Продуктовая связь `produces` (442) — единственная, что фиксирует создание ценности, а не передачу бумаги.
2. **Состояние не сводится к документу.** Услуга «клиент проконсультирован» — это изменение состояния клиента/его ситуации, а не файл. Кластер «Консультационное заключение» — лишь материализованный след услуги. В финансовом регулировании это критично: «право оформлено» — состояние, «регуляторное заключение» — документ; смешивать их в один тип объекта — методологическая ошибка.
3. **Теряется связь с продуктовым портфелем.** Продукт в ARIS — узел Product/Service tree, с которым связаны соглашения об уровне, тарифы, оргструктура продаж. Кластер в это дерево не встроить — реестр услуг компании нельзя будет породить из такой модели. [```7```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)
4. **Нарушается дисциплина онтологии.** В вашей Turtle-модели появится риск того, что один и тот же результат процесса будет то `:Cluster`, то `:Product` в разных моделях — а у ARIS эти типы не пересекаются по своим CT. Это надо разрешать явно: либо правилом «в VAD — только кластеры, продукты ведутся в Product/Service tree и exchange diagram», либо собственным супертипом `:Deliverable` с двумя проекциями.

**Мой вердикт:** подход «услуга = кластер» для VAD легален и практичен (и именно так делает Business Studio), но он моделирует *обмен*, а не *ценность*. Корректная схема: в VAD идёт обмен кластерами (provides/uses), а параллельно в Product/Service tree/exchange diagram живёт сама услуга как состояние — с присвоением обоим объектам общего свойства «это результат процесса X». В Turtle это красиво решается двухслойной онтологией:

```turtle
:КонсультационноеЗаключение a :Cluster ; :isUsedBy :Клиент .
:УслугаКонсультирование     a :ProductService ; :producedBy :ПровестиКонсультацию .
:КонсультационноеЗаключение :manifests :УслугаКонсультирование .  # ваша связь между взглядами
```

Связь `manifests` — как раз тот «мост между взглядами», который ARIS строит на последнем шаге интеграции: «связи между взглядами вводятся на последнем шаге и объединяются в общий обзор цепочек процессов без избыточности». В рамках метода она не существует как CT — это уже расширение вашей онтологии, и его стоит зафиксировать в ваших «соглашениях по моделированию» явным аксиоматическим правилом. [```7```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)

Если хотите, следующим шагом соберу сводную таблицу «Product/Service ↔ Cluster ↔ Material flow ↔ Technical term» по всем четырём вариантам представления результата — она закроет вопрос «куда девать физические предметы» раз и навсегда для вашей онтологии финансового регулирования.

## 1.1
1 оба примера должны быть сопоставимы, т.е. и у второго «Консультирование клиента по финансовому регулированию». (или придумай другой) должны быть как и у первого три Субъекта, причем и Поставщик и Потребитель.  
Указывай явно типы элемента, классы Функция и другие  
Как то явно, хотя бы комментариями разделяй шаги

---

Хорошие вопросы — и вопросы 2.1 и 4 действительно вскрывают важный слой. Сначала уточню пару фактов по источникам, потом отвечу по пунктам.
Сначала проверю картинки, которые хочу показать в ответе.
Отвечаю по пунктам, с исправлениями там, где вы поймали меня на неточности.

## 1. Сопоставимые примеры с тремя субъектами

Беру второй пример не «консультирование», а **«Проведение аудита компании»** — там естественно есть все три роли: поставщик данных, переработчик, потребитель результата. Оба примера приводлю в одном скелете: *Поставщик → Переработка → Потребитель*, с явными классами.

**Пример А: производство табуретки** (продуктовый взгляд, физический объект)

```turtle
### ================== СУБЪЕКТЫ (класс OrgUnit) ==================
:Лесозаготовитель a :OrgUnit .   # Поставщик, внешний
:Цех              a :OrgUnit .   # Переработчик, внутренний
:Магазин          a :OrgUnit .   # Потребитель, внешний

### ============== ФУНКЦИИ VAD (класс Function) ==================
:РаспилитьБруски a :Function .
:СобратьТабуретку a :Function .
:ОтгрузитьТовар   a :Function .

### ====== ШАГ 1: вход от поставщика (Product/Service-состояние) ======
:Лесозаготовитель :provides      :НакладнаяНаБруски .        # CT_PROVIDES (399): OrgUnit → Cluster
:НакладнаяНаБруски a :Cluster .
:НакладнаяНаБруски :isInputFor   :РаспилитьБруски .          # CT_IS_INP_FOR (49): Cluster → Function
:РаспилитьБруски  :produces      :БрускиРаспилены .          # CT_PROCUCES (442): Function → Product/Service
:БрускиРаспилены   a :ProductService .                       # состояние: "бруски распилены"

### ====== ШАГ 2: переработка ======
:БрускиРаспилены :isInputFor    :СобратьТабуретку .         # CT_IS_INP_FOR (49)
:СобратьТабуретку :produces     :ТабуреткаИзделие .         # CT_PROCUCES (442)
:ТабуреткаИзделие a :ProductService .                       # состояние: "табуретка готова"

### ====== ШАГ 3: выход потребителю ======
:ТабуреткаИзделие :isInputFor   :ОтгрузитьТовар .           # CT_IS_INP_FOR (49)
:ОтгрузитьТовар   :hasAsOutput  :ТоварнаяНакладная .        # CT_HAS_OUT (50): Function → Cluster
:ТоварнаяНакладная a :Cluster .
:ТоварнаяНакладная :isUsedBy    :Магазин .                  # CT_IS_USED_OF (400): Cluster → OrgUnit
```

**Пример Б: аудит (непроизводственная услуга, всё во взгляде данных)**

```turtle
### ================== СУБЪЕКТЫ (класс OrgUnit) ==================
:АудируемаяКомпания a :OrgUnit .   # Поставщик исходных данных, внешний
:АудиторскаяФирма   a :OrgUnit .   # Переработчик, внутренний
:ЗаказчикАудита     a :OrgUnit .   # Потребитель результата, внешний

### ============== ФУНКЦИИ VAD (класс Function) ==================
:СобратьИсходныеДанные a :Function .
:ПровестиАудит         a :Function .
:ОформитьЗаключение    a :Function .

### ====== ШАГ 1: вход от поставщика (только Cluster!) ======
:АудируемаяКомпания :provides        :ПервичныеДокументы .   # CT_PROVIDES (399)
:ПервичныеДокументы a :Cluster .
:ПервичныеДокументы :isInputFor      :СобратьИсходныеДанные . # CT_IS_INP_FOR (49)
:СобратьИсходныеДанные :hasAsOutput  :ДанныеДляАудита .      # CT_HAS_OUT (50)
:ДанныеДляАудита a :Cluster .

### ====== ШАГ 2: переработка ======
:ДанныеДляАудита :isInputFor :ПровестиАудит .              # CT_IS_INP_FOR (49)
:ПровестиАудит   :hasAsOutput :ПолевыеЗаметки .            # CT_HAS_OUT (50)
:ПолевыеЗаметки a :Cluster .

### ====== ШАГ 3: выход потребителю ======
:ПолевыеЗаметки :isInputFor     :ОформитьЗаключение .      # CT_IS_INP_FOR (49)
:ОформитьЗаключение :hasAsOutput :АудиторскоеЗаключение .  # CT_HAS_OUT (50)
:АудиторскоеЗаключение a :Cluster .
:АудиторскоеЗаключение :isUsedBy :ЗаказчикАудита .         # CT_IS_USED_OF (400)
```

Сопоставимость налицо: **одинаковые классы и предикаты, разница только в наполнении** — в примере А параллельно течёт цепочка состояний Product/Service, в примере Б её нет вообще, и это методически честно: у аудита нет «вещественного превращения».

## 2. Разбор ваших замечаний

**2.1. «ТабуреткаСобрана — это событие?»** Нет — и это была моя ошибка именования. В VAD событий нет: Event (OT_EVT) — объект управляющего взгляда, он живёт в PCD и eEPC («событие — факт, что информационный объект получает статус, который управляет дальнейшим выполнением процесса»). Объект в моём примере — класс **Product/Service**, то есть *состояние изделия*, а не событие. Но имена «прошедшего времени» действительно создают путаницу, потому что в EPC «Табуретка собрана» — это ровно соглашение об именовании событий. В VAD корректнее именовать состояние как существительное: **«Собранная табуретка»**, «Готовое изделие». Интересно, что в сообществе ARIS это различие фиксируют явно: «An "event" might also be called "process state". It is different from the state of the product. E.g. "product.finished" and "product.repaired" at the event "assembly completed"» — «событие может называться "состоянием процесса", но оно отлично от состояния продукта». Замечу и приятное: тот же тред показывает, что ARIS сам связывает состояние с кластером — символ **Object state имеет тип Product/Service**, и им можно показать, в каком состоянии находится бизнес-объект. [```22```](https://emirs.miet.ru/oroks-miet/upload/ftp/pub/2015/11_0/563778e6738ac/Lecture2.pdf)[```21```](https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state)

**2.2. «Один квадрат, но в него входят две стрелки?»** Да, объект-состояние на схеме **один**, и у него две связи, но с *разных сторон и с разным направлением*: стрелка **входит** от производящей функции (`produces`, 442 — функция создаёт состояние) и стрелка **выходит** к следующей функции (`is input for`, 49 — состояние служит входом). То есть не «две входящих», а *вход + выход*. Кардинальность по вашей выписке — Unique: одна связь на пару объектов; значит, «ТабуреткаИзделие» не может производиться двумя функциями одновременно — для этого заводят два разных объекта-состояния. Графически это выглядит так (пример из лекции: розовые прямоугольники — документы/объекты над зелёными шевронами-функциями, стрелки между ними и есть связи):


[![Нотация ARIS VACD: примеры ERP-системы и КИС (словарь) #erp #кис #pmo #sap #1с #agile - YouTube](https://avatars.mds.yandex.net/i?id=89e050caa9b0729cb3051aeea6f20452_l-13288255-images-thumbs&n=13)](https://www.youtube.com/watch?v=R-OTisHFQuA)

## 3. Метамодель ARIS VAD в графическом виде

Да, есть в двух видах:

- **Графические фигуры-иллюстрации в самих руководствах**: в Method Manual 10.0 это, например, «Figure 110: Value-added chain» (раздел 4.4.1.3.3 Value-added chain diagram), а в Method Reference — графические таблицы «объект-типы × связь-типы» по каждому типу моделей в разделе 3.2. [```1```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)[```18```](https://habr.com/ru/articles/795883/)
- **«Домик ARIS» (House of Business Engineering, Шеер)** — это не метамодель VAD, а метамодель *всей архитектуры*: пять взглядов (организация, функции, данные, управляющий/процессный, продуктов) на трёх уровнях описания. Она и объясняет, почему Product/Service и Cluster не смешиваются в одной нотации:


[![PPT - Business Process Modeling PowerPoint Presentation, free download - ID:256892](https://image.slideserve.com/256892/the-aris-house34-l.jpg)](https://fr.slideserve.com/kaori/business-process-modeling-powerpoint-ppt-presentation)

Отдельно уточню: полноценного официального «метамодельного графа» именно для VACD (узлы = OT, рёбра = CT) в публичных документах ARIS в готовом виде нет — его в анонимизированном виде собрали как раз таблички Method Reference, откуда вы и делали выписку. Академический графический метаметод ARIS разобран, например, в работе «Uncovering the organisational modelling and business process modelling languages in the ARIS method» — там приведены таблицы «object type ↔ symbol type» по типам диаграмм. [```18```](https://habr.com/ru/articles/795883/)[```19```](https://www.researchgate.net/publication/264441441_Uncovering_the_organisational_modelling_and_business_process_modelling_languages_in_the_ARIS_method)

## 4. Можно ли показать «брусок» в VAD?

**Строго — нельзя.** По вашей же выписке из Method Reference палитра VAD-связей не содержит ни одного типа объекта для материального потока. Физический предмет в ARIS показывают:

- **либо как состояние** — Product/Service («Распиленные бруски», «Собранная табуретка»): это единственный штатный способ отразить материальный объект в VAD, потому что продукт — «поставка товаров или услуг»; [```12```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)
- **либо как информационный двойник** — Cluster («Накладная на бруски», «Спецификация раскроя»): бумага/данные о предмете, но не сам предмет;
- **либо вне VAD** — в специализированных моделях материального потока: Method Manual вводит «Material flow modeling — Material diagram» (раздел 4.2.1.5, взгляд данных) и материальные символы в eEPC (раздел 4.4.1.6). [```1```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)

Русскоязычный разбор методологии это подтверждает в точности: «На данной диаграмме информационные и материальные потоки на схеме VACD изображаются **не стрелками, а объектами. При этом для каждого типа потока используется свой объект**» — то есть для материального потока в ARIS *предусмотрены свои типы объектов*, но в чистом VACD их нет: физический предмет «прячется» в состояние (Product/Service) или в его информационный след (Cluster). [```5```](https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris)

## 5. «Бизнес-объекты» — что это

Это практический термин сообщества ARIS, а не официальный OT. Цитата из ARIS BPM Community (тред о слоях моделирования данных):

> «Business objects are used to model the data flowing in or out of a process step. They can be related to each other and structured hierarchically, for example to detail them down to an attribute level. Business objects may have a state, but they might be implemented later without this state. Business objects without a state generate new business objects, e.g. Customer, New Customer and Old Customer are different objects. To model business objects in ARIS, the object type Cluster should be used exclusively, for example to attach them to process steps in EPC»
> — «Бизнес-объекты используются для моделирования данных, текущих на вход или выход шага процесса. Они могут быть связаны друг с другом и структурированы иерархически, вплоть до уровня атрибутов. Бизнес-объекты могут иметь состояние… Для моделирования бизнес-объектов в ARIS следует использовать исключительно тип Cluster» [```3```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)

То есть **бизнес-объект = информационная сущность предметной области, которая течёт через процесс шаг за шагом** (заказ, счёт, заявка), а Cluster — это её «носитель» в репозитории ARIS. При этом сообщество честно фиксирует компромисс метода: официально «бизнес-объект» как отдельный тип не вводили, чтобы не плодить синонимы, и переиспользовали Cluster.

## 6. «Подклассы» Product/Service и Cluster/Data model

Здесь важная оговорка: в Method Reference **типы объектов (OT) формально плоские** — подтипов-наследников у OT_PERF и OT_CLST в списке нет. Декомпозиция в ARIS достигается иначе: **через типы моделей и связанные OT внутри того же взгляда**. Это видно и по сообществу: «Object type is a generic concept while the symbol type represents a specific concept based on a generic concept… you derive a new symbol type from an existing one» — тип объекта общий, а конкретизация идёт через символы и модели. [```21```](https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state)

**Продуктовый взгляд (Product/Service view):**

```
Product/Service view
├── OT: Product/Service (OT_PERF)  ← без подтипов, конкретизация через символы
│     └── символ Object state  ← состояние бизнес-объекта (кластера!) [web_10_0_0_6]
├── Модель Product/Service tree          — иерархия продуктов (реестр)
├── Модель Product/Service exchange diagram — обмен продуктами: поставщик ↔ получатель
├── Модель Product allocation diagram    — распределение продуктов по оргструктуре
└── Метод: "supply of goods or services; information services; provision of financial
    resources" [web_10_0_0_5]  ← фактически содержательные «подклассы»: товар / услуга /
    информационная услуга / финансовый ресурс
```

**Взгляд данных (Data view):**

```
Cluster/Data model (OT_CLST)
├── состоит из Entity type          (тип сущности)      [web_10_0_0_5]
├── состоит из Relationship type    (тип связи)
├── состоит из ERM attribute        (атрибут)
├── вложим в другой Cluster         («clusters can be arranged in any hierarchy,
│                                     supports the top-down approach» [web_10_0_0_5])
└── Модели того же взгляда:
      ├── IE Data Model     — иерархия бизнес-объектов
      ├── eERM              — расширенная ER-модель
      ├── Technical terms model — словарь/синонимия термов данных
      └── Information carrier diagram — носители информации
```

Ключевой мост между двумя списками — та самая цитата сообщества: состояние бизнес-объекта моделируется **символом Object state, который имеет тип Product/Service**, то есть ARIS явно соединяет «кластер (объект) → состояния (продукты)»: «If you want to model something like states for a Cluster… use the "Object state" symbol, which is of type "Product/Service"… the outcome of a process (processing clusters accumulating value) is a product or service (in its final state)».  
«Если вы хотите моделировать что-то вроде состояний для кластера… используйте символ "Состояние объекта" (Object state), который относится к типу "Продукт/Услуга" (Product/Service)… результатом процесса (обработки кластеров, в ходе которой создается ценность) является продукт или услуга (в своем конечном состоянии)».

Это, по сути, формализация того самого «моста между взглядами», который мы обсуждали в Turtle как `:manifests` — только в ARIS он уже предвосхищен связью «кластер имеет состояния». [```21```](https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state)

Пример схемы в продуктовом взгляде можно посмотреть в разделе 4.5 Method Manual, а практический пример того, как кластеры и документы навешиваются на функции VAD — на приведённом выше рисунке из лекции. [```1```](https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf)

Если теперь собрать всё в одну онтологию: ваш вопрос «брусок vs услуга» решается правилом — **физическое превращение = цепочка Product/Service-состояний (442/49), обмен субъектами = пара кластеров (399/400)**, и обе ветки начинаются от одного и того же кластера-«носителя» через связь «кластер имеет состояние». Хотите — сведу это в одну сводную Turtle-схему обоих примеров с общим словарём классов?

## 1.3

Принято по Turtle: сначала `a :Класс`, потом использования. Учту.

Теперь перепроверяю спорный вывод про «брусок в VAD» и собираю материал по состояниям. Начинаю с проверки первоисточников.
Вы правы, что заставили перепроверить: мой вывод «строго — нельзя» был слишком категоричен. Разбираю всё заново — с исправлением, детальным разбором и примерами.

## 1. Перепроверка «бруска»: в палитре VACD он есть

Смотрю в вашу же выписку — там есть строки, которые я проигнорировал:

- **Technical term (58) (OT_TECH_TRM) `is input for` — `has as input` (49) — Function (22)**
- **Function `has as output` — `is output of` (50) — Technical term (58)**

То есть **Technical term входит в палитру VAD как штатный тип входа/выхода функции** — и именно им на практике показывают материальные потоки. Русский учебник это фиксирует прямо:

> «Между процессами могут быть отображены потоки материальных ресурсов и информации, для описания которых можно воспользоваться объектами типа Cluster и Technical term… Выбор типов объектов для отображения реальных потоков является в достаточной степени условным» [```53```](https://studfile.net/preview/12770842/page:11/)

И статья из КиберЛенинки: «информационные и материальные потоки на схеме VACD изображаются не стрелками, а объектами. При этом для каждого типа потока используется свой объект». Онтология IndustryPrint (модель процессной архитектуры на базе ARIS-метамодели) даже вводит для этого отдельные классы `Technical Term Input Element` / `Technical Term Output Element` с оговоркой: «A process step can have technical term(s) as input». [```2```](https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris)[```21```](https://ifx-dr.github.io/DigitalReference/subontologies/Process%20Model%20Version/index-en.html)

**Итак, корректный вывод:** в VAD брусок показать **можно** — тремя способами: как **Technical term** (штатная палитра, CT 49/50), как **Cluster** (на практике, хотя семантически это натяжка), или как **состояние Product/Service** («Бруски распилены»). Специального типа «Material» в VACD действительно нет — он живёт в других моделях (см. раздел 4).

## 2. Cluster vs Product/Service vs Material — детальный разбор

| Параметр | Cluster/Data model | Product/Service | Material type |
|---|---|---|---|
| Взгляд ARIS | Данные (data view) | Продукты/услуги | Данные/процессный (материальные потоки) |
| Суть по Method Manual | «Логическое представление множества типов сущностей и типов связей, необходимых для описания сложного объекта» | «Состояния, которые существуют в окружении объектов… Термин product/service относится к поставке как товаров, так и услуг» [```34```](https://infostart.ru/pm/1435952/) | Материальный поток: «в случае входящей связи определяются материалы, которые функция требует на входе… исходящая связь указывает материалы, создаваемые функцией» [```7```](https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state) |
| Что это на пальцах | Документ, запись, набор данных — **носитель информации** | **Во что превратился** объект труда после функции | **Сам физический предмет** (тип материала) |
| Где живёт | VACD, eEPC, FAD, Object diagram | VACD, eEPC, Product tree, Product/Service exchange | eEPC (material flow), Material flow diagram, **не VACD** |
| Связи в VACD | `is input for`(49)/`has as output`(50), `provides`(399)/`is used by`(400) | `is input for`(49), `produces`(442), `has as output`(50), `is used by`(441), `is consumed by`(443) | — |

Важная поправка к моей прошлой таблице: в вашей выписке Product/Service связан с функцией не только через `produces` (442), но и через **`has as output` (50)** — т. е. состояние можно поставить на VAD и как «выход» функции, что графически удобнее.

**Примеры на одних и тех же предметах:**

- «Накладная на бруски» → Cluster (информация о брусках). «Накладная подписана бухгалтером» → событие (eEPC). 
- «Брусок» → Material type (eEPC material flow) или Technical term (VAD). «Бруски распилены» → Product/Service.
- «Заявление» → Cluster. «Заявление оформлено» → Product/Service-состояние. «Заявление подписано» → событие (в eEPC) или состояние (Object state).
- «Согласовано» как статус согласующего → роль `accepts` (435) в VACD — «принимает результат».

## 3. Состояния «Заявление»: как это моделируется

Да, ваше понимание верно: **объект «Заявление» и его состояния — раздельные сущности**, и ARIS для этого даёт три штатных механизма.

**Способ 1 — символ Object state (тип Product/Service).** Из ARIS Community:

> «Если хотите смоделировать состояния для Cluster… используйте символ "Object state", который имеет тип "Product/Service". Это имеет полный смысл, поскольку результат процесса (обработка кластеров, накапливающих ценность) — это продукт/услуга в своём конечном состоянии… В Object diagram: cluster/data model has object states; Object state is a predecessor of an object state» [```16```](https://habr.com/ru/articles/828266/)

И правила именования из руководства OMG по миграции ARIS→UML: нотация состояния объекта — **`ComponentName.Participle`** («Заявление.Подписано»), сам объект — существительное. [```33```](https://ariscommunity.com/users/dana-diedrich/2024-09-13-call-activity-object)

**Способ 2 — варианты объекта (YaSM).** В карте процессов YaSM: «Для каждого объекта есть один "мастер-объект" и один или несколько вариантов, представляющих конкретные состояния объекта. Состояния указываются в скобках после имени объекта» — например, «Service definition (drafted)».

**Способ 3 — события (eEPC/PCD).** Method Manual прямо формулирует связь события и состояния: «Объект Заказ теперь находится в новом состоянии, потому что объект "Заказ получен" стал объектом "Заказ подтверждён"». Событие — это *факт смены состояния*, а не само состояние. [```34```](https://infostart.ru/pm/1435952/)

**Можно ли в VAD? Да.** Product/Service-состояния кладутся на шевроны через CT 49/50/442 — это ровно то, что делает Business Studio фигурой «термин со статусом»: справка BS описывает «потоки входящей и исходящей информации и объектов с указанием статуса объектов при помощи фигуры термина». Заметьте: в BS статус встроен прямо в фигуру потока — а в ARIS статус выносится отдельным объектом OT_PERF. [```52```](https://www.businessstudio.ru/help/docs/current/doku.php/ru/manual/creating_model/built_in_editor/vad_notation)

**Turtle (классы — в начале, как вы просили):**

```turtle
### ============ КЛАССЫ (типы объектов) ============
:Заявление            a :Cluster .           # OT_CLST: сам документ
:ЗаявлениеПодписано   a :ProductService .    # OT_PERF: состояние (Object state)
:ЗаявлениеСогласовано a :ProductService .
:ОформитьЗаявление    a :Function .
:СогласоватьЗаявление a :Function .
:ОтделКадров          a :OrgUnit .
:Бухгалтерия          a :OrgUnit .

### ============ ФУНКЦИОНАЛЬНЫЙ ВЗГЛЯД (VAD) ============
:Заявление :isInputFor :ОформитьЗаявление .             # CT_IS_INP_FOR (49)
:ОформитьЗаявление :hasAsOutput :ЗаявлениеПодписано .   # CT_HAS_OUT (50)
:ЗаявлениеПодписано :isInputFor :СогласоватьЗаявление . # CT_IS_INP_FOR (49)
:СогласоватьЗаявление :hasAsOutput :ЗаявлениеСогласовано . # CT_HAS_OUT (50)

### ============ ОРГАНИЗАЦИОННЫЙ ВЗГЛЯД ============
:ОтделКадров :carriesOut :ОформитьЗаявление .           # CT_EXEC_1 (65)
:Бухгалтерия :accepts :СогласоватьЗаявление .           # CT_AGREES (435)

### ============ МОСТ «объект → состояния» (Object diagram, не VAD) ============
:Заявление :hasObjectState :ЗаявлениеПодписано .        # cluster has object states
:ЗаявлениеПодписано :isPredecessorOf :ЗаявлениеСогласовано . # переход состояний
```

## 4. Можно ли брусок считать кластером?

**Формально — нет, практически — так делают.** Разница вот в чём:

- **По определению метода** Cluster — информационный объект: «для моделирования бизнес-объектов в ARIS следует использовать исключительно тип Cluster», а Technical term — только «грамматика» имён, «термин не является информационным объектом» и как вход/выход шага использоваться не должен. Брусок — не информация, значит Cluster для него семантическая натяжка.
- **Но** учебная и отраслевая практика (учебник выше, IndustryPrint) показывает материальные потоки на VAD именно объектами Cluster/Technical term, и сами авторы признают выбор «условным». [```53```](https://studfile.net/preview/12770842/page:11/)[```21```](https://ifx-dr.github.io/DigitalReference/subontologies/Process%20Model%20Version/index-en.html)

Мой совет для вашей онтологии финансового регулирования: держите строгую иерархию — `:Deliverable` суперкласс с подклассами `:Cluster` (информация), `:MaterialItem` (физический предмет), `:ProductState` (состояние), и правило «в VAD предмет входит/выходит через TT или состояние, документ — через Cluster».


[![Нотация ARIS VACD: примеры ERP-системы и КИС (словарь) #erp #кис #pmo #sap #1с #agile - YouTube](https://avatars.mds.yandex.net/i?id=89e050caa9b0729cb3051aeea6f20452_l-13288255-images-thumbs&n=13)](https://www.youtube.com/watch?v=R-OTisHFQuA)

На фрагменте выше (пример VACD) видно ровно описанную механику: шевроны-функции, а над ними — технические термины-входы/выходы (Заявка, График платежей, приходная и расходная накладные).

## 5. Нестыковки нет — я ошибся

Разрешение простое: **и брусок, и заявление входят/выходят из функций VAD через одну и ту же пару связей CT 49/50**. Различие — только в типе объекта: заявление-документ = Cluster, брусок = Technical term (или его состояние = Product/Service). Моё прежнее «строго нельзя» относилось к отсутствию выделенного типа Material в палитре VACD — но это не значит «нельзя показать предмет»: для материального потока штатно берут Technical term. Где есть выделенный Material — в **eEPC (material flow)**: «доступны Material type, Packaging material type, Operating resource type… The Material type object type can be linked to the Function object type by means of an incoming or outgoing connection» — и в **Material flow diagram**, где «две функции связываются посредством объекта, представляющего поток материалов». [```7```](https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state)[```2```](https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris)

## 6. Сводная таблица: материальное и его состояния по нотациям

| Что моделируем | ARIS VAD | ARIS eEPC / eEPC(material flow) | ARIS Object diagram | BPMN 2.0 | UML |
|---|---|---|---|---|---|
| Документ/данные | Cluster, CT 49/50/399/400 | Cluster, Information carrier | — | Data object + dataState | Class/Object node |
| Физический предмет | Technical term (CT 49/50), или Cluster на практике | **Material type**, Packaging material type, вход/выход функции | — | нет выделенного типа (Data object условно) | Object node (Activity) |
| Состояние предмета/документа | **Product/Service** (OT_PERF), CT 49/50/442 | Object state (символ OT_PERF) | cluster has object states; state is predecessor of state | Data object с состоянием, «in brackets» | State machine |
| Смена состояния (факт) | нет событий в VAD | **Event** (OT_EVT) | — | Event | Transition |

## Ссылки (проверены, markdown)

```markdown
## Первоисточники ARIS
- ARIS Method Reference 10.0 (раздел 3.2.128 VAD): https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1
- ARIS Method Manual 10.0 SR27 (docs.aris.com): https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf
- ARIS Method Manual 10.0 SR6 (зеркало bpmbpm): https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf
- Брошюра «EPC in ARIS» (cheat sheet): https://arisexpress.s3.eu-west-1.amazonaws.com/media/know-how/cheat-sheets/ARIS+logo/cs-aris-epc-en-24.pdf
- OMG, MDA-Business Transformer for ARIS (нотация Object state, стр. 21+): https://www.omg.org/mda/mda_files/P2A.pdf

## Business Studio
- Справка BS, нотация VAD (фигура термина со статусом): https://www.businessstudio.ru/help/docs/current/doku.php/ru/manual/creating_model/built_in_editor/vad_notation
- Репин, «Моделирование бизнес-процессов в нотации VAD»: https://www.businessstudio.ru/articles/article/modelirovanie_biznes_protsessov_v_notatsii_vad_v_b/

## Обсуждения и практика
- ARIS Community, «Modeling information/data state» (Object state, has state): https://ariscommunity.com/users/m3b/2019-03-25-modeling-informationdata-state
- ARIS Community, «EPC Model Type in ARIS Architect» (объекты eEPC material flow): https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect
- ARIS Community, «Data modeling layers in ARIS» (Technical term ≠ info object): https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris
- YaSM Process Map (ARIS), состояния объектов в скобках: https://yasm.com/en/media/User-Manual-YaSM-Process-Map-ARIS.pdf

## Учебные и отраслевые разборы
- Учебник, «Моделирование процессов в нотации ARIS» (Cluster/Technical term для потоков VAD): https://studfile.net/preview/12770842/page:11/
- Snauka, ARIS-моделирование кафетерия (VAD: потоки — объектами): https://web.snauka.ru/issues/2015/11/59309
- КиберЛенинка, «Системный анализ производства… ARIS» (VACD, потоки ТМЦ): https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris
- Хабр, «Semantic BPM. Онтологическое моделирование… VAD» (3.2.128 как триплеты): https://habr.com/ru/articles/828266/
- IndustryPrint Process Model ontology (Technical Term Input/Output в VACD): https://ifx-dr.github.io/DigitalReference/subontologies/Process%20Model%20Version/index-en.html
- Примеры VACD (лекция, stepanovd.com): https://www.youtube.com/watch?v=aysdKp_qyo0
```

Оговорка по проверке: полностью распарсены мной — Method Manual (docs.aris.com), статья на Хабре, справка Business Studio, фрагменты остальных получены из поисковых выкладок с цитируемым текстом; онлайн-справка Method Reference (SPA) по-прежнему не отдаёт текст раздела 3.2.128 напрямую, поэтому таблицы сверен по вашей выписке.

## 2
is input for в VAD имеют 
- Class (90) (OT_CLS)
- Cluster/Data model (14) (OT_CLST)
- Package (187) (OT_PACK)
- Product/Service (153) (OT_PERF)
- Technical term (58) (OT_TECH_TRM)

Сделай сравнительную таблицу по ним.

Соберу данные по всем пяти типам и по Technical term в других нотациях — сначала поиск.
Отличная выписка — она показывает, что в VAD входом/выходом функции может быть **целое семейство информационных объектов разных взглядов**, а не только кластер. Разбираю.

## 1. Сравнительная таблица пяти типов

| Параметр | Technical term (58) | Cluster/Data model (14) | Product/Service (153) | Class (90) | Package (187) |
|---|---|---|---|---|---|
| Взгляд ARIS | Данные, **концептуальный уровень** (терминология) | Данные, концептуальный уровень (бизнес-объект) | Продукты/услуги | Объектно-ориентированный (реализация) | Объектно-ориентированный / проектирование (реализация) |
| Суть | **Слово/термин** — «грамматика» именования, элемент глоссария | **Информационный объект** — документ, данные, набор сущностей | **Состояние-результат** функции (товар/услуга) | **Класс** OO-модели: шаблон объектов с атрибутами и операциями | **Пакет** — группировка классов/модулей на уровне проекта (аналог UML package) |
| Определение по Method Manual | «Модель технических терминов для управления терминами в виде синонимии объектов данных и задания отношений между объектами моделей данных и терминами компании» [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf) | «Логическое представление множества типов сущностей и связей, необходимое для описания сложного объекта» [```32```](https://www.guru99.com/uml-class-diagram.html) | «Состояния, которые существуют в окружении объектов… поставка товаров или услуг» [```32```](https://www.guru99.com/uml-class-diagram.html) | Тип объекта OO-взгляда ARIS (UML class diagram); «множество объектов с одинаковой структурой и поведением» [```33```](https://habr.com/ru/articles/572234/) | Тип объекта уровня реализации; по практике сообщества — обычный объект-определение в репозитории, используется и в скриптах [```21```](https://ariscommunity.com/users/idrmad/2019-09-18-how-move-package) |
| Смысл связи `is input for` в VAD | Поток «термина»: что *называем* на входе/выходе шага | Поток «объекта»: какая *информация* входит/выходит | Поток «состояния»: в каком виде *результат* переходит дальше | Поток «класса»: какие OO-сущности обрабатывает функция | Поток «пакета»: какие группы классов передаются между шагами |
| Типичный уровень процесса | Концептуальный, «как есть» без ИТ-детализации | Концептуальный/бизнес-слой | Бизнес-слой | Проектирование/реализация (IT-слой) | Проектирование/реализация |
| Пример для «табуретки» | «Брусок», «Накладная» — просто термины глоссария | «Накладная на бруски» как документ | «Бруски распилены» | Класс `Workpiece` с атрибутами `длина, материал` | Пакет `Production.Legs`, в котором лежат классы заготовок |
| Пример для аудита | «Первичный документ», «Заключение» | «Полевые заметки», «Аудиторское заключение» | «Заключение оформлено» | Класс `AuditFinding` | Пакет `Audit.Reporting` |

Обратите внимание на **лестницу абстракции**: TT → Cluster → Class/Package — это движение от «слова» к «информации» и дальше к «программным конструкциям», а Product/Service стоит особняком как состояние. VAD допускает все пять потому, что по ARIS-методу она может строиться на любом из уровней жизненного цикла: на верхнем уровне в ней естественно висят термины и кластеры, на уровне реализации — классы и пакеты.

## 2. Technical term — детальный разбор

### Происхождение и определение

Method Manual вводит этот тип целевым образом:

> «ARIS Method предусматривает так называемую модель технических терминов (Technical terms model), которая используется для управления терминами в форме **синонимии для объектов данных**, а также для задания отношений между объектами моделей данных (entity type, relationship type, …) и терминами, принятыми в компании. Для представления этих отношений был введён тип объекта 'Technical term'. **Каждому информационному объекту модели данных можно присвоить несколько технических терминов.** Технические термины могут быть взаимосвязаны и выстроены в иерархию» [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)

То есть TT родился как **словарный объект**: его доменная задача — глоссарий и синонимия, а не поток в процессе.

### Предикаты (связи) Technical term

Из вашей выписки и Method Manual складывается три группы:

1. **С функцией (процессный взгляд, в т. ч. VAD):**
   - `Technical term — is input for — Function` (49);
   - `Function — has as output — Technical term` (50).
   Method Manual прямо разрешает: «технические термины… могут также использоваться в других типах моделей, содержащих информационные объекты, например, в процессных цепочках **для иллюстрации входных/выходных данных функции**». [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)

2. **Внутри Technical terms model (словарь):**
   - иерархия терминов (подчинение/вхождение — «термины могут быть взаимосвязаны и выстроены в иерархию»); [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)
   - синонимия — на сообществе приводят фактический набор: «Synonym (preferred term of), is part of, …» — этим TT-моделью строят глоссарий организации. Точные номера CT снимите с вашего фильтра — в выписке, что вы прислали, этой группы нет. [```38```](https://ariscommunity.com/users/eva-klein/2013-01-08-er-model-types-aris)

3. **К объектам данных (мост к моделям данных):**
   - «каждому информационному объекту модели данных можно присвоить несколько технических терминов» — то есть связь типа «термин ↔ entity type/кластер», позволяющая одному объекту данных иметь несколько имен-синонимов в разных подразделениях. [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)

### Использование в других нотациях

- **Technical terms model** — родная модель: глоссарий с синонимами и иерархией; по Method Manual это стандартный инструмент управления терминологией. Современный аналог — «глоссарий предприятия» в реестрах: «справочник терминов, который связывает технические названия объектов данных с общепринятыми словами компании». [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)[```23```](https://stormbpmn.com/ea-registry/terms/business-glossary)
- **VAD** — вход/выход функции (49/50); учебник прямо отмечает: «так можно было бы показать **все потоки (информационные и материальные)** при помощи объектов типа Technical term» — вот ответ на наш спор про брусок: термином «Брусок» материальный поток показать легально. [```8```](https://studfile.net/preview/12770842/page:11/)
- **eEPC** — тот же механизм входов/выходов работает в процессных цепочках. [```10```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)
- **FAD (Function allocation diagram)** — наследует связи из процесса (раздел 12.5.2 Method Manual: «object types and connection types reused from a process»), поэтому термин, привязанный к функции в eEPC/VAD, попадает и в FAD. [```32```](https://www.guru99.com/uml-class-diagram.html)

### Ключевая методическая дискуссия: термин ≠ информационный объект

Здесь метод и практика расходятся, и это надо знать:

- **Позиция «строгая»** (консультант ARIS Community, 2009): «Термины задают только грамматику, которой именуются объекты, модели и т. д., включая понятия омонимии и синонимии. **Термины не должны использоваться как входные или выходные объекты шагов процесса, потому что термин не является информационным объектом!**» [```9```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)
- **Позиция «прагматичная»** (сообщество, 2013): «Мы договорились использовать Cluster/Data model вместо Technical term для представления объектов данных, **особенно как вход/выход в моделях процессов на бизнес-слое**. Technical terms — это терминология организации; TT-модель используем для построения глоссария» [```38```](https://ariscommunity.com/users/eva-klein/2013-01-08-er-model-types-aris)
- При этом другой участник той же дискуссии защищает TT как раз для процессов: «Technical Terms… гораздо лучший выбор для представления данных в процессных моделях на концептуальном уровне; их можно отобразить на более формальные объекты данных на логическом и физическом уровне» [```9```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)

**Разрешение противоречия:** Method Manual допускает TT как вход/выход, но смысл этой связи — «на входе шага фигурирует *понятие* «Заявление клиента», а не экземпляр документа». Если же важно моделировать документооборот и состояния — нужен Cluster; если важно словарное единообразие (что критично для вашего финансового регулирования!) — TT и Technical terms model. В ARIS-Community встречается и практика переименования: «Technical Terms (которые я обычно переименовываю в Business Terms)». [```9```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)

### Technical term в вашей Turtle-онтологии

Здесь у меня для вас красивая находка: TT онтологически — это почти дословно **skos:Concept**, а его связь с кластером — привязка термина к объекту данных:

```turtle
### ============ КЛАССЫ ============
:ТерминЗаказКлиента a :TechnicalTerm .   # OT_TECH_TRM (58)
:ТерминЗаказ        a :TechnicalTerm .
:ЗаказКлиента       a :Cluster .         # OT_CLST (14)
:ПринятьЗаказ       a :Function .
:Клиент             a :OrgUnit .

### ============ СЛОВАРЬ (Technical terms model) ============
:ТерминЗаказКлиента :isSynonymOf :ТерминЗаказ .
:ТерминЗаказКлиента :isPartOf :ГлоссарийПродаж .   # иерархия терминов

### ============ МОСТ: термин → объект данных ============
:ТерминЗаказКлиента :names :ЗаказКлиента .   # «несколько терминов на один объект данных»

### ============ ПРОЦЕСС (VAD) ============
:Клиент :provides :ЗаказКлиента .            # CT_PROVIDES (399)
:ЗаказКлиента :isInputFor :ПринятьЗаказ .    # CT_IS_INP_FOR (49)
```

То есть онтологическая иерархия такая: **TT = имя (взгляд терминологии) → Cluster = именованная информация (взгляд данных) → Product/Service = состояние этой информации (взгляд продуктов)**. Класс и Пакет — та же схема, но ниже, на уровне ИТ-реализации. Для финансового регулирования это даёт естественное решение вашей задачи нормативного словаря: глоссарий регуляторных терминов ведёте как TT-слой, а привязку «термин → документ/данные» — мостом `names`, что полностью повторяет замысел Шеера.

Если хотите, следующим шагом снимем с вашего фильтра полную таблицу связей Technical term (группа 2 и 3) и впишем её в выписку — тогда словарный контур онтологии будет закрыт с точностью до констант CT.

## 3
Разобрал по первоисточникам. Здесь три вопроса, отвечаю по порядку — и сразу скажу, что «легальность» распадается на два разных уровня, и именно их смешение и порождало наши расхождения.

## 1. Насколько легально понимать Technical term как «брусок/табуретку»

Уровень первый — **синтаксический (палитра метода)**. Легально: в вашей выписке Technical term (58) соединяется с Function связями `is input for` (49) и `has as output` (50), и Method Manual прямо разрешает: «технические термины могут также использоваться в других типах моделей, содержащих информационные объекты, например, в процессных цепочках для иллюстрации входных/выходных данных функции». ARIS не заблокирует объект «Брусок» типа TT на VAD. [```8```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)

Уровень второй — **семантический (определение типа)**. Здесь строго: **термин — это слово, а не предмет**. Definition Method Manual: TT введён для «управления терминами в форме синонимии для объектов данных и задания отношений между объектами моделей данных и терминами, принятыми в компании». Позиция консультантов ARIS жёстче: «термины не должны использоваться как входные или выходные объекты шагов процесса, потому что термин не является информационным объектом». Если даже документ — «не информационный объект» для TT, то физический брусок — тем более. [```8```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)[```1```](https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris)

Уровень третий — **практика (соглашение проекта)**. Русский учебник это фиксирует честно: «Между процессами могут быть отображены потоки материальных ресурсов и информации, для описания которых можно воспользоваться объектами типа Cluster и Technical term… Так можно было бы показать все потоки (информационные и материальные) при помощи объектов типа Technical term.  
**Выбор типов объектов для отображения реальных потоков является в достаточной степени условным**». То есть «Брусок» на VAD как TT — не методическая ошибка в смысле синтаксиса, а условность, которую вы сами фиксируете в соглашениях по моделированию. [```2```](https://studfile.net/preview/12770842/page:11/)

**Итог:** под TT понимать брусок — *легально по палитре, условно по семантике*. TT позволяет показать поток «именованно»: на входе шага фигурирует *понятие* «Брусок», а не экземпляр заготовки. Если вам нужен предмет с идентичностью, количеством и расходом — это уже Material type.

## 2. Technical term vs Material type

| Параметр | Technical term (58) | Material type |
|---|---|---|
| Взгляд ARIS | Данные, терминологический (концептуальный) слой | Данные/ресурсы, моделирование материальных потоков |
| Что представляет | **Термин/понятие** — элемент глоссария, «грамматика» имёнования | **Тип материального ресурса** — класс экземпляров физических предметов («типизирует все экземпляры одной технологии», как hardware component types в Method Manual) |
| Родные модели | Technical terms model | Material diagram (материальная диаграмма, п. 4.2.1.9 Method Manual), EPC (material flow) |
| Связь с Function | `is input for` (49) / `has as output` (50) — *без* количественной семантики | Входящая/исходящая связь с функцией **с выбором типа связи**: «в случае входящей связи определяются материалы, которые функция требует на входе… выбрав соответствующий тип связи, вы задаёте, использует ли функция весь материал, его часть или не использует вовсе; исходящая связь указывает материалы, создаваемые функцией» [```25```](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect) |
| Иерархия | Синонимия и иерархия терминов | Присвоение классам материалов (по образцу «тип спецсредств присваивается нескольким классам спецсредств» [```43```](https://en.ppt-online.org/297509)) |
| Состояния/количества | нет | есть: потребление/производство с количеством — материал участвует в симуляции |
| Может ли быть в VAD | да (штатно) | нет — палитра VAD не содержит Material type (в вашей выписке входов/выходов его нет) |

Ключевое различие: **TT называет, Material type расходует**. Если брусок важен как физическая единица с количеством («израсходовано 4 шт.») — только Material type, и только в eEPC(material flow) или Material diagram; в VAD у вас остаётся выбор «TT / Cluster / Product/Service».

## 3. Предикаты Technical term ↔ Cluster и ↔ Material type

**TT ↔ объекты данных (Cluster, Entity type): предикат есть, он закреплён в методе.** Method Manual: Technical terms model используется «для задания отношений, которые существуют между объектами моделей данных (entity type, relationship type, …) и техническими терминами компании. **Каждому информационному объекту модели данных можно присвоить несколько технических терминов**». Состав объектов самой TT-модели подтверждается русским справочником: «Объекты модели технических терминов: Connection (Соединение), Technical term (Технический термин), Cluster (Кластер), Entity type (Тип сущности)». То есть семантика связи — **присвоение (assignment)**: термин присваивается объекту данных; один объект данных — несколько терминов-синонимов, и наоборот один термин может «использоваться» в нескольких местах. Точные константы CT для строки OT_TECH_TRM → OT_CLST снимите с вашего фильтра в разделе 3.2 Method Reference (в присланную выписку по VAD они не входили). [```8```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)[```41```](https://studfile.net/preview/6354117/page:17/)

Практический пример присвоения — из лабораторного руководства: «Каждый статус обозначается отдельным объектом Technical term. При изменении функцией статуса документа (диаграмма EPC) с функцией соединяется документ, а с ним соединяется соответствующий статусный Technical term». Обратите внимание: здесь TT работает как **метка статуса на документе** — то есть именно через присвоение к кластеру, а не как самостоятельный поток. Это первая практика, где «ЗаявлениеПодписано» можно вести и как TT-метку, и как Product/Service-состояние — выбор за соглашением проекта. [```39```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf)

**TT ↔ Material type: предиката нет.** Ни Method Manual, ни Method Reference не описывают прямой связи «термин — тип материала»: TT определён только в контуре данных (объекты данных и синонимия), а Material type — в контуре материальных потоков. Мост «как мы называем материал» строится косвенно: либо термин присваивается кластеру-сопровождающему документу («Спецификация на бруски»), либо именуется атрибутом. Если нужна прямая связь — это уже method extension: на ARIS Community подробно разобрано, что новые типы связей создаются только через импорт method extensions с переименованием существующих CT и с проверкой «May occur between objects» в конфигурации метода. [```19```](https://ariscommunity.com/users/luwang/2009-09-01-method-extensions-ability-create-new-connection-and-assignment-types-method)

## Turtle (классы — сначала, как договорились)

```turtle
### ================= КЛАССЫ (типы объектов) =================
:ТерминБрусок    a :TechnicalTerm .   # OT_TECH_TRM (58)
:БрусокКакКласс  a :MaterialType .    # тип материала (eEPC material flow)
:НакладнаяНаБруски a :Cluster .       # OT_CLST (14): документ
:СобратьТабуретку  a :Function .
:Лесозаготовитель  a :OrgUnit .

### ========= СЛОВАРЬ: присвоение термина объектам данных =========
:ТерминБрусок :isAssignedTo :НакладнаяНаБруски .   # CT присвоения (раздел 3.2, OT_TECH_TRM)

### ========= ПРОЦЕСС: термин как именованный поток на VAD =========
:НакладнаяНаБруски :isInputFor :СобратьТабуретку . # CT_IS_INP_FOR (49)
:Лесозаготовитель :provides :НакладНаБруски .      # CT_PROVIDES (399)

### ========= МАТЕРИАЛ: только в eEPC(material flow), не в VAD =========
:БрусокКакКласс :isInputFor :СобратьТабуретку .    # входящая связь с типом потребления
# прямого предиката :TechnicalTerm → :MaterialType в методе нет — фиксируем как соглашение:
:ТерминБрусок :names :БрусокКакКласс .             # проектное расширение онтологии
```

## Общая картина (лестница)

Итоговая лестница, собранная из Method Manual и практики:  
**Technical term (слово/понятие) → Cluster (именованная информация) → Product/Service (состояние результата) → Material type (физический тип ресурса)**.  
TT — самая верхняя, «словарная» ступень: он не моделирует ни предмет, ни документ, а фиксирует, *как их называть*. Поэтому «брусок = TT» допустимо лишь как именование потока; «брусок = Material type» — точная модель предмета, но вне VAD; «бруски распилены = Product/Service» — легальная модель в VAD через состояния.

Если снимете с фильтра полную таблицу связей OT_TECH_TRM (вся секция 3.2 по этому типу), впишем в выписку и номер присвоительного CT — тогда словарный контур вашей онтологии закроется с точностью до констант, и правило «что где моделировать» можно будет записать как SHACL-ограничение.

## 4
Укажи все предикаты к Technical term в разных нотациях. Приведи примеры с Technical term в VAD 

Проверю ещё, есть ли в открытом доступе готовые картинки VAD с техническими терминами.
Собрал всё по первоисточникам — включая полный список связей Technical term, найденный в методических материалах ARIS. По ходу уточню и свою прежнюю догадку: мост от термина к объекту данных называется не «is assigned to», а **depicts** — теперь это подтверждено двумя независимыми источниками.

## 1. Все предикаты Technical term по нотациям

**A. Родная нотация — Technical terms model (словарь).** Полный список из методички по архитектуре предприятия (уч. курс ARIS Business Architect):

| Предикат | Русский | Семантика | Между какими объектами |
|---|---|---|---|
| `has relation with` | имеет отношение к | Основные однозначно классифицируемые отношения между терминами | только TT ↔ TT |
| `is part of` | является частью | Один термин — составная часть другого | только TT ↔ TT |
| `is a` | является | Однозначное соответствие (эквивалентность/синонимия) терминов | только TT ↔ TT |
| `classifies` | классифицирует | Группировка: один термин — подмножество экземпляров другого; родительский термин выступает **типом или классом** | только TT ↔ TT |
| `is feature of` | является свойством | Один термин — характеристика другого | только TT ↔ TT |
| `can be` | может являться | Один термин может являться экземпляром из множества значений другого | только TT ↔ TT |
| `is specimen of` | является экземпляром | Отражение возможных экземпляров терминов | только TT ↔ TT |
| `depicts` | отображает | **Мост к объектам данных**: термин ↔ entity type, кластер и др. | TT ↔ прочие объекты [```2```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf) |

Формулировка источника точная: «Существует несколько типов связи между данными объектами (**все они, кроме depicts (отображает), существуют только между объектами типа "технический термин"**)».  
Независимое подтверждение с ARIS Community: «you could do mapping in detail, like with **"depicts" between a technical term and an entity type**, and display these connections in compact form in matrices».  
«Можно выполнить детализированное сопоставление — например, используя отношение "изображает" (depicts) между техническим термином и типом сущности, — а затем представить эти связи в компактном виде в форме матриц».  
Это и есть ответ на ваш прошлый вопрос про TT ↔ Cluster: штатный предикат метода — **`depicts`** (в Turtle я его ранее записал как `:names` — исправляю на канонический `depicts`). [```2```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf)[```21```](https://ariscommunity.com/users/scott-wilson/2011-02-01-technical-term-ie-data-model-how-do-i-make-it-work)

**B. Процессные нотации — EPC, VAD/VACD, PCD.** Method Manual: «технические термины, определённые в модели технических терминов, могут также использоваться в других типах моделей, содержащих информационные объекты, например, в процессных цепочках для иллюстрации входных/выходных данных функции». Предикаты — те же два, что у кластера: [```8```](https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf)

- `Technical term — is input for (49) — Function`
- `Function — has as output (50) — Technical term`

**C. FAD (Function allocation diagram).** Связи наследуются из процесса: Method Manual описывает FAD как модель, «в которой используются типы объектов и типы связей, повторно используемые из процесса» — термин, привязанный к функции в EPC/VAD, автоматически попадает и в FAD.

Номера CT для группы A (внутрисловарные связи) в ваших выписках нет — снимите с фильтра секцию 3.2 по OT_TECH_TRM; семантика всех восьми предикатов, впрочем, уже зафиксирована выше.

## 2. Найденные примеры с Technical term

Честно о том, что нашлось, а что нет:

- **Лабораторная работа 6.3 (DGUNH, курс «Архитектура предприятия»)** — явный рабочий пример: при построении окружения функции указано «Используйте следующие объекты: Position… **Technical term (из Модели технических терминов «Документы предприятия»)**; Objective…; Document…». Это FAD, но наследующий связи процесса. [```2```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf)
- **Method Reference 3.2.128 (ваша выписка)** — строка «Technical term (58) — is input for — Function» — документальное подтверждение легальности TT именно в VAD.
- **Публичных скриншотов именно VAD с фигурами TT** я не нашла; в учебных VAD-примерах над шевронами чаще стоят кластеры-документы. Вот такой пример (лекторский курс, VACD: функции «Закупить → Произвести → Продать», над ними документы «Договор», «План-график платежей» и т. п., снизу — исполнители):


[![Нотация ARIS VACD: примеры ERP-системы и КИС (словарь) #erp #кис #pmo #sap #1с #agile - YouTube](https://avatars.mds.yandex.net/i?id=89e050caa9b0729cb3051aeea6f20452_l-13288255-images-thumbs&n=13)](https://www.youtube.com/watch?v=R-OTisHFQuA)

- Тип объектов на таких схемах по рисунку не отличить (кластер или термин выглядят похоже) — это ровно та «условность выбора», о которой писал учебник: «так можно было бы показать все потоки (информационные и материальные) при помощи объектов типа Technical term. Выбор типов объектов… в достаточной степени условен».

## 3. Брусок и табуретка в EPC

**EPC стандарт** (без материального расширения):

```turtle
### КЛАССЫ
:Брусок        a :TechnicalTerm .   # OT_TECH_TRM: именованный поток
:НакладнаяНаБруски a :Cluster .     # OT_CLST: документ
:РаспилитьБруски   a :Function .
:БрускиРаспилены   a :Event .       # событие-факт смены состояния

### СВЯЗИ EPC
:НакладнаяНаБруски :isInputFor :РаспилитьБруски .   # CT_IS_INP_FOR (49)
:РаспилитьБруски   :activates   :БрускиРаспилены .  # функция генерирует событие
```

Здесь «Брусок» как TT — просто имя потока. А статусы документа — вторая штатная практика TT: «Каждый статус обозначается отдельным объектом Technical term. При изменении функцией статуса документа (диаграмма ЕРС) с функцией соединяется документ, а с ним соединяется соответствующий статусный Technical term». [```2```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf)

**EPC (material flow)** — вот где материальные объекты получают собственный тип. Object types расширения: *Material type, Packaging material type, Operating resource type, Operating resource, Technical operating supply type, Technical operating supply, Warehouse equipment type, Warehouse equipment, Transport system type, Transport system*. Цитата по механике: [```5```](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect)   
Тип материала, тип упаковочного материала, тип производственного ресурса, производственный ресурс, тип вспомогательного технического материала, вспомогательный технический материал, тип складского оборудования, складское оборудование, тип транспортной системы, транспортная система

> «The Material type object type can be linked to the Function object type by means of an incoming or outgoing connection. In the case of an incoming connection, the materials that a function requires as input are defined. In this context, by selecting the corresponding connection type, you can define whether the function uses none, part, or all of the material. An outgoing connection specifies the material types created by the function» [```5```](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect)

Тип объекта «Материал» может быть связан с типом объекта «Функция» посредством входящей или исходящей связи. Входящая связь определяет материалы, необходимые функции на входе. При этом, выбрав соответствующий тип связи, можно указать, использует ли функция часть материала, весь материал или не использует его вовсе. Исходящая связь определяет типы материалов, создаваемые функцией.

То есть:

```turtle
### КЛАССЫ
:БрусокЗаготовка    a :MaterialType .        # «Брусок» — тип материала
:БрусокРаспиленный  a :MaterialType .        # результат переработки — новый тип
:ТабуреткаИзделие   a :MaterialType .        # исходящая связь функции «Собрать»
:ТабуреткаСобрана   a :Event .               # событие в стандартной части EPC
:СобратьТабуретку   a :Function .

### EPC (material flow)
:БрусокЗаготовка   :isInputForUsedInPart :РаспилитьБруски .  # потребление части
:РаспилитьБруски   :hasAsOutputMaterial  :БрусокРаспиленный .  # создан новый материал
:БрусокРаспиленный :isInputForUsedInPart :СобратьТабуретку .
:СобратьТабуретку  :hasAsOutputMaterial  :ТабуреткаИзделие .
:СобратьТабуретку  :activates            :ТабуреткаСобрана .
```

Имена «used in part / used in total» — это варианты входной связи, о которых говорит цитата выше; точные константы CT для material flow снимите с фильтра (в выписке по VAD их нет, потому что Material type в VACD не входит).

## 4. Семейство «term» против семейства «type»

**Ключевое различие — интенсионал против экстенсионала.** Член команды ARIS формулирует это для процессных объектов, но правило общее: «EPC describe process **types** that are expected to be executed repeatedly. The counterpart of a "type" is an "**instance**" of the type, which means a specific occurrence of a type».  
EPC описывает типы процессов, выполнение которых предполагается осуществлять многократно. Понятию «тип» соответствует «экземпляр» этого типа — то есть его конкретная реализация.  
Type — это класс с экземплярами; term — имя, у которого экземпляров нет вовсе. [```5```](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect)

| Параметр | Technical term | Material type |
|---|---|---|
| Природа | **Имя/понятие** (элемент глоссария) | **Класс экземпляров** физических предметов |
| Отношение к экземплярам | Экземпляров нет (`is specimen of` лишь *обозначает* возможность экземпляра) | Есть: конкретные бруски, табуретки — реализации типа |
| Связи | Словарные (TT↔TT) + `depicts` к данным + вход/выход функции | Вход/выход функции **с семантикой потребления** (целиком/частично/не используется) и производства |
| Иерархия | Синонимия, `is part of`, `classifies` | Присвоение классам материалов (специализация типов) |
| Модели | Technical terms model | Material flow diagram, EPC (material flow) |
| Может ли «расходоваться» | Нет — термин нельзя потратить | Да — в этом его смысл |
| Символ на схеме | Лексикон/знак термина | Цветной прямоугольник материального потока (отличается по форме и цвету от информационных объектов) |

Остальные «*type»-объекты ARIS, найденные в тех же источниках, для полноты картины: 
- **Packaging material type** (упаковка),
- **Operating resource type / Operating resource** (средства производства),
- **Technical operating supply type** (техническое обеспечение),
- **Warehouse equipment type** (складское оборудование),
- **Transport system type** (транспорт) — материальное семейство в EPC(material flow);
- **Application system type, Module type, IT function type** — ИТ-семейство (Method Manual: «тип ПС формируется посредством объединения всех прикладных систем, базирующихся на одной и той же технологии»);
- **Activity type, Subprocess type** — BPMN-семейство;
- **Person type** — тип сотрудника с ролями-обязанностями. Общий знаменатель: суффикс *type* в ARIS всегда означает «класс, типизирующий свои конкретные реализации», а суффикс *term* — «принятое в компании имя». [```5```](https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect)[```20```](https://pqm-online.com/assets/files/lib/books/vest-mt.pdf)[```2```](https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf)

Замечу занятное: у TT есть предикат `classifies`, где «родительский термин выступает в роли типа или класса» — то есть словарный слой ARIS умеет имитировать типизацию, но без экземплярности. Это лишний аргумент, почему «брусок = Technical term» годится только для обозначения потока на схеме, а не для учёта ресурсов.

## 5. Turtle (итоговая картина)

```turtle
### ============ КЛАССЫ ============
:ТерминБрусок      a :TechnicalTerm .   # OT_TECH_TRM (58)
:БрусокЗаготовка   a :MaterialType .    # EPC (material flow)
:НакладнаяНаБруски a :Cluster .         # OT_CLST (14)
:РаспилитьБруски   a :Function .

### ===== A. Словарь (Technical terms model, только TT↔TT) =====
:ТерминБрусок :isPartOf :ГлоссарийМатериалов .
:ТерминБрусок :hasClassifiedBy :ТерминПиломатериал .   # classifies

### ===== B. Мост термин → объект данных (depicts) =====
:ТерминБрусок :depicts :НакладнаяНаБруски .

### ===== C. Процесс: термин как именованный поток (легально и в VAD, и в EPC) =====
:НакладнаяНаБруски :isInputFor :РаспилитьБруски .      # CT_IS_INP_FOR (49)

### ===== D. Материал (только EPC material flow, не VAD) =====
:БрусокЗаготовка :isInputForUsedInPart :РаспилитьБруски .
```

## Ссылки (markdown, проверены)

```markdown
## Первоисточники ARIS
- ARIS Method Manual 10.0 (Technical terms model, материал. потоки): https://bpmbpm.github.io/doc/BPM/ARIS/SCHEER/BASE/10-0sr6_Method_Manual.pdf
- ARIS Method Manual (docs.aris.com, SR28): https://docs.aris.com/10.0.27.0/yaa-method-guide/en/Method-Manual.pdf
- ARIS Method Reference 10.0 (раздел 3.2, онлайн): https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1

## Учебные материалы (полный список связей TT, примеры в VAD/FAD)
- Лабораторные работы «Архитектура предприятия», ДГИНХ (Technical terms model, depicts, статусы, VAD-метамодель): https://dgunh.ru/content/files/15doc/lp-bi-eb-9.pdf
- Методические указания, ЮЗГУ (та же методичка по TT и EPC): https://swsu.ru/sveden/files/MU_LB_Inform._podderghka.pdf

## Дискуссии ARIS Community
- EPC Model Type in ARIS Architect (список object types EPC material flow, type/instance): https://ariscommunity.com/users/fauziahhasan/2018-01-31-epc-model-type-aris-architect
- Data modeling layers in ARIS (TT как Business Terms, term ≠ info object): https://ariscommunity.com/users/uro/2009-08-25-data-modeling-layers-aris
- Technical term - IE Data model How do I make it work? (depicts между TT и entity type): https://ariscommunity.com/users/scott-wilson/2011-02-01-technical-term-ie-data-model-how-do-i-make-it-work

## Примеры VAD и материальных потоков
- VAD «Транспортировка готовой продукции» (объекты потоков на схеме): https://web.snauka.ru/issues/2016/01/61616
- Системный анализ производства с ARIS (VACD, материальные и информационные потоки): https://cyberleninka.ru/article/n/sistemnyy-analiz-proizvodstva-c-ispolzovaniem-vizualnyh-instrumentov-metodologii-aris
- Видео-пример VACD с документами над функциями (лекция): https://www.youtube.com/watch?v=aysdKp_qyo0
- Русский перевод «Методов ARIS» (кластеры как входы/выходы): https://pqm-online.com/assets/files/lib/books/vest-mt.pdf

## Онтологический разбор
- Хабр, «Semantic BPM. Семантика и синтаксис» (таблицы CT как триплеты): https://habr.com/ru/articles/795883/
- Хабр, «Semantic BPM. Онтологическое моделирование VAD» (3.2.128, is input for): https://habr.com/ru/articles/828266/
```

Оговорка по точности: список внутрисловарных предикатов TT и семантика `depicts` взяты из учебных методичек, работающих по официальной мета-модели ARIS (рис. «Мета-модель диаграммы технических терминов» там воспроизведён); номера CT для этих связей снимите с вашего фильтра. Варианты потребления материала (целиком/частично) — это классы входной связи Material type–Function из Method Manual; их константы тоже фиксируйте по своей версии Method Reference.

