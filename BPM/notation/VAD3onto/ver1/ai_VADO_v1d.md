MetaModel: https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md
## 1 ExternalSuperProcessRole
Prompt: 
В https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_VADO_v1с.md
```
:SubProcessRole owl:disjointWith :ExternalSuperProcessRole .    # sub и externalSuper не пересекаются
:SubProcessRole owl:disjointWith :ExternalSubProcessRole .      # sub и externalSub не пересекаются
```
Ты перепутал понятие Role из BPM (Role - роль \ исполнитель в процессе) и role как отношение\предикат\функция в DL. Потом ты внес понимание role из DL в онтологию, тем самым сделав путаницу.   

---

Вы правы: в VADO v0.1 нет и не должно быть классов `SuperProcessRole`, `SubProcessRole`, `ExternalSuperProcessRole`, `ExternalSubProcessRole`. Эти классы были введены мной по ошибке — я смешал **роль в дескрипционной логике** (role как бинарное отношение в DL) с **бизнес-ролью исполнителя** (`Role` — объект типа `ObjectT`, обозначающий исполнителя процесса, например столяра или секретаря). В VADO `Role` — это **слот `ObjectT`**, а не класс-роль процесса. Взаимоисключение ролей процесса (`super`, `sub`, `extSuper`, `extSub`) не требует отдельных классов: оно уже задаётся семантикой предикатов и может быть выражено через **ограничения на свойства** (например, `owl:maxQualifiedCardinality 1` для `:имеетРодителя`), а не через disjointness новых сущностей. Все упоминания `SuperProcessRole` и т.п. из онтологии удалены.

Ниже — итоговая редакция VADO v0.1 с учётом всех правок: `externalSuperProcess` → `extSuperProcess`, `externalSubProcess` → `extSubProcess`, толковый словарь объектов и предикатов на основе [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md), примеры с заменой «Клей ПВА» на «Сборочный чертеж» и пояснением сокращения `ext` как «external».

---

## 1. Сокращение `ext` (external) и толковый словарь

### 1.1. Сокращение `ext`

В VADO v0.1 термины **`extSuperProcess`** и **`extSubProcess`** — это сокращения от `externalSuperProcess` и `externalSubProcess` (от англ. *external* — «внешний»). В [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md) они описаны так:

> «SuperProcess vs externalSuperProcess: кто родитель процесса (он один, super-процесс — как родительский) и в состав каких externalSuperProcess (внешних процессов, adopt) входит конкретный процесс (currentProcess), кроме родительского super-процесса».
>
> «SubProcess vs externalSubProcess: какие дочерние подпроцессы (subProcess, их может быть несколько) имеет процесс и какие подпроцессы заимствует (указаны в схеме процесса), т.е. "не родные", чужие \ сторонние \ внешние — externalSubProcess (adopt)».

В тексте и коде онтологии далее используется сокращение `ext` (`extSuperProcess`, `extSubProcess`) как синоним `external` для краткости. В комментариях Turtle и в подписях Mermaid указывается полное значение: `ext = external (внешний)`.

### 1.2. Толковый словарь объектов (ObjectT)

| Термин | Определение | Пример |
|---|---|---|
| `ObjectT` | Базовый класс объектов VAD-представления; всё, что не является процессом. | — |
| `Input` | Объект, который **изменяется или расходуется** в ходе процесса (преобразуемый материал/информация). | Доска, заявление клиента |
| `Output` | Объект, являющийся **результатом** процесса. | Табуретка, подписанное заявление |
| `M&I-resource` | Материальный или информационный ресурс, который **не изменяется** в ходе процесса (в рамках базовой модели считается `const`). | Сборочный чертеж, регламент, СЭД |
| `Role` | **Исполнитель** процесса (человек/роль в процессе, *не* роль в DL). Позже привязывается к должности из орг-штатной структуры. | Столяр, секретарь |
| `Tool` | **Инструмент** — средство выполнения процесса (техническое устройство, ПО). | Стамеска, молоток, СЭД |

### 1.3. Толковый словарь предикатов (11 утверждений)

| № | Предикат (прямой) | Обратный предикат | Смысл | Группа |
|---|---|---|---|---|
| 1 | `являетсяВходом` | `имеетВход` | Объект является входом процесса | I/O |
| 2 | `являетсяВыходом` | `имеетВыход` | Объект является выходом процесса | I/O |
| 3 | `являетсяРесурсом(M&I)` | `имеетРесурс(M&I)` | M&I-ресурс используется процессом | Resource |
| 4 | `являетсяИсполнителем` | `имеетИсполнителя` | `Role` является исполнителем процесса | Resource |
| 5 | `являетсяИнструментом` | `используетИнструмент` | `Tool` используется процессом | Resource |
| 6 | `имеетРебенка, подпроцессы` | `имеетРодителя` | Процесс имеет дочерний подпроцесс | Hierarchy |
| 7 | `имеетРодителя` | `имеетРебенка` | Процесс имеет родительский `superProcess` | Hierarchy |
| 8 | `имеетПоследующий` | `имеетПредыдущий` | Процесс имеет следующий в цепочке | Workflow |
| 9 | `имеетПредыдущий` | `имеетПоследующий` | Процесс имеет предыдущий в цепочке | Workflow |
| 10 | `заимствует` | `заимствован` | Процесс заимствует `extSuperProcess` | Adopt |
| 11 | `заимствован` | `заимствует` | Процесс заимствован `extSubProcess` | Adopt |

---

## 2. TBOX, файл 1: `VADO.ttl` (базовая метамодель)

```turtle
# ===== ПРЕФИКСЫ =====
@prefix : <http://example.org/vado#> .                          # Базовый префикс онтологии VADO
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # Встроенный словарь OWL
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .    # Встроенный словарь RDF
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # Встроенный словарь RDFS
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .              # Встроенный словарь XSD-типов

# ===== ОБЪЯВЛЕНИЕ ОНТОЛОГИИ =====
:VADO a owl:Ontology ;                                          # Создание онтологии VADO
    rdfs:label "VADO v0.1 MetaModel"@en ;                       # Человекочитаемое имя
    rdfs:comment "Базовая метамодель VAD-представления процесса."@ru .

# ===== БАЗОВЫЕ КЛАССЫ =====
:ProcessT a owl:Class ;                                         # Класс ProcessT
    rdfs:label "ProcessType" ;
    rdfs:comment "Процесс (функция) в VAD-представлении."@ru .

:ObjectT a owl:Class ;                                          # Класс ObjectT
    rdfs:label "ObjectType" ;
    rdfs:comment "Объект, участвующий в VAD-представлении."@ru .

:ProcessT owl:disjointWith :ObjectT .                           # ProcessT и ObjectT взаимоисключающие

# ===== СЛОТЫ ObjectT =====
:Input a owl:Class ;                                            # Вход (расходуемый материал)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Input" ;
    rdfs:comment "Вход процесса (преобразуемый/расходуемый объект)."@ru .

:Output a owl:Class ;                                           # Выход (результат)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Output" ;
    rdfs:comment "Выход процесса (результат)."@ru .

:MAndIResource a owl:Class ;                                    # M&I-resource (неизменяемый ресурс)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "M&I-resource" ;
    rdfs:comment "Материальный или информационный ресурс, не изменяющийся в ходе процесса."@ru .

:Role a owl:Class ;                                             # Role (исполнитель процесса)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Role" ;
    rdfs:comment "Исполнитель процесса (бизнес-роль, не DL-роль)."@ru .

:Tool a owl:Class ;                                             # Tool (инструмент)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Tool" ;
    rdfs:comment "Инструмент (средство выполнения)."@ru .

# ===== ВЗАИМОИСКЛЮЧЕНИЕ 5 СЛОТОВ ObjectT =====
:Input owl:disjointWith :Output .
:Input owl:disjointWith :MAndIResource .
:Input owl:disjointWith :Role .
:Input owl:disjointWith :Tool .
:Output owl:disjointWith :MAndIResource .
:Output owl:disjointWith :Role .
:Output owl:disjointWith :Tool .
:MAndIResource owl:disjointWith :Role .
:MAndIResource owl:disjointWith :Tool .
:Role owl:disjointWith :Tool .

# ===== ГРУППА I/O: СВОЙСТВА =====
:являетсяВходом a owl:ObjectProperty ;
    rdfs:label "являетсяВходом" ;
    rdfs:domain :Input ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетВход .

:имеетВход a owl:ObjectProperty ;
    rdfs:label "имеетВход" ;
    rdfs:domain :ProcessT ;
    rdfs:range :Input .

:являетсяВыходом a owl:ObjectProperty ;
    rdfs:label "являетсяВыходом" ;
    rdfs:domain :Output ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетВыход .

:имеетВыход a owl:ObjectProperty ;
    rdfs:label "имеетВыход" ;
    rdfs:domain :ProcessT ;
    rdfs:range :Output .

# ===== ГРУППА RESOURCE: СВОЙСТВА =====
:являетсяРесурсом a owl:ObjectProperty ;
    rdfs:label "являетсяРесурсом(M&I)" ;
    rdfs:domain :MAndIResource ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетРесурс .

:имеетРесурс a owl:ObjectProperty ;
    rdfs:label "имеетРесурс(M&I)" ;
    rdfs:domain :ProcessT ;
    rdfs:range :MAndIResource .

:являетсяИсполнителем a owl:ObjectProperty ;
    rdfs:label "являетсяИсполнителем" ;
    rdfs:domain :Role ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетИсполнителя .

:имеетИсполнителя a owl:ObjectProperty ;
    rdfs:label "имеетИсполнителя" ;
    rdfs:domain :ProcessT ;
    rdfs:range :Role .

:являетсяИнструментом a owl:ObjectProperty ;
    rdfs:label "являетсяИнструментом" ;
    rdfs:domain :Tool ;
    rdfs:range :ProcessT ;
    owl:inverseOf :используетИнструмент .

:используетИнструмент a owl:ObjectProperty ;
    rdfs:label "используетИнструмент" ;
    rdfs:domain :ProcessT ;
    rdfs:range :Tool .

# ===== ГРУППА HIERARCHY: СВОЙСТВА =====
:имеетРодителя a owl:ObjectProperty ;
    rdfs:label "имеетРодителя" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетРебенка .

:имеетРебенка a owl:ObjectProperty ;
    rdfs:label "имеетРебенка, подпроцессы" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ГРУППА WORKFLOW: СВОЙСТВА =====
:имеетПоследующий a owl:ObjectProperty ;
    rdfs:label "имеетПоследующий" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетПредыдущий .

:имеетПредыдущий a owl:ObjectProperty ;
    rdfs:label "имеетПредыдущий" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ГРУППА ADOPT: СВОЙСТВА =====
:заимствует a owl:ObjectProperty ;
    rdfs:label "заимствует" ;
    rdfs:comment "Процесс заимствует extSuperProcess (ext = external, внешний)."@ru ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :заимствован .

:заимствован a owl:ObjectProperty ;
    rdfs:label "заимствован" ;
    rdfs:comment "Процесс заимствован как extSubProcess (ext = external, внешний)."@ru ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ (только для имеетРодителя) =====
:RestrParentMax1 a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT ;
    rdfs:comment "У процесса не более одного родителя."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .
```

### Схема метамодели VADO v0.1 (Mermaid)

```mermaid
flowchart TB
    subgraph IO["Группа I/O"]
        IN(["Input<br/>(ObjectT)"])
        OUT(["Output<br/>(ObjectT)"])
    end

    subgraph RES["Группа Resource"]
        MI(["M&I-resource<br/>(ObjectT)"])
        ROLE(["Role<br/>(ObjectT)<br/>исполнитель"])
        TOOL(["Tool<br/>(ObjectT)"])
    end

    subgraph HIER["Группа Hierarchy"]
        SUP["superProcess<br/>(ProcessT)"]
        SUB["subProcess<br/>(ProcessT)"]
    end

    subgraph EXT["Группа Adopt (ext = external)"]
        ESUP["extSuperProcess<br/>(ProcessT)"]
        ESUB["extSubProcess<br/>(ProcessT)"]
    end

    subgraph WF["Группа Workflow"]
        PREV["previousProcess<br/>(ProcessT)"]
        NEXT["nextProcess<br/>(ProcessT)"]
    end

    PROC["Process<br/>[currentProcess]<br/>(ProcessT)<br/>id, label etc"]

    IN -->|"1: являетсяВходом<br/>(обратное: имеетВход)"| PROC
    PROC -->|"2: имеетВыход<br/>(обратное: являетсяВыходом)"| OUT
    MI -->|"3: являетсяРесурсом(M&I)<br/>(обратное: имеетРесурс(M&I))"| PROC
    ROLE -->|"4: являетсяИсполнителем<br/>(обратное: имеетИсполнителя)"| PROC
    TOOL -->|"5: являетсяИнструментом<br/>(обратное: используетИнструмент)"| PROC
    SUP -->|"6: имеетРебенка, подпроцессы<br/>(обратное: имеетРодителя)"| PROC
    PROC -->|"7: имеетРодителя<br/>(обратное: имеетРебенка)"| SUB
    PREV -->|"8: имеетПоследующий<br/>(обратное: имеетПредыдущий)"| PROC
    PROC -->|"9: имеетПоследующий<br/>(обратное: имеетПредыдущий)"| NEXT
    PROC -.->|"10: заимствован<br/>(обратное: заимствует)"| ESUP
    PROC -.->|"11: заимствует<br/>(обратное: заимствован)"| ESUB
```

---

## 3. TBOX, файл 2: `VADOapp.ttl` (прикладная типология)

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:VADOapp a owl:Ontology ;
    rdfs:label "VADO v0.1 Applied"@en ;
    rdfs:comment "Прикладная типология предметов и документов."@ru ;
    owl:imports <http://example.org/vado> .

# ===== ТИПОЛОГИЯ «ПРЕДМЕТ» =====
:Predmet a owl:Class ; rdfs:subClassOf :ObjectT .
:Zagotovka a owl:Class ; rdfs:subClassOf :Predmet .
:Izdelye a owl:Class ; rdfs:subClassOf :Predmet .
:Zagotovka owl:disjointWith :Izdelye .

# ===== ТИПОЛОГИЯ «ДОКУМЕНТ» =====
:Document a owl:Class ; rdfs:subClassOf :ObjectT .
:ShablonDokumenta a owl:Class ; rdfs:subClassOf :Document .
:PodpisannyDokument a owl:Class ; rdfs:subClassOf :Document .
:ShablonDokumenta owl:disjointWith :PodpisannyDokument .
```

---

## 4. ABOX-пример 1: изготовление табуретки (с «Сборочный чертеж»)

В этом примере `extSuperProcess` и `extSubProcess` используются вместо `externalSuperProcess` / `externalSubProcess`. Ресурс `M&I-resource` — **«Сборочный чертеж»** (неизменяемый информационный ресурс), а не «Клей ПВА».

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:ABOX1 a owl:Ontology ;
    owl:imports <http://example.org/vadoapp> , <http://example.org/vado> .

# ===== ПРОЦЕССЫ =====
:proc_furniture_01 a :ProcessT ;
    rdfs:label "Произвести мебель" ;
    :имеетРебенка :proc_stool_01 .

:proc_stool_01 a :ProcessT ;
    rdfs:label "Изготовить табуретку" ;
    :имеетРодителя :proc_furniture_01 ;
    :имеетПредыдущий :proc_cut_01 ;
    :имеетПоследующий :proc_paint_01 .

:proc_cut_01 a :ProcessT ;
    rdfs:label "Распилить заготовку" ;
    :имеетПоследующий :proc_stool_01 .

:proc_paint_01 a :ProcessT ;
    rdfs:label "Покрасить табуретку" ;
    :имеетПредыдущий :proc_stool_01 .

:proc_ext_super_01 a :ProcessT ;                                # extSuperProcess (ext = external)
    rdfs:label "Производство корпусной мебели" ;
    :заимствует :proc_stool_01 .

:proc_ext_sub_01 a :ProcessT ;                                  # extSubProcess (ext = external)
    rdfs:label "Проверка качества" ;
    :заимствован :proc_stool_01 .

# ===== ОБЪЕКТЫ =====
:doska_01 a :Zagotovka, :Input ;
    rdfs:label "Доска 40×200×2000" ;
    :являетсяВходом :proc_stool_01 .

:taburetka_01 a :Izdelye, :Output ;
    rdfs:label "Табуретка складная" ;
    :являетсяВыходом :proc_stool_01 .

:chertezh_01 a :MAndIResource ;                                 # Неизменяемый ресурс — сборочный чертеж
    rdfs:label "Сборочный чертеж табуретки" ;
    :являетсяРесурсом :proc_stool_01 .

:stolyar_01 a :Role ;                                           # Исполнитель (бизнес-роль)
    rdfs:label "Столяр" ;
    :являетсяИсполнителем :proc_stool_01 .

:stameska_01 a :Tool ;                                          # Инструмент
    rdfs:label "Стамеска" ;
    :являетсяИнструментом :proc_stool_01 .
```

### Схема ABOX 1 (Mermaid)

```mermaid
flowchart TB
    subgraph PR["Процессы (ProcessT)"]
        PF["proc_furniture_01<br/>ProcessType"]
        PS["proc_stool_01<br/>currentProcess"]
        PC["proc_cut_01<br/>previousProcess"]
        PP["proc_paint_01<br/>nextProcess"]
        PES["proc_ext_super_01<br/>extSuperProcess"]
        PEB["proc_ext_sub_01<br/>extSubProcess"]
    end

    subgraph OB["Объекты (ObjectT)"]
        D(["doska_01<br/>Zagotovka<br/>Input"])
        T(["taburetka_01<br/>Izdelye<br/>Output"])
        C(["chertezh_01<br/>M&I-resource<br/>Сборочный чертеж"])
        S(["stolyar_01<br/>Role<br/>исполнитель"])
        ST(["stameska_01<br/>Tool"])
    end

    PF -->|"6: имеетРебенка"| PS
    PS -->|"7: имеетРодителя"| PF
    PC -->|"8: имеетПоследующий"| PS
    PS -->|"9: имеетПоследующий"| PP
    PES -->|"10: заимствует"| PS
    PEB -->|"11: заимствован"| PS

    D -->|"1: являетсяВходом"| PS
    PS -->|"2: имеетВыход"| T
    C -->|"3: являетсяРесурсом"| PS
    S -->|"4: являетсяИсполнителем"| PS
    ST -->|"5: являетсяИнструментом"| PS
```

---

## 5. ABOX-пример 2: документы (с `extSuperProcess` / `extSubProcess`)

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:ABOX2 a owl:Ontology ;
    owl:imports <http://example.org/vadoapp> , <http://example.org/vado> .

# ===== ПРОЦЕССЫ =====
:proc_docflow_01 a :ProcessT ;
    rdfs:label "Документооборот" ;
    :имеетРебенка :proc_sign_01 .

:proc_sign_01 a :ProcessT ;
    rdfs:label "Подписать заявление" ;
    :имеетРодителя :proc_docflow_01 ;
    :имеетПредыдущий :proc_create_01 ;
    :имеетПоследующий :proc_register_01 .

:proc_create_01 a :ProcessT ;
    rdfs:label "Создать заявление" ;
    :имеетПоследующий :proc_sign_01 .

:proc_register_01 a :ProcessT ;
    rdfs:label "Зарегистрировать заявление" ;
    :имеетПредыдущий :proc_sign_01 .

:proc_ext_super_01 a :ProcessT ;                                # extSuperProcess
    rdfs:label "Административный регламент" ;
    :заимствует :proc_sign_01 .

:proc_ext_sub_01 a :ProcessT ;                                  # extSubProcess
    rdfs:label "Проверка контрагента" ;
    :заимствован :proc_sign_01 .

# ===== ОБЪЕКТЫ =====
:zayavlenie_01 a :ShablonDokumenta, :Input ;
    rdfs:label "Заявление клиента (шаблон)" ;
    :являетсяВходом :proc_sign_01 .

:zayavlenie_podpisano_01 a :PodpisannyDokument, :Output ;
    rdfs:label "Заявление клиента (подписанное)" ;
    :являетсяВыходом :proc_sign_01 .

:reglament_01 a :MAndIResource ;
    rdfs:label "Регламент подписания заявлений" ;
    :являетсяРесурсом :proc_sign_01 .

:sekretar_01 a :Role ;
    rdfs:label "Секретарь" ;
    :являетсяИсполнителем :proc_sign_01 .

:sed_01 a :Tool ;
    rdfs:label "СЭД «Дело»" ;
    :являетсяИнструментом :proc_sign_01 .
```

### Схема ABOX 2 (Mermaid)

```mermaid
flowchart TB
    subgraph PR["Процессы (ProcessT)"]
        PD["proc_docflow_01<br/>ProcessType"]
        PS["proc_sign_01<br/>currentProcess"]
        PCR["proc_create_01<br/>previousProcess"]
        PRG["proc_register_01<br/>nextProcess"]
        PES["proc_ext_super_01<br/>extSuperProcess"]
        PEB["proc_ext_sub_01<br/>extSubProcess"]
    end

    subgraph OB["Объекты (ObjectT)"]
        Z(["zayavlenie_01<br/>ShablonDokumenta<br/>Input"])
        ZP(["zayavlenie_podpisano_01<br/>PodpisannyDokument<br/>Output"])
        R(["reglament_01<br/>M&I-resource"])
        S(["sekretar_01<br/>Role"])
        SED(["sed_01<br/>Tool"])
    end

    PD -->|"6: имеетРебенка"| PS
    PS -->|"7: имеетРодителя"| PD
    PCR -->|"8: имеетПоследующий"| PS
    PS -->|"9: имеетПоследующий"| PRG
    PES -->|"10: заимствует"| PS
    PEB -->|"11: заимствован"| PS

    Z -->|"1: являетсяВходом"| PS
    PS -->|"2: имеетВыход"| ZP
    R -->|"3: являетсяРесурсом"| PS
    S -->|"4: являетсяИсполнителем"| PS
    SED -->|"5: являетсяИнструментом"| PS
```

---

## 6. Итог

- Удалены лишние классы `SuperProcessRole`, `SubProcessRole`, `ExternalSuperProcessRole`, `ExternalSubProcessRole` — они не входят в VADO v0.1; `Role` в VADO — это бизнес-исполнитель (`ObjectT`), а не DL-роль.
- `externalSuperProcess` → `extSuperProcess`, `externalSubProcess` → `extSubProcess` (сокращение `ext = external`, внешний).
- Добавлен толковый словарь объектов и предикатов на основе [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md).
- В примере 1 ресурс `M&I-resource` заменён на **«Сборочный чертеж»** (неизменяемый информационный ресурс).
- Все Turtle-фрагменты переписаны в многострочном синтаксисе с комментариями.
  
## 1.1

Конструкции `rdfs:domain` / `rdfs:range` и `owl:onProperty` / `owl:onClass` решают две разные задачи в онтологии: первая задаёт **глобальные правила вывода типов** для свойств, вторая — **локальные ограничения** на значения свойства только для определённого класса. Ниже — подробный разбор с примерами из VADO v0.1.

---

### 1. `rdfs:domain` и `rdfs:range`: глобальные правила вывода типов

**`rdfs:domain`** и **`rdfs:range`** — это аксиомы, которые связывают свойство с классами. Они утверждают, что **субъект** и **объект** любого утверждения с этим свойством принадлежат указанным классам.

**Синтаксис в VADO:**
```turtle
:являетсяВходом a owl:ObjectProperty ;
    rdfs:domain :Input ;
    rdfs:range :ProcessT .
```

**Как это работает (пример):**

Допустим, в ABox есть факт:
```turtle
:doska_01 :являетсяВходом :proc_stool_01 .
```

Ризонер, зная `rdfs:domain :Input`, выведет:
- Субъект `:doska_01` имеет тип `:Input`.

Зная `rdfs:range :ProcessT`, ризонер выведет:
- Объект `:proc_stool_01` имеет тип `:ProcessT`.

Это **глобальное** правило: оно действует для **любого** использования свойства `:являетсяВходом`, в любом контексте.

**Зачем это нужно:**
- **Автоматическая типизация.** Не нужно вручную указывать `:doska_01 a :Input` — ризонер сделает это сам.
- **Проверка целостности.** Если в ABox появится `:stolyar_01 :являетсяВходом :proc_stool_01`, ризонер выведет `:stolyar_01 a :Input`, что противоречит `:stolyar_01 a :Role` (поскольку `:Input` и `:Role` взаимоисключающие). Онтология станет логически противоречивой, и ризонер сообщит об ошибке.

**Важное ограничение:** `rdfs:domain` и `rdfs:range` **не запрещают** использование свойства с другими классами. Они лишь **добавляют** вывод о типе. Если субъект уже принадлежит другому классу, это не ошибка, а повод для вывода (который может привести к противоречию, если классы несовместимы).

---

### 2. `owl:onProperty` и `owl:onClass`: локальные ограничения на значения

**`owl:onProperty`** и **`owl:onClass`** используются внутри **ограничений** (`owl:Restriction`). Они задают, **какое свойство** ограничивается и **какого типа** должны быть его значения — но **только для того класса**, к которому применяется ограничение.

**Синтаксис в VADO:**
```turtle
:RestrParentMax1 a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT .

:ProcessT rdfs:subClassOf :RestrParentMax1 .
```

**Разбор по частям:**
- `owl:onProperty :имеетРодителя` — ограничение применяется к свойству «имеетРодителя».
- `owl:maxQualifiedCardinality "1"` — **не более одного** значения.
- `owl:onClass :ProcessT` — значения (если они есть) должны принадлежать классу `:ProcessT`.
- `:ProcessT rdfs:subClassOf :RestrParentMax1` — все экземпляры `ProcessT` подчиняются этому ограничению.

**Как это работает (пример):**

У нас есть `:proc_stool_01 a :ProcessT`. Ризонер применяет ограничение `:RestrParentMax1` и проверяет:
- Свойство `:имеетРодителя` у `:proc_stool_01` имеет не более одного значения.
- Если значение есть, оно имеет тип `:ProcessT` (например, `:proc_furniture_01`).

Если в ABox появится второй родитель, ризонер сообщит о нарушении ограничения.

**Разница между квалифицированной и неквалифицированной кардинальностью:**

| Тип | Пример | Смысл |
|---|---|---|
| **Квалифицированная** (qualified) | `owl:maxQualifiedCardinality "1" ; owl:onClass :ProcessT` | Не более 1 значения **типа `ProcessT`**. Другие значения (других типов) не считаются. |
| **Неквалифицированная** (unqualified) | `owl:maxCardinality "1"` | Не более 1 значения **вообще**, независимо от типа. |

В VADO используется **квалифицированная** кардинальность: она позволяет сказать «не более одного **родителя-процесса**», не запрещая при этом другие значения свойства (если они когда-либо появятся).

**Зачем это нужно:**
- **Локальность.** Ограничение действует **только** для `ProcessT`, а не для всех классов. Если у другого класса есть свойство `:имеетРодителя` (например, у `ObjectT`), на него это ограничение не распространяется.
- **Точность.** Квалифицированная кардинальность позволяет считать только значения нужного типа, а не все подряд.
- **Комбинация с `rdfs:range`:** `rdfs:range :ProcessT` у свойства `:имеетРодителя` уже гарантирует, что все значения — процессы. `owl:onClass :ProcessT` в ограничении дополнительно уточняет, что кардинальность считается именно для процессов.

---

### 3. Путаница с «ролью»: DL-роль vs бизнес-роль `Role`

В предыдущем ответе я ошибочно ввёл классы `SuperProcessRole`, `SubProcessRole` и т.д., смешав два разных понятия:

**Роль в дескрипционной логике (DL)** — это **бинарное отношение** между индивидами. В DL (и в OWL) роли соответствуют **свойствам объектов** (`owl:ObjectProperty`), а не классам.

> «Formally, a description logic is a subset of first-order logic that is restricted to unary relations (called concepts or classes) and binary relations (called roles or properties). The concepts describe sets of individuals in the domain, and the roles describe binary relationships between individuals.»

> «Concepts represent sets of individuals, roles represent binary relations between the individuals, and individual names represent single individuals in the domain.»

Таким образом, в DL:
- **Концепт (класс)** — унарный предикат, обозначающий множество индивидов.
- **Роль (свойство)** — бинарный предикат, обозначающий отношение между двумя индивидами.

**Бизнес-роль `Role` в VADO** — это **класс** (`:Role rdfs:subClassOf :ObjectT`), обозначающий **исполнителя процесса** (человека, должность). Это **не** DL-роль, а **концепт** (класс).

**В чём была ошибка:** я ввёл классы `SuperProcessRole`, `SubProcessRole` и т.д., пытаясь выразить взаимоисключение ролей процесса через disjointness классов. Но:
- `superProcess`, `subProcess`, `extSuperProcess`, `extSubProcess` — это **не классы**, а **позиции** процесса в иерархии, задаваемые **свойствами** (`:имеетРодителя`, `:имеетРебенка`, `:заимствует`, `:заимствован`).
- Взаимоисключение этих позиций не требует отдельных классов — оно уже обеспечивается **семантикой свойств** (например, `:RestrParentMax1` ограничивает число родителей) и, при необходимости, **disjointness свойств** (`owl:propertyDisjointWith`).

**Правильный подход:** оставить `Role` как класс-исполнитель (`ObjectT`), а для позиций процесса использовать **свойства**, а не новые классы. Все упоминания `SuperProcessRole` и т.п. из онтологии удалены.

---

### 4. Итоговая таблица: что и зачем используется в VADO

| Конструкция | Где используется | Что делает | Пример в VADO |
|---|---|---|---|
| `rdfs:domain` | На объявлении свойства | Задаёт класс субъекта (глобально) | `:являетсяВходом rdfs:domain :Input` |
| `rdfs:range` | На объявлении свойства | Задаёт класс объекта (глобально) | `:являетсяВходом rdfs:range :ProcessT` |
| `owl:onProperty` | Внутри `owl:Restriction` | Указывает, какое свойство ограничивается | `owl:onProperty :имеетРодителя` |
| `owl:onClass` | Внутри `owl:Restriction` | Указывает класс значений для квалифицированной кардинальности | `owl:onClass :ProcessT` |
| `owl:maxQualifiedCardinality` | Внутри `owl:Restriction` | Задаёт максимальное число значений указанного класса | `"1"^^xsd:nonNegativeInteger` |

**Ключевое различие:** `rdfs:domain`/`rdfs:range` — это **глобальные правила вывода** (действуют для всех использований свойства). `owl:onProperty`/`owl:onClass` — это **локальные ограничения** (действуют только для того класса, к которому применяется ограничение).

---

### 5. Источники

- [W3C OWL 2 Primer, §4.6 Domain and Range Restrictions](https://www.w3.org/TR/owl2-primer/#Domain_and_Range_Restrictions) — пример с `hasWife`, `domain :Man`, `range :Woman` и выводом типов.
- [W3C OWL 2 Primer, §5.3 Property Cardinality Restrictions](https://www.w3.org/TR/owl2-primer/#Property_Cardinality_Restrictions) — пример с `maxQualifiedCardinality`, `onProperty`, `onClass`.
- [W3C OWL 2 Structural Specification, §8 Property Restrictions](https://www.w3.org/TR/owl2-syntax/#Property_Restrictions) — формальное описание квалифицированных кардинальностей.
- [Description Logics — an overview (ScienceDirect)](https://www.sciencedirect.com/topics/computer-science/description-logics) — определение ролей как бинарных отношений.
- [A Description Logic Primer (arXiv)](https://ar5iv.labs.arxiv.org/html/1201.4089) — концепты и роли в DL.

## 1.2
Да, в семантике дескрипционных логик (DL) **роль (role) — это бинарный предикат**, то есть бинарное отношение между двумя индивидами. Но с несколькими важными уточнениями: «предикат» в RDF/Turtle и «роль» в DL — не полностью совпадающие понятия. Ниже — разбор.

---

### 1. Соответствие DL ↔ логика первого порядка ↔ OWL/RDF

| DL | Логика первого порядка (FOL) | OWL 2 | RDF/Turtle |
|---|---|---|---|
| Концепт (Concept, Class) | Унарный предикат `C(x)` | `owl:Class` | Класс (ресурс), используемый в `rdf:type` |
| **Роль (Role)** | **Бинарный предикат `R(x, y)`** | `owl:ObjectProperty` | Предикат в тройке `s p o` |
| Индивид (Individual) | Константа `a` | `owl:NamedIndividual` | Субъект/объект тройки |
| Конкретная роль (Concrete role) / data property | Бинарный предикат `D(x, literal)` | `owl:DatatypeProperty` | Предикат с литералом в объекте |

Формально интерпретация DL задаётся как пара `(Δ^I, ·^I)`, где `Δ^I` — домен, а `·^I` — функция интерпретации:
- для концепта `C`: `C^I ⊆ Δ^I` (унарное отношение);
- для роли `R`: `R^I ⊆ Δ^I × Δ^I` (бинарное отношение);
- для индивида `a`: `a^I ∈ Δ^I`.

Именно поэтому в литературе роль часто называют **бинарным предикатом** или **бинарным отношением** ([Baader et al., The Description Logic Handbook](https://www.cambridge.org/core/books/description-logic-handbook/)); в [A Description Logic Primer (arXiv:1201.4089)](https://ar5iv.labs.arxiv.org/html/1201.4089) прямо сказано, что DL — это фрагмент логики первого порядка с унарными и бинарными предикатами.

---

### 2. Где аналогия «роль = предикат» ломается

**2.1. Не каждый предикат RDF — роль DL.**
- **Object property** (`owl:ObjectProperty`) — это роль DL. Пример из VADO: `:являетсяВходом`, `:имеетРодителя`.
- **Datatype property** (`owl:DatatypeProperty`) — в DL это «конкретная роль» (concrete role) или data property: связывает индивида с литералом (`xsd:string`, `xsd:integer`), а не с индивидом. В строгом DL-смысле это не роль над `Δ^I × Δ^I`.
- **Annotation property** (`owl:AnnotationProperty`) — вообще не участвует в DL-семантике; это метаданные (например, `rdfs:label`, `rdfs:comment`). В RDF-тройке это предикат, но в DL-интерпретации ему ничего не соответствует.
- `rdf:type` — в RDF это предикат, но в DL-синтаксисе это не роль, а отношение принадлежности классу (`a : C`).

**2.2. Обратные роли.**
В DL есть inverse role `R^-`: `(R^-)^I = {(y, x) | (x, y) ∈ R^I}`. В OWL это выражается через `owl:inverseOf`. В VADO:
```turtle
:являетсяВходом owl:inverseOf :имеетВход .
```
`R^-` не является отдельным «именованным предикатом» в DL-синтаксисе, но семантически это тоже бинарное отношение.

**2.3. Иерархия ролей и характеристики ролей.**
В DL роли могут образовывать иерархию (`R ⊑ S`), быть транзитивными, функциональными, симметричными, рефлексивными, асимметричными, иррефлексивными, непересекающимися (`R ⊓ S ⊑ ⊥`), а также участвовать в цепочках ролей (`R ∘ S ⊑ T`). В OWL это соответствующие аксиомы object property. Пример из VADO:
```turtle
:RestrParentMax1 a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT .
```
Здесь `:имеетРодителя` — роль DL, а ограничение кардинальности — аксиома TBox о роли.

**2.4. Роль в DL vs бизнес-роль `Role` в VADO.**
В VADO класс `:Role` — это **концепт** (класс), обозначающий исполнителя (столяр, секретарь). Это **не** DL-роль, а унарный предикат `Role(x)`. DL-роль в VADO — это, например, `:являетсяИсполнителем` (бинарный предикат `являетсяИсполнителем(x, y)`). Именно это смешение и привело к ошибочному введению классов `SuperProcessRole` и т.п.

---

### 3. Пример из VADO

```turtle
:являетсяВходом a owl:ObjectProperty ;   # DL-роль (бинарный предикат)
    rdfs:domain :Input ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетВход .
```

В FOL-чтении:
- `∀x, y: являетсяВходом(x, y) → Input(x) ∧ ProcessT(y)` (из domain/range);
- `∀x, y: имеетВход(x, y) ↔ являетсяВходом(y, x)` (из inverseOf).

ABox-факт:
```turtle
:doska_01 :являетсяВходом :proc_stool_01 .
```
читается как `являетсяВходом(doska_01, proc_stool_01)` — бинарный предикат.

---

### 4. Итог

- **Да**, в DL роль — это бинарный предикат (бинарное отношение `R^I ⊆ Δ^I × Δ^I`), и в OWL ей соответствует `owl:ObjectProperty`.
- **Но** не любой предикат RDF/Turtle является ролью DL: datatype properties — это «конкретные роли», annotation properties вообще вне DL-семантики, а `rdf:type` — не роль, а принадлежность классу.
- В VADO `:Role` — это **класс** (концепт), а **роли DL** — это объектные свойства `:являетсяИсполнителем`, `:являетсяВходом`, `:имеетРодителя` и т.д.

---

### Источники

- [Baader, Calvanese, McGuinness, Nardi, Patel-Schneider (eds.). The Description Logic Handbook](https://www.cambridge.org/core/books/description-logic-handbook/) — базовое определение концептов, ролей, индивидов.
- [Krötzsch, Simančík, Horrocks. A Description Logic Primer (arXiv:1201.4089)](https://ar5iv.labs.arxiv.org/html/1201.4089) — DL как фрагмент FOL с унарными и бинарными предикатами.
- [W3C OWL 2 Primer](https://www.w3.org/TR/owl2-primer/) — object properties как роли, data properties, annotation properties.
- [W3C OWL 2 Structural Specification, §8 Property Restrictions](https://www.w3.org/TR/owl2-syntax/#Property_Restrictions) — квалифицированные кардинальности, `owl:onProperty`, `owl:onClass`.
- [W3C OWL 2 Structural Specification, §9 Object Properties](https://www.w3.org/TR/owl2-syntax/#Object_Properties) — inverse, transitive, functional, disjoint object properties.
  
  https://chat.deepseek.com/a/chat/s/7b1243ad-6817-4eaa-b33e-57a117e911b6
  
## 1.1
Следующая редакция:

Ниже — расширенная редакция **VADO v0.1**, в которой базовые конструкции онтологии явно соотнесены с верхнеуровневой онтологией **SUMO** (разделение `Process` / `Object`) и с метамоделью **ARIS VAD**, а также собраны все ранее согласованные уточнения (`extSuperProcess` / `extSubProcess`, толковый словарь, критерий `Input` vs `M&I-resource`, ограничения VAD-вида).

## 13. Итог

- VADO v0.1 явно привязана к **SUMO**: `ProcessT` и `ObjectT` — проекции `Process` и `Object`, их взаимоисключение — проекция `(disjoint Object Process)`.
- Дана **аналогия с ARIS VAD**: `Function` vs `ProcessT`, 11 утверждений vs ~70, `Role` vs `Organizational unit`.
- Сохранены все ранее согласованные уточнения: `extSuperProcess` / `extSubProcess`, критерий `Input` vs `M&I-resource`, подклассы состояний, `owl:imports`, толковый словарь.
- TBOX и ABOX-примеры приведены в многострочном Turtle с комментариями; Mermaid-схемы используют `<br/>`.

