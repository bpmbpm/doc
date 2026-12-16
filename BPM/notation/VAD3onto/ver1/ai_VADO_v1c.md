## 1
Введение: https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md 
# VADO v0.1 — итоговая спецификация онтологии

Ниже приведена полная итоговая редакция онтологии **VADO v0.1 (Value-Added chain Diagram Ontology)** на основе схемы `Process.VAD (VADO version 0.1)`, таблицы 11 семантических утверждений и всех уточнений (включая `owl:imports`, многострочный синтаксис Turtle, взаимоисключение слотов, разделение на `VADO` и `VADOapp`, `<br/>` в Mermaid).

---

## 1. Подробное описание схемы МетаМодели `Process.VAD (VADO version 0.1)`

На приложенном рисунке представлена метамодель представления (viewpoint) процесса со стороны нотации VAD — **Process.VAD (VAD-view, Value-added chain diagram)**.

### 1.1. Центральный элемент

В центре схемы расположен объект **`Process [currentProcess] (ProcessT)`** — текущий рассматриваемый процесс (функция) в VAD-представлении. Он изображён в виде зелёной фигуры со стрелочными краями (стилизованный блок процесса).

К центральному процессу примыкает пунктирный овал **«Свойства (физические и абстрактные): id, label etc»** — набор атрибутов процесса, которые не являются отдельными стрелками, а хранятся как свойства экземпляра (идентификатор, метка/название и т.п.).

### 1.2. Классификация элементов (`Process&Object Class`)

Справа внизу приведена классификация двух базовых типов:

- **`ProcessType (ProcessT)`**: `current`, `previous \ next`, `super \ sub`, `external(2)`.
- **`ObjectType (ObjectT)`**: `Input \ Output`, `Resource (M&I)`, `Role`, `Tool`.

Ниже дана поясняющая строка:
> **«Родословная» иерархия: superProcess — Process — subProcess (строгая иерархия всех процессов, дерево процессов из уникальных элементов).**

Отдельно в облачке указано важное замечание:
> **«Общий список подпроцессов: общее множество подпроцессов без повторов, не путать со схемой (составом) процесса — где есть повторы».**

### 1.3. Группы связей и нумерация (1–11)

На схеме пронумерованы 11 связей между центральным `Process` и смежными сущностями:

1. **`Input (ObjectT)` → `Process`**: `1 являетсяВходом` (обратное — `имеетВход`). Группа **I/O**.
2. **`Process` → `Output (ObjectT)`**: `2 имеетВыход` (обратное — `являетсяВыходом`). Группа **I/O**.
3. **`Process` → `M&I-resource (ObjectT)`**: `3 используетРесурс(M&I)` на рисунке; в исправленной таблице — субъект `M&I-resource`, предикат `являетсяРесурсом(M&I)`, обратный `имеетРесурс(M&I)`, объект `Process`. Группа **Resource**.
4. **`Process` → `Role (ObjectT)`**: `4 имеетИсполнителя`; в таблице — субъект `Role`, предикат `являетсяИсполнителем`, обратный `имеетИсполнителя`, объект `Process`. Группа **Resource**.
5. **`Process` → `Tool (ObjectT)`**: `5 используетИнструмент`; в таблице — субъект `Tool`, предикат `являетсяИнструментом`, обратный `используетИнструмент`, объект `Process`. Группа **Resource**.
6. **`[superProcess] (ProcessT)` → `Process`**: `6 имеетРебенка, подпроцесс` (обратное — `имеетРодителя, явл.Дочерн.`). Группа **Hierarchy**.
7. **`Process` → `[subProcess] (ProcessT)`**: `7 имеетРебенка, подпроцесс [subProcess]` (обратное — `имеетРодителя`). Группа **Hierarchy**.
8. **`[Предыдущий, previousProcess] (ProcessT)` → `Process`**: `8 имеетПоследующий` (обратное — `имеетПредыдущий, явл.След.`). Группа **Workflow**.
9. **`Process` → `[Следующий, nextProcess] (ProcessT)`**: `9 имеетПоследующий [nextProcess]` (обратное — `имеетПредыдущий, явл.След.`). Группа **Workflow**.
10. **`externalSuperProcess (ProcessT)` ← `Process`**: связь 10 — «заимствован подпроцессом в сторонний — "нематеринский" процесс» / «входит подпроцессом в сторонний — "нематеринский" процесс». В таблице: субъект `externalSuperProcess`, предикат `заимствует`, обратный `заимствован, сам включен`, объект `Process`. Группа **Adopt**.
11. **`externalSubProcess (ProcessT)` ← `Process`**: связь 11 — «заимствует (содержит сторонний — "нематеринский" подпроцесс)». В таблице: субъект `externalSubProcess`, предикат `заимствован`, обратный `заимствует, включает`, объект `Process`. Группа **Adopt**.

### 1.4. Визуальные формы и сокращения

- **`Input`, `Output`, `M&I-resource`** изображены прямоугольными карточками (голубой и синий цвета).
- **`Role`** — жёлтый овал (исполнитель/роль).
- **`Tool`** — бирюзовый прямоугольник (инструмент).
- **`externalSuperProcess`, `externalSubProcess`** — шевроны/стрелочные блоки, направленные влево (внешние/заимствованные процессы).
- **Сокращения внизу слева:**
  - `M&I` — `material object \ information object (information)`, материальные объекты и информация (документы).
  - `I/O` — `Input \ Output`, входы и выходы (заготовка — материалы \ результат).

---

## 2. Текстовое описание VADO v0.1

**VADO v0.1** — онтология представления процесса со стороны VAD. Она состоит из двух модулей:

1. **`VADO`** — базовый модуль (метамодель). Задаёт `ProcessT`, `ObjectT`, 5 слотов `ObjectT` (`Input`, `Output`, `M&I-resource`, `Role`, `Tool`), 11 семантических утверждений (объектных свойств и их обратных), взаимоисключение слотов и единственное ограничение кардинальности (`имеетРодителя` ≤ 1).
2. **`VADOapp`** — прикладной модуль. Импортирует `VADO` через `owl:imports` и задаёт типы предметов (`Предмет` → `Заготовка`, `Изделие`) и документов (`Документ` → `ШаблонДокумента`, `ПодписанныйДокумент`). Состояния объектов в VADO v0.1 моделируются **подклассами**, а не отдельным свойством `hasState`.

**Семантика `Input` vs `M&I-resource`:**
- **`Input`** — расходуемый/преобразуемый объект (материал, сырьё, заявление клиента). Он изменяется или потребляется в ходе процесса (гвозди, доска).
- **`M&I-resource`** — неизменяемый материальный или информационный ресурс (регламент, СЭД, клей как средство). Он используется в процессе, но не преобразуется в выход.
- **`Role`** — исполнитель (человек/должность/подразделение: столяр, секретарь). Это **не** `M&I-resource`.
- **`Tool`** — инструмент/средство (стамеска, молоток, СЭД). Это **не** `M&I-resource`.

**Взаимоисключение:**
- `ProcessT` и `ObjectT` взаимоисключающие.
- 5 слотов `ObjectT` (`Input`, `Output`, `M&I-resource`, `Role`, `Tool`) попарно взаимоисключающие: один и тот же экземпляр в рамках одного процесса не может быть одновременно, например, `Input` и `Role`.
- Роли процесса в VAD-виде (`SuperProcessRole`, `SubProcessRole`, `ExternalSuperProcessRole`, `ExternalSubProcessRole`) также объявлены взаимоисключающими для контекста одного представления.
- Подклассы состояний (`Заготовка`/`Изделие`, `ШаблонДокумента`/`ПодписанныйДокумент`) взаимоисключающие.

**Импорт:**
- `VADOapp` содержит `owl:imports <http://example.org/vado>`.
- ABox-файлы содержат `owl:imports <http://example.org/vadoapp>` (транзитивно подтягивается и `VADO`). При необходимости можно явно указать оба импорта — это не ошибка, но избыточно.

---

## 3. Схема метамодели VADO v0.1 (Mermaid, flowchart)

Используются разные фигуры: **`ProcessT`** — прямоугольник `["..."]`, **`ObjectT`** — стадион/скруглённый `(["..."])`. Внутри подписей активно используется `<br/>`.

```mermaid
flowchart TB
    subgraph IO["Группа I/O"]
        IN(["Input<br/>(ObjectT)"])
        OUT(["Output<br/>(ObjectT)"])
    end

    subgraph RES["Группа Resource"]
        MI(["M&I-resource<br/>(ObjectT)"])
        ROLE(["Role<br/>(ObjectT)"])
        TOOL(["Tool<br/>(ObjectT)"])
    end

    subgraph HIER["Группа Hierarchy"]
        SUP["superProcess<br/>(ProcessT)"]
        SUB["subProcess<br/>(ProcessT)"]
    end

    subgraph EXT["Группа Adopt"]
        ESUP["externalSuperProcess<br/>(ProcessT)"]
        ESUB["externalSubProcess<br/>(ProcessT)"]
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

## 4. TBOX, файл 1: базовая метамодель `VADO.ttl`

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
    rdfs:comment "Базовая метамодель VAD-представления процесса."@ru .  # Описание

# ===== БАЗОВЫЕ КЛАССЫ =====
:ProcessT a owl:Class ;                                         # Создание класса ProcessT
    rdfs:label "ProcessType" ;                                  # Ярлык ProcessType
    rdfs:comment "Процесс (функция) в VAD-представлении."@ru .  # Описание

:ObjectT a owl:Class ;                                          # Создание класса ObjectT
    rdfs:label "ObjectType" ;                                   # Ярлык ObjectType
    rdfs:comment "Объект, участвующий в VAD-представлении."@ru . # Описание

:ProcessT owl:disjointWith :ObjectT .                           # ProcessT и ObjectT взаимоисключающие

# ===== СЛОТЫ ObjectT =====
:Input a owl:Class ;                                            # Создание класса Input
    rdfs:subClassOf :ObjectT ;                                  # Input — подкласс ObjectT
    rdfs:label "Input" ;
    rdfs:comment "Вход процесса (преобразуемый/расходуемый объект)."@ru .

:Output a owl:Class ;                                           # Создание класса Output
    rdfs:subClassOf :ObjectT ;                                  # Output — подкласс ObjectT
    rdfs:label "Output" ;
    rdfs:comment "Выход процесса (результат)."@ru .

:MAndIResource a owl:Class ;                                    # Создание класса M&I-resource
    rdfs:subClassOf :ObjectT ;                                  # M&I-resource — подкласс ObjectT
    rdfs:label "M&I-resource" ;
    rdfs:comment "Материальный или информационный ресурс, не изменяющийся в ходе процесса."@ru .

:Role a owl:Class ;                                             # Создание класса Role
    rdfs:subClassOf :ObjectT ;                                  # Role — подкласс ObjectT
    rdfs:label "Role" ;
    rdfs:comment "Исполнитель (роль)."@ru .

:Tool a owl:Class ;                                             # Создание класса Tool
    rdfs:subClassOf :ObjectT ;                                  # Tool — подкласс ObjectT
    rdfs:label "Tool" ;
    rdfs:comment "Инструмент (средство выполнения)."@ru .

# ===== ВЗАИМОИСКЛЮЧЕНИЕ 5 СЛОТОВ ObjectT =====
:Input owl:disjointWith :Output .                               # Input и Output не пересекаются
:Input owl:disjointWith :MAndIResource .                        # Input и M&I-resource не пересекаются
:Input owl:disjointWith :Role .                                 # Input и Role не пересекаются
:Input owl:disjointWith :Tool .                                 # Input и Tool не пересекаются
:Output owl:disjointWith :MAndIResource .                       # Output и M&I-resource не пересекаются
:Output owl:disjointWith :Role .                                # Output и Role не пересекаются
:Output owl:disjointWith :Tool .                                # Output и Tool не пересекаются
:MAndIResource owl:disjointWith :Role .                         # M&I-resource и Role не пересекаются
:MAndIResource owl:disjointWith :Tool .                         # M&I-resource и Tool не пересекаются
:Role owl:disjointWith :Tool .                                  # Role и Tool не пересекаются

# ===== РОЛИ ПРОЦЕССА (для взаимоисключения) =====
:SuperProcessRole a owl:Class ;                                 # Роль процесса в позиции superProcess
    rdfs:subClassOf :ProcessT ;
    rdfs:label "SuperProcessRole" .

:SubProcessRole a owl:Class ;                                   # Роль процесса в позиции subProcess
    rdfs:subClassOf :ProcessT ;
    rdfs:label "SubProcessRole" .

:ExternalSuperProcessRole a owl:Class ;                         # Роль процесса в позиции externalSuperProcess
    rdfs:subClassOf :ProcessT ;
    rdfs:label "ExternalSuperProcessRole" .

:ExternalSubProcessRole a owl:Class ;                           # Роль процесса в позиции externalSubProcess
    rdfs:subClassOf :ProcessT ;
    rdfs:label "ExternalSubProcessRole" .

# ===== ВЗАИМОИСКЛЮЧЕНИЕ РОЛЕЙ ПРОЦЕССА =====
:SuperProcessRole owl:disjointWith :SubProcessRole .            # super и sub не пересекаются
:SuperProcessRole owl:disjointWith :ExternalSuperProcessRole .  # super и externalSuper не пересекаются
:SuperProcessRole owl:disjointWith :ExternalSubProcessRole .    # super и externalSub не пересекаются
:SubProcessRole owl:disjointWith :ExternalSuperProcessRole .    # sub и externalSuper не пересекаются
:SubProcessRole owl:disjointWith :ExternalSubProcessRole .      # sub и externalSub не пересекаются
:ExternalSuperProcessRole owl:disjointWith :ExternalSubProcessRole .  # externalSuper и externalSub не пересекаются

# ===== ГРУППА I/O: СВОЙСТВА =====
:являетсяВходом a owl:ObjectProperty ;                          # Предикат «объект является входом»
    rdfs:label "являетсяВходом" ;
    rdfs:domain :Input ;                                        # Домен — Input
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетВход .                                  # Обратный предикат

:имеетВход a owl:ObjectProperty ;                               # Предикат «процесс имеет вход»
    rdfs:label "имеетВход" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :Input .                                         # Диапазон — Input

:являетсяВыходом a owl:ObjectProperty ;                         # Предикат «объект является выходом»
    rdfs:label "являетсяВыходом" ;
    rdfs:domain :Output ;                                       # Домен — Output
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетВыход .                                 # Обратный предикат

:имеетВыход a owl:ObjectProperty ;                              # Предикат «процесс имеет выход»
    rdfs:label "имеетВыход" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :Output .                                        # Диапазон — Output

# ===== ГРУППА RESOURCE: СВОЙСТВА =====
:являетсяРесурсом a owl:ObjectProperty ;                        # Предикат «M&I является ресурсом»
    rdfs:label "являетсяРесурсом(M&I)" ;
    rdfs:domain :MAndIResource ;                                # Домен — MAndIResource
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетРесурс .                                # Обратный предикат

:имеетРесурс a owl:ObjectProperty ;                             # Предикат «процесс имеет ресурс»
    rdfs:label "имеетРесурс(M&I)" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :MAndIResource .                                 # Диапазон — MAndIResource

:являетсяИсполнителем a owl:ObjectProperty ;                    # Предикат «Role — исполнитель»
    rdfs:label "являетсяИсполнителем" ;
    rdfs:domain :Role ;                                         # Домен — Role
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетИсполнителя .                           # Обратный предикат

:имеетИсполнителя a owl:ObjectProperty ;                        # Предикат «процесс имеет исполнителя»
    rdfs:label "имеетИсполнителя" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :Role .                                          # Диапазон — Role

:являетсяИнструментом a owl:ObjectProperty ;                    # Предикат «Tool — инструмент»
    rdfs:label "являетсяИнструментом" ;
    rdfs:domain :Tool ;                                         # Домен — Tool
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :используетИнструмент .                       # Обратный предикат

:используетИнструмент a owl:ObjectProperty ;                    # Предикат «процесс использует инструмент»
    rdfs:label "используетИнструмент" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :Tool .                                          # Диапазон — Tool

# ===== ГРУППА HIERARCHY: СВОЙСТВА =====
:имеетРодителя a owl:ObjectProperty ;                           # Предикат «процесс имеет родителя»
    rdfs:label "имеетРодителя" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетРебенка .                               # Обратный предикат

:имеетРебенка a owl:ObjectProperty ;                            # Предикат «процесс имеет ребёнка»
    rdfs:label "имеетРебенка, подпроцессы" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT .                                      # Диапазон — ProcessT

# ===== ГРУППА WORKFLOW: СВОЙСТВА =====
:имеетПоследующий a owl:ObjectProperty ;                        # Предикат «процесс имеет следующий»
    rdfs:label "имеетПоследующий" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :имеетПредыдущий .                            # Обратный предикат

:имеетПредыдущий a owl:ObjectProperty ;                         # Предикат «процесс имеет предыдущий»
    rdfs:label "имеетПредыдущий" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT .                                      # Диапазон — ProcessT

# ===== ГРУППА ADOPT: СВОЙСТВА =====
:заимствует a owl:ObjectProperty ;                              # Предикат «процесс заимствует другой»
    rdfs:label "заимствует" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT ;                                      # Диапазон — ProcessT
    owl:inverseOf :заимствован .                                # Обратный предикат

:заимствован a owl:ObjectProperty ;                             # Предикат «процесс заимствован»
    rdfs:label "заимствован" ;
    rdfs:domain :ProcessT ;                                     # Домен — ProcessT
    rdfs:range :ProcessT .                                      # Диапазон — ProcessT

# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ (только для имеетРодителя) =====
:RestrParentMax1 a owl:Restriction ;                            # Именованный класс ограничения
    owl:onProperty :имеетРодителя ;                             # Ограничение на свойство «имеетРодителя»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;   # Не более одного значения
    owl:onClass :ProcessT ;                                     # Значение типа ProcessT
    rdfs:comment "У процесса не более одного родителя."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .                    # Все экземпляры ProcessT подчиняются ограничению
```

### Схема для `VADO.ttl` (Mermaid, flowchart)

```mermaid
flowchart TB
    subgraph IO["Группа I/O"]
        IN(["Input<br/>(ObjectT)"])
        OUT(["Output<br/>(ObjectT)"])
    end

    subgraph RES["Группа Resource"]
        MI(["M&I-resource<br/>(ObjectT)"])
        ROLE(["Role<br/>(ObjectT)"])
        TOOL(["Tool<br/>(ObjectT)"])
    end

    subgraph PROC["ProcessT"]
        P["ProcessType"]
        R1["SuperProcessRole"]
        R2["SubProcessRole"]
        R3["ExternalSuperProcessRole"]
        R4["ExternalSubProcessRole"]
        RMAX[":RestrParentMax1"]
    end

    IN -->|"rdfs:subClassOf"| O(["ObjectType"])
    OUT -->|"rdfs:subClassOf"| O
    MI -->|"rdfs:subClassOf"| O
    ROLE -->|"rdfs:subClassOf"| O
    TOOL -->|"rdfs:subClassOf"| O

    R1 -->|"rdfs:subClassOf"| P
    R2 -->|"rdfs:subClassOf"| P
    R3 -->|"rdfs:subClassOf"| P
    R4 -->|"rdfs:subClassOf"| P
    P -->|"rdfs:subClassOf"| RMAX

    P -.->|"owl:disjointWith"| O
```

---

## 5. TBOX, файл 2: прикладная типология `VADOapp.ttl`

```turtle
# ===== ПРЕФИКСЫ =====
@prefix : <http://example.org/vado#> .                          # Базовый префикс VADO
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# ===== ОБЪЯВЛЕНИЕ ОНТОЛОГИИ =====
:VADOapp a owl:Ontology ;                                       # Создание прикладной онтологии
    rdfs:label "VADO v0.1 Applied"@en ;                         # Имя
    rdfs:comment "Прикладная типология предметов и документов."@ru ;
    owl:imports <http://example.org/vado> .                     # Семантический импорт базовой метамодели VADO

# ===== ТИПОЛОГИЯ «ПРЕДМЕТ» =====
:Predmet a owl:Class ;                                          # Создание класса «Предмет»
    rdfs:subClassOf :ObjectT ;                                  # Подкласс ObjectT
    rdfs:label "Предмет" ;
    rdfs:comment "Материальный объект."@ru .

:Zagotovka a owl:Class ;                                        # Создание класса «Заготовка»
    rdfs:subClassOf :Predmet ;                                  # Подкласс Предмет
    rdfs:label "Заготовка" ;
    rdfs:comment "Предмет в состоянии заготовки."@ru .

:Izdelye a owl:Class ;                                          # Создание класса «Изделие»
    rdfs:subClassOf :Predmet ;                                  # Подкласс Предмет
    rdfs:label "Изделие" ;
    rdfs:comment "Предмет в состоянии изделия."@ru .

:Zagotovka owl:disjointWith :Izdelye .                          # Заготовка и Изделие взаимоисключающие

# ===== ТИПОЛОГИЯ «ДОКУМЕНТ» =====
:Document a owl:Class ;                                         # Создание класса «Документ»
    rdfs:subClassOf :ObjectT ;                                  # Подкласс ObjectT
    rdfs:label "Документ" ;
    rdfs:comment "Документ."@ru .

:ShablonDokumenta a owl:Class ;                                 # Создание класса «ШаблонДокумента»
    rdfs:subClassOf :Document ;                                 # Подкласс Документ
    rdfs:label "ШаблонДокумента" ;
    rdfs:comment "Документ в состоянии шаблона."@ru .

:PodpisannyDokument a owl:Class ;                               # Создание класса «ПодписанныйДокумент»
    rdfs:subClassOf :Document ;                                 # Подкласс Документ
    rdfs:label "ПодписанныйДокумент" ;
    rdfs:comment "Документ в состоянии подписанного."@ru .

:ShablonDokumenta owl:disjointWith :PodpisannyDokument .        # Шаблон и Подписанный взаимоисключающие
```

### Схема для `VADOapp.ttl` (Mermaid, flowchart)

```mermaid
flowchart TB
    O(["ObjectType<br/>(ObjectT)"])
    PR(["Предмет"])
    DOC(["Документ"])
    Z(["Заготовка"])
    I(["Изделие"])
    SH(["ШаблонДокумента"])
    PD(["ПодписанныйДокумент"])

    PR -->|"rdfs:subClassOf"| O
    DOC -->|"rdfs:subClassOf"| O
    Z -->|"rdfs:subClassOf"| PR
    I -->|"rdfs:subClassOf"| PR
    SH -->|"rdfs:subClassOf"| DOC
    PD -->|"rdfs:subClassOf"| DOC

    Z -.->|"owl:disjointWith"| I
    SH -.->|"owl:disjointWith"| PD
```

---

## 6. ABOX-примеры

### 6.1. ABOX 1 — изготовление табуретки (`Предмет`)

В этом примере вокруг `proc_stool_01` используется ровно по одному предикату каждого из 11 типов (один Input, один Output, один M&I-resource, один Role, один Tool, один super, один sub, один previous, один next, один externalSuper, один externalSub). Столяр — `Role`, стамеска — `Tool`, доска — `Zagotovka + Input`, табуретка — `Izdelye + Output`, клей — `M&I-resource`.

```turtle
# ===== ПРЕФИКСЫ =====
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# ===== ОБЪЯВЛЕНИЕ ABOX =====
:ABOX1 a owl:Ontology ;                                         # Файл данных (ABox)
    owl:imports <http://example.org/vadoapp> ,                  # Импорт прикладной онтологии
                <http://example.org/vado> .                     # Импорт базовой онтологии

# ===== ПРОЦЕССЫ =====
:proc_furniture_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01
    rdfs:label "Произвести мебель" ;
    :имеетРебенка :proc_stool_01 .                              # 6: имеет ребёнка (subProcess)

:proc_stool_01 a :ProcessT ;                                    # Создание экземпляра ProcessT №01 (currentProcess)
    rdfs:label "Изготовить табуретку" ;
    :имеетРодителя :proc_furniture_01 ;                         # 7: имеет родителя (superProcess)
    :имеетПредыдущий :proc_cut_01 ;                             # 8: имеет предыдущий (previousProcess)
    :имеетПоследующий :proc_paint_01 .                          # 9: имеет следующий (nextProcess)

:proc_cut_01 a :ProcessT ;                                      # Создание экземпляра ProcessT №01
    rdfs:label "Распилить заготовку" ;
    :имеетПоследующий :proc_stool_01 .                          # 8: имеет следующий

:proc_paint_01 a :ProcessT ;                                    # Создание экземпляра ProcessT №01
    rdfs:label "Покрасить табуретку" ;
    :имеетПредыдущий :proc_stool_01 .                           # 9: имеет предыдущий

:proc_ext_super_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01
    rdfs:label "Производство корпусной мебели" ;
    :заимствует :proc_stool_01 .                                # 10: заимствует (externalSuperProcess)

:proc_ext_sub_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01
    rdfs:label "Проверка качества" ;
    :заимствован :proc_stool_01 .                               # 11: заимствован (externalSubProcess)

# ===== ОБЪЕКТЫ =====
:doska_01 a :Zagotovka, :Input ;                                # Создание экземпляра Zagotovka №01 + Input
    rdfs:label "Доска 40×200×2000" ;
    :являетсяВходом :proc_stool_01 .                            # 1: является входом

:taburetka_01 a :Izdelye, :Output ;                             # Создание экземпляра Izdelye №01 + Output
    rdfs:label "Табуретка складная" ;
    :являетсяВыходом :proc_stool_01 .                           # 2: является выходом

:kley_01 a :MAndIResource ;                                     # Создание экземпляра M&I-resource №01
    rdfs:label "Клей ПВА" ;
    :являетсяРесурсом :proc_stool_01 .                          # 3: является ресурсом (неизменяемый)

:stolyar_01 a :Role ;                                           # Создание экземпляра Role №01 (исполнитель)
    rdfs:label "Столяр" ;
    :являетсяИсполнителем :proc_stool_01 .                      # 4: является исполнителем

:stameska_01 a :Tool ;                                          # Создание экземпляра Tool №01 (инструмент)
    rdfs:label "Стамеска" ;
    :являетсяИнструментом :proc_stool_01 .                      # 5: является инструментом
```

#### Схема ABOX 1 (Mermaid, flowchart, `<br/>`, разные фигуры)

```mermaid
flowchart TB
    subgraph PR["Процессы (ProcessT)"]
        PF["proc_furniture_01<br/>ProcessType"]
        PS["proc_stool_01<br/>currentProcess"]
        PC["proc_cut_01<br/>previousProcess"]
        PP["proc_paint_01<br/>nextProcess"]
        PES["proc_ext_super_01<br/>externalSuperProcess"]
        PEB["proc_ext_sub_01<br/>externalSubProcess"]
    end

    subgraph OB["Объекты (ObjectT)"]
        D(["doska_01<br/>Zagotovka<br/>Input"])
        T(["taburetka_01<br/>Izdelye<br/>Output"])
        K(["kley_01<br/>M&I-resource"])
        S(["stolyar_01<br/>Role"])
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
    K -->|"3: являетсяРесурсом"| PS
    S -->|"4: являетсяИсполнителем"| PS
    ST -->|"5: являетсяИнструментом"| PS
```

---

### 6.2. ABOX 2 — документы (`Документ`)

```turtle
# ===== ПРЕФИКСЫ =====
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# ===== ОБЪЯВЛЕНИЕ ABOX =====
:ABOX2 a owl:Ontology ;                                         # Файл данных (ABox)
    owl:imports <http://example.org/vadoapp> ,                  # Импорт прикладной онтологии
                <http://example.org/vado> .                     # Импорт базовой онтологии

# ===== ПРОЦЕССЫ =====
:proc_docflow_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01
    rdfs:label "Документооборот" ;
    :имеетРебенка :proc_sign_01 .                               # 6: имеет ребёнка

:proc_sign_01 a :ProcessT ;                                     # Создание экземпляра ProcessT №01 (currentProcess)
    rdfs:label "Подписать заявление" ;
    :имеетРодителя :proc_docflow_01 ;                           # 7: имеет родителя
    :имеетПредыдущий :proc_create_01 ;                          # 8: имеет предыдущий
    :имеетПоследующий :proc_register_01 .                       # 9: имеет следующий

:proc_create_01 a :ProcessT ;                                   # Создание экземпляра ProcessT №01
    rdfs:label "Создать заявление" ;
    :имеетПоследующий :proc_sign_01 .                           # 8: имеет следующий

:proc_register_01 a :ProcessT ;                                 # Создание экземпляра ProcessT №01
    rdfs:label "Зарегистрировать заявление" ;
    :имеетПредыдущий :proc_sign_01 .                            # 9: имеет предыдущий

:proc_ext_super_01 a :ProcessT ;                                # Создание экземпляра ProcessT №01
    rdfs:label "Административный регламент" ;
    :заимствует :proc_sign_01 .                                 # 10: заимствует

:proc_ext_sub_01 a :ProcessT ;                                  # Создание экземпляра ProcessT №01
    rdfs:label "Проверка контрагента" ;
    :заимствован :proc_sign_01 .                                # 11: заимствован

# ===== ОБЪЕКТЫ =====
:zayavlenie_01 a :ShablonDokumenta, :Input ;                    # Создание экземпляра ShablonDokumenta №01 + Input
    rdfs:label "Заявление клиента (шаблон)" ;
    :являетсяВходом :proc_sign_01 .                             # 1: является входом

:zayavlenie_podpisano_01 a :PodpisannyDokument, :Output ;       # Создание экземпляра PodpisannyDokument №01 + Output
    rdfs:label "Заявление клиента (подписанное)" ;
    :являетсяВыходом :proc_sign_01 .                            # 2: является выходом

:reglament_01 a :MAndIResource ;                                # Создание экземпляра M&I-resource №01
    rdfs:label "Регламент подписания заявлений" ;
    :являетсяРесурсом :proc_sign_01 .                           # 3: является ресурсом

:sekretar_01 a :Role ;                                          # Создание экземпляра Role №01
    rdfs:label "Секретарь" ;
    :являетсяИсполнителем :proc_sign_01 .                       # 4: является исполнителем

:sed_01 a :Tool ;                                               # Создание экземпляра Tool №01
    rdfs:label "СЭД «Дело»" ;
    :являетсяИнструментом :proc_sign_01 .                       # 5: является инструментом
```

#### Схема ABOX 2 (Mermaid, flowchart, `<br/>`, разные фигуры)

```mermaid
flowchart TB
    subgraph PR["Процессы (ProcessT)"]
        PD["proc_docflow_01<br/>ProcessType"]
        PS["proc_sign_01<br/>currentProcess"]
        PCR["proc_create_01<br/>previousProcess"]
        PRG["proc_register_01<br/>nextProcess"]
        PES["proc_ext_super_01<br/>externalSuperProcess"]
        PEB["proc_ext_sub_01<br/>externalSubProcess"]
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

## 7. Подробная справка: TBox и ABox как база знаний

### 7.1. Что такое TBox и ABox

В дескрипционной логике (DL) и OWL онтология разделяется на два компонента:

- **TBox (Terminological Box)** — «терминологическая» часть. Содержит **схему знаний**: объявления классов, свойств, иерархии, ограничений, аксиом взаимоисключения. TBox отвечает на вопрос: *«Какие сущности бывают в предметной области и как они логически связаны?»*
- **ABox (Assertional Box)** — «ассерторическая» часть. Содержит **факты** о конкретных экземплярах: какой индивид принадлежит какому классу, какие связи установлены между индивидами. ABox отвечает на вопрос: *«Какие конкретные объекты и ситуации существуют в модели?»*

Вместе TBox + ABox образуют **базу знаний (Knowledge Base, KB)**. Это стандартная архитектура в OWL 2 ([W3C OWL 2 Primer, §4](https://www.w3.org/TR/owl2-primer/#TBox_ABox)).

### 7.2. Зачем нужно разделение (практические причины)

1. **Переиспользование схемы.** TBox (`VADO` + `VADOapp`) — это «конструктор» для любой VAD-модели. Один и тот же TBox используется для модели изготовления табуретки, модели документооборота, модели банковского процесса и т.д. ABox меняется, TBox — нет.
2. **Логический вывод.** Ризонер (HermiT, Pellet, FaCT++) работает поверх KB: он классифицирует экземпляры ABox по TBox-аксиомам. Например, из `:stolyar_01 a :Role` и аксиомы `:Role owl:disjointWith :MAndIResource` ризонер выведет, что `:stolyar_01` не является `M&I-resource`. Если бы аксиомы и факты были смешаны, такой вывод был бы невозможен.
3. **Валидация.** Ограничения TBox (например, `:RestrParentMax1` — не более одного родителя) автоматически проверяются на ABox. Если в ABox появится процесс с двумя родителями, ризонер (или SHACL) сообщит о противоречии.
4. **Модульность и версионирование.** TBox можно менять независимо от ABox (например, добавить новый слот `ObjectT`), и ABox автоматически наследует изменения. И наоборот: ABox можно обновлять (добавлять новые процессы/документы), не трогая TBox.
5. **Совместная работа.** Разные команды могут поддерживать разные части: архитекторы — TBox, аналитики — ABox. Это разделение ответственности.
6. **Семантические запросы.** SPARQL-запросы могут формулироваться как на уровне TBox («найти все подклассы `ObjectT`»), так и на уровне ABox («найти все процессы с ресурсом `Регламент`»), что расширяет аналитические возможности.

### 7.3. Как это работает в VADO v0.1

- **TBox** — файлы `VADO.ttl` (метамодель) и `VADOapp.ttl` (типология). Они объявляют классы, свойства, взаимоисключения, кардинальности.
- **ABox** — файлы `ABOX1` (табуретка) и `ABOX2` (документы). Они импортируют TBox через `owl:imports` и содержат только факты: экземпляры и связи.
- **Важно:** `@prefix` в Turtle — это только синтаксическое сокращение IRI. Он **не загружает** аксиомы другой онтологии. Для загрузки используется `owl:imports` ([W3C OWL 2 Structural Specification, §3.4 Imports](https://www.w3.org/TR/owl2-syntax/#Imports)). Встроенные словари `owl:`, `rdf:`, `rdfs:` работают без импорта, потому что их семантика — часть самого языка OWL/RDF.

### 7.4. Иллюстрированные источники по TBox/ABox

| Источник | Что содержит | Ссылка |
|---|---|---|
| **W3C OWL 2 Primer, §4 «TBox and ABox»** | Определения TBox/ABox, схема базы знаний | [w3.org/TR/owl2-primer/#TBox_ABox](https://www.w3.org/TR/owl2-primer/#TBox_ABox) |
| **Stanford Protégé Documentation: OWL Ontologies** | Практические иллюстрации разделения классов (TBox) и индивидов (ABox) в редакторе Protégé | [protege.stanford.edu](https://protege.stanford.edu/products.php) |
| **W3C OWL 2 Structural Specification, §3.4 Imports** | Формальное описание `owl:imports` | [w3.org/TR/owl2-syntax/#Imports](https://www.w3.org/TR/owl2-syntax/#Imports) |
| **W3C RDF 1.1 Turtle, §2.4** | `@prefix` как синтаксическая директива, не импорт | [w3.org/TR/turtle/#sec-prefix](https://www.w3.org/TR/turtle/#sec-prefix) |

---

## 8. Список источников (Markdown)

1. [ARIS Method Manual, Version 10.0 – Service Release 7 (Software AG)](https://documentation.softwareag.com/aris/Connect/10-0sr7/ycs10-0sr7e/10-0sr7_Method_Manual.pdf) — официальное руководство ARIS; раздел VAD.
2. [ARIS Method Reference (docs.aris.com)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) — таблица связей `Function` в VAD.
3. [ARIS Architect Help: Wertschöpfungskettendiagramm](https://docs.aris.com/latest/yaa-architect/de/427643-wertschöpfungskettendiagramm.html) — моделирующие конвенции VAD.
4. [W3C OWL 2 Web Ontology Language Primer](https://www.w3.org/TR/owl2-primer/) — TBox/ABox, кардинальности, `owl:imports`.
5. [W3C OWL 2 Structural Specification and Functional-Style Syntax](https://www.w3.org/TR/owl2-syntax/#Imports) — формальный импорт онтологий.
6. [W3C OWL Web Ontology Language Guide](https://www.w3.org/TR/owl-guide/#5) — `owl:disjointWith`.
7. [W3C RDF 1.1 Turtle](https://www.w3.org/TR/turtle/) — `@prefix`, синтаксис Turtle.
8. [W3C RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/#section-blank-nodes) — blank nodes и их семантика.
9. [Stanford Protégé: Ontology Editing](https://protege.stanford.edu/products.php) — практическая работа с TBox/ABox.
10. [Mermaid Flowchart Syntax](https://mermaid.js.org/syntax/flowchart.html) — фигуры узлов, подписи, `<br/>`.
11. [Santos Jr., Almeida, Pianissolla (2011). Uncovering the organisational modelling and business process modelling languages in the ARIS method](https://www.inderscienceonline.com/doi/abs/10.1504/IJBPIM.2011.040609) — онтологический анализ метамодели ARIS.
12. [Santos Jr., Almeida, Guizzardi (2013). An ontology-based analysis and semantics for organizational structure modeling in the ARIS method](https://www.sciencedirect.com/science/article/abs/pii/S0306437912001263) — онтологический анализ ARIS.
13. [Arena et al. (2019). Semantic Model-Driven PLM Data Interoperability](https://link.springer.com/content/pdf/10.1007/978-3-030-30000-5_38.pdf) — онтология IDEF0 и ICOM.
14. [Cisternino et al. (2008). Ontology-Based Knowledge Management Systems for the New Product Development Acceleration](https://ieeexplore.ieee.org/document/4627245) — IDEF0 и OWL-онтологии.
15. [Jung et al. (2015). Using formal methods to scope performance challenges for Smart Manufacturing Systems](https://www.nist.gov/publications/using-formal-methods-scope-performance-challenges-smart-manufacturing-systems) — онтология IDEF0 для отображения SCOR/SIMA.

---

## 9. Итог

- Приведено подробное описание приложенной схемы `Process.VAD (VADO version 0.1)` со всеми 11 связями, группами, классификацией `Process&Object Class` и сокращениями.
- TBOX разделён на `VADO.ttl` (метамодель) и `VADOapp.ttl` (типология), `VADOapp` использует `owl:imports`.
- Все Turtle-фрагменты переписаны в многострочном синтаксисе с подробными комментариями.
- Mermaid-схемы используют `flowchart` с `<br/>`, разные фигуры для `ProcessT` и `ObjectT`.
- В ABOX-примерах учтено: столяр — `Role`, стамеска — `Tool`, доска — `Zagotovka + Input`, табуретка — `Izdelye + Output`, клей — `M&I-resource`; по одному предикату каждого типа вокруг `currentProcess`.
- Дана подробная справка о TBox/ABox как базе знаний и список источников без Habr и GitHub.
