# VADO v0.1
**Part I. VAD MetaModel** (читай Введение) показана в https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md  
Ниже - текст, созданный ИИ, с незначительными правками неИИ.  
Промпт типа: По Введению создай онтологию (TBox) с примерами (ABox). 

---
**Part II. VAD Ontology**

## 1. Концептуальные основания: VADO как фрагмент Process Ontology и SUMO

Согласно [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md), VADO v0.1 — это **фрагмент Process Ontology** (будущей), а та, в свою очередь, — фрагмент (видимо новой, процессно-ориентированной) **Upper Ontology**. В качестве верхнеуровневой онтологии можно как пример, т.е. "условно", считать **SUMO** (Standard Upper Merged Ontology).

В SUMO ветка `Physical` разделяется на два **взаимоисключающих** класса:

- **`Object`** — сущность, которая «continues through time»; все её пространственные части присутствуют одновременно. 
- **`Process`** — сущность, которая «happens rather than endures»; она имеет **временные части (stages)**, а не пространственные. 

В SUMO явно зафиксировано: `(disjoint Object Process)`. disjoint - это функция \ предикат, которая устанавливает, что два понятия (Object Process) - взаимоисключающие. 

| SUMO | Смысл | Соответствие в VADO v0.1 |
|---|---|---|
| `Physical` | Всё, что имеет пространственно-временные характеристики | Общий контекст |
| `Process` | Динамическая сущность, разворачивающаяся во времени | `ProcessT` |
| `Object` | Статическая сущность, части которой существуют одновременно | `ObjectT` |
| `IntentionalProcess` | Намеренный процесс (аналог бизнес-процесса) | `ProcessT` в бизнес-контексте |
| `NaturalProcess` | Природный процесс, независимый от намерений | Не входит в VAD-вид |

`IntentionalProcess` - это синоним "нашего" бизнес-процесс, см. intentionalProcess в https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md 

**Практический вывод:** `ProcessT owl:disjointWith ObjectT` в VADO — это не произвольное решение, а проекция SUMO-аксиомы `(disjoint Object Process)`. В комментариях Turtle ниже это явно указано.

---

## 2. Аналогия с ARIS VAD

В [ARIS Method Reference](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) для VAD центральный объект — **`Function (OT_FUNC)`**, а не `Process`. В [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md) это отмечено как «правильное» с академической точки зрения: функция — аналог математической функции со своей областью определения и значений.

| Аспект | ARIS VAD | VADO v0.1 |
|---|---|---|
| Центральный объект | `Function (OT_FUNC)` | `ProcessT` (сознательно) |
| Число связей | ~70 утверждений в Method Reference | 11 явных утверждений + блок «Свойства» |
| Исполнитель | `Role` / `Organizational unit` → `Function` (`carries out`) | `Role` → `ProcessT` (`являетсяИсполнителем`) |
| Орг-единица | Отдельный смежный класс | Не входит в VAD-вид (привязывается отдельно) |
| Вход/выход | `Product/Service`, `Technical term` | `Input` / `Output` типа `ObjectT` |
| Заимствование | Прямого аналога нет | `extSuperProcess` / `extSubProcess` (`Adopt`) |

**Примечание**  
Я не понял различие, `has as output` vs `produces`, но раз ИИ настаивает, пусть будет:  
**Расхождение:** в ARIS VAD есть связи `has as output` и `produces`, различающиеся по семантике (общий выход vs производство `Product/Service`). В VADO v0.1 они сознательно сведены к одной связи `имеетВыход` / `являетсяВыходом`; это упрощение зафиксировано в ограничениях метамодели.

---

## 3. Ограничения метамодели VAD-вида

VAD — это **представление (viewpoint)**, а не полная онтология процесса. За рамками VADO v0.1 остаются:

- **События** (входные, промежуточные, выходные) — они входят в онтологию процесса (например, EPC), но не в VAD-вид.
- **Логические развилки** `AND` / `OR` / `XOR` детального workflow, детальнее http://www.workflowpatterns.com/
- **Состояния** объектов в явном виде (они присутствуют в EPC); в VADO v0.1 состояния моделируются **подклассами** (`Заготовка` / `Изделие`, `ШаблонДокумента` / `ПодписанныйДокумент`).

---

## 4. Семантика `Input` vs `M&I-resource` (критерий изменения состояния)

В [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md) критерий сформулирован так:

> «Всё, выступающее как Input, — будет изменено во время исполнения процесса… Если используемая в процессе сущность не претерпевает изменение, то она не относится к Input \ Output. Изменение объекта — изменение его состояния».

| Аспект | `Input` | `M&I-resource` |
|---|---|---|
| Изменяется / расходуется? | Да | Нет (в базовой модели — `const`) |
| Роль | «Сырьё» для преобразования | Средство / условие выполнения |
| Пример | Доска, заявление клиента | Сборочный чертеж, регламент, паспорт клиента |
| Привязка | К процессу | К процессу (не к исполнителю; инструменты привязаны к исполнителю) |

**Важно:** `Role` (столяр, секретарь) — это **исполнитель**, а `Tool` (стамеска, СЭД) — **инструмент**; ни то, ни другое не является `M&I-resource`.

---

## 5. Толковый словарь VADO v0.1

### 5.1. Объекты (`ObjectT`)

| Термин | Определение | Пример |
|---|---|---|
| `ObjectT` | Базовый класс объектов VAD-вида; всё, что не является процессом | — |
| `Input` | Объект, **изменяемый** в ходе процесса | Доска, заявление |
| `Output` | Результат процесса | Табуретка, подписанное заявление |
| `M&I-resource` | Неизменяемый материальный / информационный ресурс | Сборочный чертеж, регламент |
| `Role` | Исполнитель процесса (бизнес-роль) | Столяр, секретарь |
| `Tool` | Инструмент / средство выполнения | Стамеска, СЭД |

### 5.2. Предикаты (11 утверждений)

| № | Предикат | Обратный | Группа |
|---|---|---|---|
| 1 | `являетсяВходом` | `имеетВход` | I/O |
| 2 | `являетсяВыходом` | `имеетВыход` | I/O |
| 3 | `являетсяРесурсом(M&I)` | `имеетРесурс(M&I)` | Resource |
| 4 | `являетсяИсполнителем` | `имеетИсполнителя` | Resource |
| 5 | `являетсяИнструментом` | `используетИнструмент` | Resource |
| 6 | `имеетРебенка, подпроцессы` | `имеетРодителя` | Hierarchy |
| 7 | `имеетРодителя` | `имеетРебенка` | Hierarchy |
| 8 | `имеетПоследующий` | `имеетПредыдущий` | Workflow |
| 9 | `имеетПредыдущий` | `имеетПоследующий` | Workflow |
| 10 | `заимствует` | `заимствован` | Adopt |
| 11 | `заимствован` | `заимствует` | Adopt |

Полная версия:

| № | Субъект | Предикат | Обратный предикат | Объект | Группа |
|---|---|---|---|---|---|
| 1 | `Input (M&I)` | `являетсяВходом` | `имеетВход` | `Process` | I/O |
| 2 | `Output (M&I)` | `являетсяВыходом` | `имеетВыход` | `Process` | I/O |
| 3 | `M&I-resource` | `являетсяРесурсом(M&I)` | `имеетРесурс(M&I)` | `Process` | Resource |
| 4 | `Role` | `являетсяИсполнителем` | `имеетИсполнителя` | `Process` | Resource |
| 5 | `Tool` | `являетсяИнструментом` | `используетИнструмент` | `Process` | Resource |
| 6 | `superProcess` | `имеетРебенка, подпроцессы` | `имеетРодителя, явл.Дочерн.` | `Process` | Hierarchy |
| 7 | `subProcess` | `имеетРодителя` | `имеетРебенка, подпроцессы` | `Process` | Hierarchy |
| 8 | `previousProcess` | `имеетПоследующий` | `имеетПредыдущий, явл.След.` | `Process` | Workflow |
| 9 | `nextProcess` | `имеетПредыдущий, явл.След.` | `имеетПоследующий` | `Process` | Workflow |
| 10 | `extSuperProcess` | `заимствует` | `заимствован, сам включен` | `Process` | Adopt |
| 11 | `extSubProcess` | `заимствован` | `заимствует, включает` | `Process` | Adopt |


**Сокращение `ext`:** `extSuperProcess` / `extSubProcess` — это `externalSuperProcess` / `externalSubProcess` (от англ. *external* — «внешний»). В [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md) они описаны как «внешние процессы, adopt».

Замены:
- используетсяВпроцессе заменил на **являетсяРесурсом(M&I)** 
- используетРесурс(M&I) заменил на **имеетРесурс(M&I)**

---

## 6. TBOX, файл 1: `VADO.ttl` (расширенная базовая метамодель)

```turtle
# file VADO.ttl (TBox = ontology)
# ===== ПРЕФИКСЫ =====
@prefix : <http://example.org/vado#> .                          # Базовый префикс VADO
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # Встроенный словарь OWL
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .    # RDF
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .              # XSD
@prefix sumo: <http://www.ontologyportal.org/SUMO#> .           # Префикс SUMO (для комментариев и привязки)

# ===== ОБЪЯВЛЕНИЕ ОНТОЛОГИИ =====
:VADO a owl:Ontology ;                                          # Онтология VADO
    rdfs:label "VADO v0.1 MetaModel"@en ;
    rdfs:comment "Фрагмент Process Ontology, спроецированный на VAD-вид. Опирается на SUMO: Physical = Process ∪ Object, disjoint."@ru .

# ===== БАЗОВЫЕ КЛАССЫ (проекция SUMO) =====
:ProcessT a owl:Class ;                                         # Класс процессов (динамических сущностей)
    rdfs:label "ProcessType" ;
    rdfs:comment "Процесс (функция) в VAD-виде. В SUMO соответствует ветке Process (IntentionalProcess для бизнес-процессов)."@ru .

:ObjectT a owl:Class ;                                          # Класс объектов (статических сущностей)
    rdfs:label "ObjectType" ;
    rdfs:comment "Объект, участвующий в VAD-виде. В SUMO соответствует ветке Object."@ru .

:ProcessT owl:disjointWith :ObjectT .                           # Проекция SUMO-аксиомы (disjoint Object Process)

# ===== СЛОТЫ ObjectT =====
:Input a owl:Class ;                                            # Вход — изменяемый объект
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Input" ;
    rdfs:comment "Вход процесса: объект, изменяемый/расходуемый в ходе процесса."@ru .

:Output a owl:Class ;                                           # Выход — результат
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Output" ;
    rdfs:comment "Выход процесса: результат."@ru .

:MAndIResource a owl:Class ;                                    # M&I-resource — неизменяемый ресурс
    rdfs:subClassOf :ObjectT ;
    rdfs:label "M&I-resource" ;
    rdfs:comment "Неизменяемый материальный/информационный ресурс (в базовой модели — const)."@ru .

:Role a owl:Class ;                                             # Role — исполнитель (бизнес-роль)
    rdfs:subClassOf :ObjectT ;
    rdfs:label "Role" ;
    rdfs:comment "Исполнитель процесса (бизнес-роль, не DL-роль)."@ru .

:Tool a owl:Class ;                                             # Tool — инструмент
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

# ===== ГРУППА I/O =====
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

# ===== ГРУППА RESOURCE =====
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

# ===== ГРУППА HIERARCHY =====
:имеетРодителя a owl:ObjectProperty ;
    rdfs:label "имеетРодителя" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетРебенка .

:имеетРебенка a owl:ObjectProperty ;
    rdfs:label "имеетРебенка, подпроцессы" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ГРУППА WORKFLOW =====
:имеетПоследующий a owl:ObjectProperty ;
    rdfs:label "имеетПоследующий" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетПредыдущий .

:имеетПредыдущий a owl:ObjectProperty ;
    rdfs:label "имеетПредыдущий" ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ГРУППА ADOPT (ext = external, внешний) =====
:заимствует a owl:ObjectProperty ;
    rdfs:label "заимствует" ;
    rdfs:comment "Процесс заимствует extSuperProcess (ext = external)."@ru ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT ;
    owl:inverseOf :заимствован .

:заимствован a owl:ObjectProperty ;
    rdfs:label "заимствован" ;
    rdfs:comment "Процесс заимствован как extSubProcess (ext = external)."@ru ;
    rdfs:domain :ProcessT ;
    rdfs:range :ProcessT .

# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ (только имеетРодителя) =====
:RestrParentMax1 a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT ;
    rdfs:comment "У процесса не более одного родителя (superProcess)."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .
```

### 6.1 Mermaid VADO v0.1
Схема метамодели VADO v0.1 (Mermaid)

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

    subgraph EXT["Группа Adopt<br/>ext = external"]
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

## 7. TBOX, файл 2: `VADOapp.ttl` (прикладная типология)

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:VADOapp a owl:Ontology ;
    rdfs:label "VADO v0.1 Applied"@en ;
    rdfs:comment "Прикладная типология предметов и документов."@ru ;
    owl:imports <http://example.org/vado> .                     # Семантический импорт базовой метамодели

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

## 8. ABOX-пример 1: изготовление табуретки (с `extSuperProcess` / `extSubProcess`)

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

### Схема ABOX 1 (Mermaid, `<br/>`)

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

## 9. ABOX-пример 2: документы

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

## 10. Пояснения: `rdfs:domain` / `rdfs:range` и `owl:onProperty` / `owl:onClass`
RDF \ turtle
```
# file VADO.ttl (TBox = ontology)
# ...
# ===== ГРУППА I/O =====
:являетсяВходом a owl:ObjectProperty ;
    rdfs:label "являетсяВходом" ;
    rdfs:domain :Input ;
    rdfs:range :ProcessT ;
    owl:inverseOf :имеетВход .
```

**`rdfs:domain` / `rdfs:range`** — глобальные правила вывода типов. Если в ABox есть `:doska_01 :являетсяВходом :proc_stool_01`, ризонер выведет `:doska_01 a :Input` (domain) и `:proc_stool_01 a :ProcessT` (range). Это действует для **любого** использования свойства.

**Более понятно**  
BPM как и DL\LD (семейство Description Logic \ Linked Data) - это про функции. Напомню, что изначально в BPM были математические основы и в ARIS и IDEF "процесс" это синоним "функция", как математическая функция.  
Математическая функция имеет область определений и область значений.

`rdfs:domain` и `rdfs:range` - это  **правила логического вывода (инференса)** для ризонера. Они говорят: «всякий раз, когда встречается использование этого свойства, можно автоматически вывести типы субъекта и объекта».  
Если в ABox появляется тройка:

```turtle
:doska_01 :являетсяВходом :proc_stool_01 .
```

то ризонер (например, HermiT, Pellet, RDFox) на основе объявлений `domain` и `range` выводит две дополнительные аксиомы:

- `:doska_01 a :Input` — потому что `rdfs:domain :Input`: субъект свойства обязан быть экземпляром класса `:Input`. Это область определения функции (предиката).  
- `:proc_stool_01 a :ProcessT` — потому что `rdfs:range :ProcessT`: объект свойства обязан быть экземпляром класса `:ProcessT`. Это область значения функции (предиката).  

Эти выводы делаются **автоматически** и применяются при любом использовании свойства `:являетсяВходом`, независимо от того, где и как оно встречается.

Связь с инверсией `owl:inverseOf`

В RDF \ turtle также задана инверсия:

```turtle
owl:inverseOf :имеетВход .
```

Это даёт ещё один слой выводов: если есть

```turtle
:doska_01 :являетсяВходом :proc_stool_01 .
```

то автоматически следует:

```turtle
:proc_stool_01 :имеетВход :doska_01 .
```

И к этой новой тройке тоже применяются соответствующие `domain`/`range` для `:имеетВход` (если они объявлены), что может вывести дополнительные типы.


**`owl:onProperty` / `owl:onClass`** внутри `owl:Restriction` — **локальное** ограничение: оно применяется только к тому классу, к которому привязано (`:ProcessT`). `owl:maxQualifiedCardinality "1"` с `owl:onClass :ProcessT` означает: «не более одного значения типа `ProcessT` для свойства `:имеетРодителя`» — но только у экземпляров `ProcessT`.

---

## 11. Справка: TBox и ABox как база знаний

- **TBox** (`VADO.ttl` + `VADOapp.ttl`) — схема: классы, свойства, ограничения. Переиспользуется для любых VAD-моделей.
- **ABox** (`ABOX1`, `ABOX2`) — факты о конкретных процессах и объектах; импортирует TBox через `owl:imports`.
- Вместе они образуют **базу знаний**: ризонер классифицирует экземпляры ABox по аксиомам TBox (например, из `:stolyar_01 a :Role` и `:Role owl:disjointWith :MAndIResource` следует, что столяр не является `M&I-resource`).

---

## 12. Источники 

1. [readme.md VADO v0.1](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md) — исходное описание, SUMO-соответствие, ARIS-аналогия, критерий Input/M&I-resource.
2. [ARIS Method Reference (VAD)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) — таблица связей `Function` в VAD.
3. [SUMO source file (ontologyportal.com)](https://www.ontologyportal.com/SUMOhistory/SUMO1.14.txt) — определения `Object`, `Process`, аксиома `(disjoint Object Process)`.
4. [W3C OWL 2 Primer: TBox and ABox](https://www.w3.org/TR/owl2-primer/#TBox_ABox) — определения TBox/ABox.
5. [W3C OWL 2 Structural Specification: Imports](https://www.w3.org/TR/owl2-syntax/#Imports) — семантика `owl:imports`.
6. [W3C OWL 2 Primer: Property Cardinality Restrictions](https://www.w3.org/TR/owl2-primer/#Property_Cardinality_Restrictions) — `owl:onProperty`, `owl:onClass`, `owl:maxQualifiedCardinality`.
7. [W3C RDF 1.1 Turtle](https://www.w3.org/TR/turtle/) — `@prefix`, синтаксис Turtle.
8. [Mermaid Flowchart Syntax](https://mermaid.js.org/syntax/flowchart.html) — `<br/>`, фигуры узлов.
9. [Krötzsch et al. A Description Logic Primer](https://ar5iv.labs.arxiv.org/html/1201.4089) — роли DL как бинарные предикаты.
10. [Baader et al. The Description Logic Handbook](https://www.cambridge.org/core/books/description-logic-handbook/) — концепты, роли, индивиды.

---


