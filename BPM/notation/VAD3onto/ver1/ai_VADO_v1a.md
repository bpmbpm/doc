## 1 
https://chat.deepseek.com/a/chat/s/7b1243ad-6817-4eaa-b33e-57a117e911b6  
Ограничения кардинальности  
Оставь только для Ограничение на свойство «имеетРодителя» (остальные без кардинальности )

В примерах используй не более одного предиката одного типа (один Tool, один MAndIResource и т.п.), кроме того, гвозди - это материалы, т.е. Input (они расходуются). В MAndIResource - M не материал, а материальный ресурс, которые не изменяется (не расходуется) в ходе процесса. Укажи это уточнение в тексте. 

TBOX нужно разбить на две части, на два файла. В первом общая \ базовая часть с формализацией МетаМодели (см. рис. Рис. 1 Process.VAD (VADO version 0.1)). Вторая часть (условно прикладная) формализует уже Типы изделий, документов и т.п. Т.е. # ===== Типология «Предмет»:, и # ===== Типология «Документ»: 

В конце дай небольшую справку про сочетание TBox (это онтология) и Abox как базы знаний (со ссылками на иллюстрированные источники). 

В mermaid у тебя образуются названия, вставляй разделители.  
Если есть подобные описания (схожие онтологии или примеры), то приведи на них ссылки.   

Ниже — доработанная спецификация **VADO v0.1** с учётом всех уточнений: оставлено единственное ограничение кардинальности для `имеетРодителя`, TBOX разделён на два файла, уточнена семантика `M&I-resource` (неизменяемый ресурс) vs `Input` (расходуемый материал), исправлены Mermaid-диаграммы, добавлена справка о TBox/ABox и ссылки на близкие онтологии.

---

## 1. Уточнение: `Input` (материал) vs `M&I-resource` (неизменяемый ресурс)

Ключевое различие — **изменяется ли объект в ходе процесса**:

| Аспект | `Input` (материал) | `M&I-resource` (ресурс) |
|---|---|---|
| **Изменяется / расходуется?** | Да — преобразуется или расходуется | Нет — остаётся в том же состоянии |
| **Роль** | «Сырьё» для преобразования | Средство/условие выполнения |
| **Пример** | Гвозди, доска, заявление клиента | Столяр, стамеска, регламент, СЭД |
| **Сторона блока IDEF0** | Слева (I) | Снизу (M) |
| **Тип в VADO** | `:Input` | `:MAndIResource` |

Это соответствует стандартному определению IDEF0: «input» — то, что **трансформируется** в выход, а «resource» — то, что **используется** для обеспечения трансформации, но само не преобразуется. Аналогично в Sparx Systems: информация/ресурс, связанный с процессом, **не потребляется** в ходе обработки, а «input» **потребляется** (например, заказы клиентов используются один раз).

**Следствие для примеров:** гвозди и доска — это `Input` (они расходуются), а не `M&I-resource`. В `M&I-resource` остаются только **неизменяемые** ресурсы: столяр, стамеска, регламент, СЭД.

---

## 2. Блок ограничений кардинальности (только `имеетРодителя`)

В VADO v0.1 сохраняется **единственное** ограничение кардинальности — на свойство `:имеетРодителя`:

```turtle
# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ =====
:RestrParentMax1 a owl:Restriction ;                          # Именованный класс ограничения
    owl:onProperty :имеетРодителя ;                           # Ограничение на свойство «имеетРодителя»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ; # Не более 1 значения
    owl:onClass :ProcessT ;                                   # Значение должно быть типа ProcessT
    rdfs:comment "У процесса не более одного родителя (superProcess)."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .                  # ProcessT подчиняется этому ограничению
```

**Подробное описание:**

- `owl:Restriction` — именованный класс ограничения (не blank node, чтобы избежать анонимных узлов).
- `owl:onProperty :имеетРодителя` — ограничение применяется к свойству «имеетРодителя».
- `owl:maxQualifiedCardinality "1"` — **не более одного** значения (0 или 1). Это ключевое отличие от `maxCardinality`: qualified-вариант проверяет не только количество, но и тип значений.
- `owl:onClass :ProcessT` — значения должны принадлежать классу `:ProcessT`. Если у процесса есть родитель, он обязан быть процессом.
- `:ProcessT rdfs:subClassOf :RestrParentMax1` — все экземпляры `ProcessT` автоматически подпадают под это ограничение.

**Семантика:** у процесса может не быть родителя (корневой процесс) или быть ровно один родитель, но не более. Это соответствует разделу 5.2 [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md), где указано: «Process имеет ровно одного Родителя… кратность 1».

**Остальные свойства** (`имеетРебенка`, `имеетПоследующий`, `имеетПредыдущий`, `заимствует`, `заимствован`, I/O и Resource-связи) **не имеют** явных ограничений кардинальности в VADO v0.1 — это осознанное упрощение.

---

## 3. TBOX, файл 1: базовая метамодель (VADO_Meta.ttl)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс онтологии VADO
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .    # RDF
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .              # XSD

# ===== ОБЪЯВЛЕНИЕ ОНТОЛОГИИ =====
:VADO_Meta a owl:Ontology ;                                     # Мета-онтология (базовая часть)
    rdfs:label "VADO v0.1 MetaModel"@en ;
    rdfs:comment "Базовая метамодель VAD-представления процесса."@ru .

# ===== БАЗОВЫЕ КЛАССЫ =====
:ProcessT a owl:Class ;                                         # Класс «Процесс» (ProcessType)
    rdfs:label "ProcessType" ;
    rdfs:comment "Процесс (функция) в VAD-представлении."@ru .

:ObjectT a owl:Class ;                                          # Класс «Объект» (ObjectType)
    rdfs:label "ObjectType" ;
    rdfs:comment "Объект, участвующий в VAD-представлении."@ru .

:ProcessT owl:disjointWith :ObjectT .                           # ProcessT и ObjectT взаимоисключающие

# ===== СЛОТЫ ObjectT (роли в VAD-виде) =====
:Input a owl:Class ; rdfs:subClassOf :ObjectT ;                 # Вход (расходуемый материал)
    rdfs:label "Input" ; rdfs:comment "Вход процесса (преобразуемый/расходуемый объект)."@ru .
:Output a owl:Class ; rdfs:subClassOf :ObjectT ;                # Выход (результат)
    rdfs:label "Output" ; rdfs:comment "Выход процесса (результат)."@ru .
:MAndIResource a owl:Class ; rdfs:subClassOf :ObjectT ;         # M&I-resource (неизменяемый ресурс)
    rdfs:label "M&I-resource" ; rdfs:comment "Материальный или информационный ресурс, не изменяющийся в ходе процесса."@ru .
:Role a owl:Class ; rdfs:subClassOf :ObjectT ;                  # Role (исполнитель)
    rdfs:label "Role" ; rdfs:comment "Исполнитель (роль)."@ru .
:Tool a owl:Class ; rdfs:subClassOf :ObjectT ;                  # Tool (инструмент)
    rdfs:label "Tool" ; rdfs:comment "Инструмент (средство выполнения)."@ru .

# ===== ГРУППА I/O =====
:являетсяВходом a owl:ObjectProperty ;                          # Объект является входом процесса
    rdfs:domain :Input ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетВход ; rdfs:label "являетсяВходом" .
:имеетВход a owl:ObjectProperty ;                               # Процесс имеет вход
    rdfs:domain :ProcessT ; rdfs:range :Input ; rdfs:label "имеетВход" .

:являетсяВыходом a owl:ObjectProperty ;                         # Объект является выходом процесса
    rdfs:domain :Output ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетВыход ; rdfs:label "являетсяВыходом" .
:имеетВыход a owl:ObjectProperty ;                              # Процесс имеет выход
    rdfs:domain :ProcessT ; rdfs:range :Output ; rdfs:label "имеетВыход" .

# ===== ГРУППА RESOURCE =====
:являетсяРесурсом a owl:ObjectProperty ;                        # M&I-resource является ресурсом процесса
    rdfs:domain :MAndIResource ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетРесурс ; rdfs:label "являетсяРесурсом(M&I)" .
:имеетРесурс a owl:ObjectProperty ;                             # Процесс имеет ресурс
    rdfs:domain :ProcessT ; rdfs:range :MAndIResource ; rdfs:label "имеетРесурс(M&I)" .

:являетсяИсполнителем a owl:ObjectProperty ;                    # Role является исполнителем процесса
    rdfs:domain :Role ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетИсполнителя ; rdfs:label "являетсяИсполнителем" .
:имеетИсполнителя a owl:ObjectProperty ;                        # Процесс имеет исполнителя
    rdfs:domain :ProcessT ; rdfs:range :Role ; rdfs:label "имеетИсполнителя" .

:являетсяИнструментом a owl:ObjectProperty ;                    # Tool используется процессом
    rdfs:domain :Tool ; rdfs:range :ProcessT ;
    owl:inverseOf :используетИнструмент ; rdfs:label "являетсяИнструментом" .
:используетИнструмент a owl:ObjectProperty ;                    # Процесс использует инструмент
    rdfs:domain :ProcessT ; rdfs:range :Tool ; rdfs:label "используетИнструмент" .

# ===== ГРУППА HIERARCHY =====
:имеетРодителя a owl:ObjectProperty ;                           # Процесс имеет родителя
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетРебенка ; rdfs:label "имеетРодителя" .
:имеетРебенка a owl:ObjectProperty ;                            # Процесс имеет ребёнка (подпроцесс)
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ; rdfs:label "имеетРебенка" .

# ===== ГРУППА WORKFLOW =====
:имеетПоследующий a owl:ObjectProperty ;                        # Процесс имеет следующий
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетПредыдущий ; rdfs:label "имеетПоследующий" .
:имеетПредыдущий a owl:ObjectProperty ;                         # Процесс имеет предыдущий
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ; rdfs:label "имеетПредыдущий" .

# ===== ГРУППА ADOPT =====
:заимствует a owl:ObjectProperty ;                              # Процесс заимствует другой процесс
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :заимствован ; rdfs:label "заимствует" .
:заимствован a owl:ObjectProperty ;                             # Процесс заимствован другим
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ; rdfs:label "заимствован" .

# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ (только для имеетРодителя) =====
:RestrParentMax1 a owl:Restriction ;                            # Именованный класс ограничения
    owl:onProperty :имеетРодителя ;                             # Свойство «имеетРодителя»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;   # Не более 1 значения
    owl:onClass :ProcessT ;                                     # Значение типа ProcessT
    rdfs:comment "У процесса не более одного родителя."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .                    # ProcessT подчиняется ограничению
```

### Схема для файла 1 (Mermaid, с разделителями)

```mermaid
flowchart TB
    subgraph IO["Группа I/O"]
        IN["Input (ObjectT)"]
        OUT["Output (ObjectT)"]
    end

    subgraph RES["Группа Resource"]
        MI["M&I-resource (ObjectT)"]
        ROLE["Role (ObjectT)"]
        TOOL["Tool (ObjectT)"]
    end

    subgraph HIER["Группа Hierarchy"]
        SUP["superProcess (ProcessT)"]
        SUB["subProcess (ProcessT)"]
    end

    subgraph EXT["Группа Adopt"]
        ESUP["externalSuperProcess (ProcessT)"]
        ESUB["externalSubProcess (ProcessT)"]
    end

    subgraph WF["Группа Workflow"]
        PREV["previousProcess (ProcessT)"]
        NEXT["nextProcess (ProcessT)"]
    end

    PROC["Process [currentProcess] (ProcessT)<br/>Свойства: id, label и т.п."]

    IN -->|"1: являетсяВходом / имеетВход"| PROC
    PROC -->|"2: имеетВыход / являетсяВыходом"| OUT
    MI -->|"3: являетсяРесурсом(M&I) / имеетРесурс(M&I)"| PROC
    ROLE -->|"4: являетсяИсполнителем / имеетИсполнителя"| PROC
    TOOL -->|"5: являетсяИнструментом / используетИнструмент"| PROC
    SUP -->|"6: имеетРебенка / имеетРодителя"| PROC
    PROC -->|"7: имеетРодителя / имеетРебенка"| SUB
    PREV -->|"8: имеетПоследующий / имеетПредыдущий"| PROC
    PROC -->|"9: имеетПоследующий / имеетПредыдущий"| NEXT
    PROC -.->|"10: заимствован / заимствует"| ESUP
    PROC -.->|"11: заимствует / заимствован"| ESUB
```

### RDF-граф файла 1 (классы и взаимоисключения)

```mermaid
flowchart TB
    ProcessType["ProcessType"]
    ObjectType["ObjectType"]
    Input["Input"]
    Output["Output"]
    MAndI["M&I-resource"]
    Role["Role"]
    Tool["Tool"]

    Input -->|rdfs:subClassOf| ObjectType
    Output -->|rdfs:subClassOf| ObjectType
    MAndI -->|rdfs:subClassOf| ObjectType
    Role -->|rdfs:subClassOf| ObjectType
    Tool -->|rdfs:subClassOf| ObjectType

    ProcessType -.->|owl:disjointWith| ObjectType
```

**RDF-граф обратных свойств:**

```mermaid
flowchart LR
    P1["являетсяВходом"] <-->|owl:inverseOf| P1i["имеетВход"]
    P2["являетсяВыходом"] <-->|owl:inverseOf| P2i["имеетВыход"]
    P3["являетсяРесурсом(M&I)"] <-->|owl:inverseOf| P3i["имеетРесурс(M&I)"]
    P4["являетсяИсполнителем"] <-->|owl:inverseOf| P4i["имеетИсполнителя"]
    P5["являетсяИнструментом"] <-->|owl:inverseOf| P5i["используетИнструмент"]
    P6["имеетРодителя"] <-->|owl:inverseOf| P6i["имеетРебенка"]
    P7["имеетПоследующий"] <-->|owl:inverseOf| P7i["имеетПредыдущий"]
    P8["заимствует"] <-->|owl:inverseOf| P8i["заимствован"]
```

---

## 4. TBOX, файл 2: прикладная типология (VADO_Applied.ttl)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# ===== ОБЪЯВЛЕНИЕ ОНТОЛОГИИ =====
:VADO_Applied a owl:Ontology ;                                  # Прикладная онтология (типы объектов)
    rdfs:label "VADO v0.1 Applied"@en ;
    rdfs:comment "Прикладная часть: типы предметов и документов."@ru ;
    owl:imports :VADO_Meta .                                    # Импортирует базовую метамодель

# ===== ТИПОЛОГИЯ «ПРЕДМЕТ» =====
:Predmet a owl:Class ; rdfs:subClassOf :ObjectT ;               # Класс «Предмет» — подкласс ObjectT
    rdfs:label "Предмет" ; rdfs:comment "Материальный объект."@ru .
:Zagotovka a owl:Class ; rdfs:subClassOf :Predmet ;             # «Заготовка» — состояние предмета
    rdfs:label "Заготовка" ; rdfs:comment "Предмет в состоянии заготовки."@ru .
:Izdelye a owl:Class ; rdfs:subClassOf :Predmet ;               # «Изделие» — состояние предмета
    rdfs:label "Изделие" ; rdfs:comment "Предмет в состоянии изделия."@ru .
:Zagotovka owl:disjointWith :Izdelye .                          # Заготовка и Изделие взаимоисключающие

# ===== ТИПОЛОГИЯ «ДОКУМЕНТ» =====
:Document a owl:Class ; rdfs:subClassOf :ObjectT ;              # Класс «Документ» — подкласс ObjectT
    rdfs:label "Документ" ; rdfs:comment "Документ."@ru .
:ShablonDokumenta a owl:Class ; rdfs:subClassOf :Document ;     # «ШаблонДокумента» — состояние документа
    rdfs:label "ШаблонДокумента" ; rdfs:comment "Документ в состоянии шаблона."@ru .
:PodpisannyDokument a owl:Class ; rdfs:subClassOf :Document ;   # «ПодписанныйДокумент» — состояние документа
    rdfs:label "ПодписанныйДокумент" ; rdfs:comment "Документ в состоянии подписанного."@ru .
:ShablonDokumenta owl:disjointWith :PodpisannyDokument .        # Шаблон и Подписанный взаимоисключающие
```

### Схема для файла 2 (RDF-граф классов)

```mermaid
flowchart TB
    ObjectType["ObjectType"]
    Predmet["Предмет"]
    Document["Документ"]
    Zagotovka["Заготовка"]
    Izdelye["Изделие"]
    Shablon["ШаблонДокумента"]
    Podpis["ПодписанныйДокумент"]

    Predmet -->|rdfs:subClassOf| ObjectType
    Document -->|rdfs:subClassOf| ObjectType
    Zagotovka -->|rdfs:subClassOf| Predmet
    Izdelye -->|rdfs:subClassOf| Predmet
    Shablon -->|rdfs:subClassOf| Document
    Podpis -->|rdfs:subClassOf| Document

    Zagotovka -.->|owl:disjointWith| Izdelye
    Shablon -.->|owl:disjointWith| Podpis
```

---

## 5. ABOX-пример 1: изготовление табуретки (с учётом уточнения)

**Важно:** гвозди и доска — это `Input` (расходуются), а `M&I-resource` — только неизменяемые ресурсы (столяр, стамеска).

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS для label

# ===== ПРОЦЕССЫ =====
:proc_furniture_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01 (родительский)
    rdfs:label "Произвести мебель" ;
    :имеетРебенка :proc_stool_01 .

:proc_stool_01 a :ProcessT ;                                    # Создание экземпляра ProcessT №01 (текущий)
    rdfs:label "Изготовить табуретку" ;
    :имеетРодителя :proc_furniture_01 ;
    :имеетПоследующий :proc_paint_01 ;
    :имеетПредыдущий :proc_cut_01 .

:proc_cut_01 a :ProcessT ;                                      # Создание экземпляра ProcessT №01 (предыдущий)
    rdfs:label "Распилить заготовку" ;
    :имеетПоследующий :proc_stool_01 .

:proc_paint_01 a :ProcessT ;                                    # Создание экземпляра ProcessT №01 (следующий)
    rdfs:label "Покрасить табуретку" ;
    :имеетПредыдущий :proc_stool_01 .

:proc_ext_super_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01 (внешний super)
    rdfs:label "Производство корпусной мебели" ;
    :заимствует :proc_stool_01 .

:proc_ext_sub_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01 (внешний sub)
    rdfs:label "Проверка качества" ;
    :заимствован :proc_stool_01 .

# ===== ВХОД (РАСХОДУЕМЫЕ МАТЕРИАЛЫ) =====
:doska_01 a :Zagotovka, :Input ;                                # Экземпляр Zagotovka №01 + Input (доска расходуется)
    rdfs:label "Доска 40×200×2000" ;
    :являетсяВходом :proc_stool_01 .

:gvozdi_01 a :Input ;                                           # Экземпляр Input №01 (гвозди расходуются)
    rdfs:label "Гвозди 3×50" ;
    :являетсяВходом :proc_stool_01 .

# ===== ВЫХОД (РЕЗУЛЬТАТ) =====
:taburetka_01 a :Izdelye, :Output ;                             # Экземпляр Izdelye №01 + Output
    rdfs:label "Табуретка складная" ;
    :являетсяВыходом :proc_stool_01 .

# ===== НЕИЗМЕНЯЕМЫЕ РЕСУРСЫ (M&I-resource) =====
:kley_01 a :MAndIResource ;                                     # Экземпляр MAndIResource №01 (клей как ресурс)
    rdfs:label "Клей ПВА" ;
    :являетсяРесурсом :proc_stool_01 .

# ===== ИСПОЛНИТЕЛЬ =====
:stolyar_01 a :Role ;                                           # Экземпляр Role №01
    rdfs:label "Столяр" ;
    :являетсяИсполнителем :proc_stool_01 .

# ===== ИНСТРУМЕНТ =====
:stameska_01 a :Tool ;                                          # Экземпляр Tool №01
    rdfs:label "Стамеска" ;
    :являетсяИнструментом :proc_stool_01 .
```

### Схема ABOX 1 (Mermaid)

```mermaid
flowchart TB
    PF["proc_furniture_01 : ProcessType"]
    PS["proc_stool_01 : ProcessType"]
    PC["proc_cut_01 : ProcessType"]
    PP["proc_paint_01 : ProcessType"]
    PES["proc_ext_super_01 : ProcessType"]
    PEB["proc_ext_sub_01 : ProcessType"]

    D["doska_01 : Zagotovka, Input"]
    G["gvozdi_01 : Input"]
    T["taburetka_01 : Izdelye, Output"]
    K["kley_01 : M&I-resource"]
    S["stolyar_01 : Role"]
    ST["stameska_01 : Tool"]

    PF -->|"имеетРебенка"| PS
    PC -->|"имеетПоследующий"| PS
    PS -->|"имеетПоследующий"| PP
    PS -->|"имеетПредыдущий"| PC
    PS -->|"имеетРодителя"| PF
    PES -->|"заимствует"| PS
    PEB -->|"заимствован"| PS

    D -->|"являетсяВходом"| PS
    G -->|"являетсяВходом"| PS
    PS -->|"имеетВыход"| T
    K -->|"являетсяРесурсом"| PS
    S -->|"являетсяИсполнителем"| PS
    ST -->|"являетсяИнструментом"| PS
```

### RDF-граф ABOX 1

```mermaid
flowchart LR
    PF["proc_furniture_01 : ProcessType"]
    PS["proc_stool_01 : ProcessType"]
    PC["proc_cut_01 : ProcessType"]
    PP["proc_paint_01 : ProcessType"]
    PES["proc_ext_super_01 : ProcessType"]
    PEB["proc_ext_sub_01 : ProcessType"]
    D["doska_01 : Zagotovka, Input"]
    G["gvozdi_01 : Input"]
    T["taburetka_01 : Izdelye, Output"]
    K["kley_01 : M&I-resource"]
    S["stolyar_01 : Role"]
    ST["stameska_01 : Tool"]

    PF -->|имеетРебенка| PS
    PS -->|имеетРодителя| PF
    PS -->|имеетПредыдущий| PC
    PC -->|имеетПоследующий| PS
    PS -->|имеетПоследующий| PP
    PP -->|имеетПредыдущий| PS
    PES -->|заимствует| PS
    PEB -->|заимствован| PS

    D -->|являетсяВходом| PS
    G -->|являетсяВходом| PS
    PS -->|имеетВыход| T
    K -->|являетсяРесурсом| PS
    S -->|являетсяИсполнителем| PS
    ST -->|являетсяИнструментом| PS
```

---

## 6. ABOX-пример 2: документы (с учётом уточнения)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# ===== ПРОЦЕССЫ =====
:proc_docflow_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01 (родительский)
    rdfs:label "Документооборот" ;
    :имеетРебенка :proc_sign_01 .

:proc_sign_01 a :ProcessT ;                                     # Создание экземпляра ProcessT №01 (текущий)
    rdfs:label "Подписать заявление" ;
    :имеетРодителя :proc_docflow_01 ;
    :имеетПредыдущий :proc_create_01 ;
    :имеетПоследующий :proc_register_01 .

:proc_create_01 a :ProcessT ;                                   # Создание экземпляра ProcessT №01 (предыдущий)
    rdfs:label "Создать заявление" ;
    :имеетПоследующий :proc_sign_01 .

:proc_register_01 a :ProcessT ;                                 # Создание экземпляра ProcessT №01 (следующий)
    rdfs:label "Зарегистрировать заявление" ;
    :имеетПредыдущий :proc_sign_01 .

:proc_ext_super_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01 (внешний super)
    rdfs:label "Административный регламент" ;
    :заимствует :proc_sign_01 .

:proc_ext_sub_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01 (внешний sub)
    rdfs:label "Проверка контрагента" ;
    :заимствован :proc_sign_01 .

# ===== ВХОД (РАСХОДУЕМЫЙ ДОКУМЕНТ) =====
:zayavlenie_01 a :ShablonDokumenta, :Input ;                    # Экземпляр ShablonDokumenta №01 + Input
    rdfs:label "Заявление клиента (шаблон)" ;
    :являетсяВходом :proc_sign_01 .

# ===== ВЫХОД (РЕЗУЛЬТАТ) =====
:zayavlenie_podpisano_01 a :PodpisannyDokument, :Output ;       # Экземпляр PodpisannyDokument №01 + Output
    rdfs:label "Заявление клиента (подписанное)" ;
    :являетсяВыходом :proc_sign_01 .

# ===== НЕИЗМЕНЯЕМЫЙ РЕСУРС =====
:reglament_01 a :MAndIResource ;                                # Экземпляр MAndIResource №01 (регламент не расходуется)
    rdfs:label "Регламент подписания заявлений" ;
    :являетсяРесурсом :proc_sign_01 .

# ===== ИСПОЛНИТЕЛЬ =====
:sekretar_01 a :Role ;                                          # Экземпляр Role №01
    rdfs:label "Секретарь" ;
    :являетсяИсполнителем :proc_sign_01 .

# ===== ИНСТРУМЕНТ =====
:sed_01 a :Tool ;                                               # Экземпляр Tool №01
    rdfs:label "СЭД «Дело»" ;
    :являетсяИнструментом :proc_sign_01 .
```

### Схема ABOX 2 (Mermaid)

```mermaid
flowchart TB
    PD["proc_docflow_01 : ProcessType"]
    PS["proc_sign_01 : ProcessType"]
    PCR["proc_create_01 : ProcessType"]
    PRG["proc_register_01 : ProcessType"]
    PES["proc_ext_super_01 : ProcessType"]
    PEB["proc_ext_sub_01 : ProcessType"]

    Z["zayavlenie_01 : ShablonDokumenta, Input"]
    ZP["zayavlenie_podpisano_01 : PodpisannyDokument, Output"]
    R["reglament_01 : M&I-resource"]
    S["sekretar_01 : Role"]
    SED["sed_01 : Tool"]

    PD -->|"имеетРебенка"| PS
    PCR -->|"имеетПоследующий"| PS
    PS -->|"имеетПоследующий"| PRG
    PS -->|"имеетПредыдущий"| PCR
    PS -->|"имеетРодителя"| PD
    PES -->|"заимствует"| PS
    PEB -->|"заимствован"| PS

    Z -->|"являетсяВходом"| PS
    PS -->|"имеетВыход"| ZP
    R -->|"являетсяРесурсом"| PS
    S -->|"являетсяИсполнителем"| PS
    SED -->|"являетсяИнструментом"| PS
```

### RDF-граф ABOX 2

```mermaid
flowchart LR
    PD["proc_docflow_01 : ProcessType"]
    PS["proc_sign_01 : ProcessType"]
    PCR["proc_create_01 : ProcessType"]
    PRG["proc_register_01 : ProcessType"]
    PES["proc_ext_super_01 : ProcessType"]
    PEB["proc_ext_sub_01 : ProcessType"]
    Z["zayavlenie_01 : ShablonDokumenta, Input"]
    ZP["zayavlenie_podpisano_01 : PodpisannyDokument, Output"]
    R["reglament_01 : M&I-resource"]
    S["sekretar_01 : Role"]
    SED["sed_01 : Tool"]

    PD -->|имеетРебенка| PS
    PS -->|имеетРодителя| PD
    PS -->|имеетПредыдущий| PCR
    PCR -->|имеетПоследующий| PS
    PS -->|имеетПоследующий| PRG
    PRG -->|имеетПредыдущий| PS
    PES -->|заимствует| PS
    PEB -->|заимствован| PS

    Z -->|являетсяВходом| PS
    PS -->|имеетВыход| ZP
    R -->|являетсяРесурсом| PS
    S -->|являетсяИсполнителем| PS
    SED -->|являетсяИнструментом| PS
```

---

## 7. Справка: TBox и ABox как база знаний

**TBox (Terminological Box)** — это **схема** предметной области: классы, свойства, ограничения, аксиомы. Она отвечает на вопрос «какие сущности бывают и как они связаны». **ABox (Assertional Box)** — это **факты** о конкретных экземплярах: «этот документ — шаблон», «этот процесс имеет родителя». Вместе TBox + ABox образуют **базу знаний (KB)**.

| Компонент | Что содержит | Пример из VADO |
|---|---|---|
| **TBox** | Классы, свойства, ограничения | `:ProcessT`, `:ObjectT`, `:имеетРодителя`, `:RestrParentMax1` |
| **ABox** | Индивиды и их связи | `:proc_stool_01 a :ProcessT`, `:proc_stool_01 :имеетРодителя :proc_furniture_01` |

**Зачем разделять:** TBox переиспользуется между разными моделями (разные предприятия, разные предметные области), а ABox содержит данные конкретной модели и обновляется при изменении экземпляров. Это позволяет отделить **знания о предметной области** от **данных о конкретной ситуации**. Подробнее — в [OWL 2 Primer (W3C)](https://www.w3.org/TR/owl2-primer/#TBox_ABox) и [RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/).

**Практическая иллюстрация:** в файле 1 (TBOX_Meta) объявлены классы и свойства, в файле 2 (TBOX_Applied) — типы предметов и документов, а ABOX-примеры содержат **факты** о конкретных процессах и объектах. Все три файла вместе образуют базу знаний VADO v0.1.

---

## 8. Ссылки на близкие онтологии и примеры

| Источник | Что содержит | Ссылка |
|---|---|---|
| **Semantic BPM. Онтологическое моделирование верхнеуровневых процессов. VAD** (Habr, 2024) | Практический пример RDF/Turtle для VAD: процесс «Изготовление скрепки», предикаты `hasNext`, `isExt` | [habr.com](https://habr.com/ru/articles/828266/) |
| **bpmbpm/rdf-grapher: vad-basic-ontology.ttl** | Базовая OWL-онтология VAD: `Process`, `DocumentTree`, `hasParentObj`, `isSubprocessTrig` | [github.com](https://github.com/bpmbpm/rdf-grapher) |
| **Sparx Systems: Entradas, recursos e información** | Различие input vs resource: input потребляется, resource — нет | [sparxsystems.com.ar](http://www.sparxsystems.com.ar/download/Ayuda/inputs_resources_and_informati.htm) |
| **IDEF0: ресурсы и входы** (Elsmar Cove) | Критерий: input трансформируется в output, resource — нет | [elsmar.com](https://elsmar.com/elsmarqualityforum/showthread.php?t=20362) |
| **OWL 2 Primer (W3C): Cardinality Restrictions** | Примеры `owl:maxQualifiedCardinality`, `owl:onClass` | [w3.org](https://www.w3.org/TR/owl2-primer/#Property_Cardinality_Restrictions) |

---

## 9. Итог

- **Ограничение кардинальности** оставлено только для `:имеетРодителя` (именованный `:RestrParentMax1`).
- **`M&I-resource`** — неизменяемый ресурс; **`Input`** — расходуемый материал (гвозди, доска, заявление).
- **TBOX разделён** на два файла: `VADO_Meta.ttl` (базовая метамодель) и `VADO_Applied.ttl` (типы предметов и документов).
- **Mermaid-диаграммы** исправлены: добавлены разделители в подписях, устранены слипания.
- **Справка о TBox/ABox** приведена со ссылками на W3C и академические источники.
- **Ссылки на близкие онтологии** — Habr, GitHub, Sparx, Elsmar, OWL Primer.
