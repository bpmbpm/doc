## 1
Уточнения: Столяр, стамеска, регламент, СЭД  - Столяр - это не M&I-resource, а Исполнитель (роль).  
Введи TBOX правило: один и тот же экземпляра объекта в составе одного экземпляра процесса может быть только в одном из состояний: Input, Output, M&I-resource, Role, Tool.  
т.е. M&I-resource не может быть ни Role, Tool, ни  Input, Output. Введи это через взаимоисключение.  
Также взаимоисключение: superProcess, subProcess, externalSuperProcess, externalSubProcess  

Поясни, owl:imports :VADO_Meta .   
почему нельзя ввести через prefix?

Вместо VADO_Meta лучше просто VADO,  
а VADO_Applied лучше VADOapp  
в ABox подключать обе онтологии. - Чем такой подход хуже?   

---

Ниже — доработанная версия **VADO v0.1** с учётом всех уточнений: исправлена семантика `Столяр` (это `Role`, а не `M&I-resource`), добавлены TBOX-правила взаимоисключения для слотов `ObjectT` и типов процессов, переименованы онтологии (`VADO` и `VADOapp`), даны пояснения по `owl:imports`, предложены исправления для Mermaid (разные фигуры для `ProcessT` и `ObjectT`), расширен список источников (без Habr и GitHub).

---

## 1. Уточнение: `Input` (материал) vs `M&I-resource` (неизменяемый ресурс)

| Аспект | `Input` (материал) | `M&I-resource` (ресурс) |
|---|---|---|
| **Изменяется / расходуется?** | Да — преобразуется или расходуется | Нет — остаётся в том же состоянии |
| **Роль** | «Сырьё» для преобразования | Средство/условие выполнения |
| **Пример** | Гвозди, доска, заявление клиента | Регламент, СЭД (но **не** столяр и не стамеска — см. ниже) |

**Важное исправление:** столяр — это **`Role`** (исполнитель), а не `M&I-resource`. Стамеска — это **`Tool`** (инструмент). `M&I-resource` — это **неизменяемые** ресурсы: регламент, СЭД, клей (если он не расходуется, а используется как средство). В примерах ниже это учтено.

---

## 2. TBOX: взаимоисключение слотов `ObjectT` и типов процессов

### 2.1. Взаимоисключение слотов `ObjectT` (в рамках одного процесса)

Один и тот же экземпляр объекта в составе одного экземпляра процесса может быть только в одном из состояний: `Input`, `Output`, `M&I-resource`, `Role`, `Tool`. Это выражается попарным `owl:disjointWith` (10 утверждений для 5 классов). Альтернатива — `owl:AllDisjointClasses`, но она требует blank node (RDF-список), поэтому ниже используется попарный вариант, как рекомендовано в [OWL Web Ontology Language Guide](https://www.w3.org/TR/owl-guide/#5).

```turtle
# ===== ВЗАИМОИСКЛЮЧЕНИЕ СЛОТОВ ObjectT =====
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
```

**Семантика:** если экземпляр `:doska_01` объявлен как `:Input`, он не может одновременно быть `:Output`, `:MAndIResource`, `:Role` или `:Tool`. Это гарантирует, что один объект в рамках одного процесса не смешивает роли.

### 2.2. Взаимоисключение типов процессов

Аналогично, `superProcess`, `subProcess`, `externalSuperProcess`, `externalSubProcess` — взаимоисключающие роли процесса. В таблице 11 утверждений они представлены как разные предикаты, но на уровне классов это можно выразить через disjointness. Поскольку в VADO v0.1 типы процессов не выделены в отдельные классы (они задаются предикатами), взаимоисключение можно выразить через **ограничения на свойства** или через **именованные классы-роли**. Ниже — вариант с попарным `owl:disjointWith` для классов-ролей:

```turtle
# ===== КЛАССЫ-РОЛИ ПРОЦЕССА =====
:SuperProcessRole a owl:Class ; rdfs:subClassOf :ProcessT .
:SubProcessRole a owl:Class ; rdfs:subClassOf :ProcessT .
:ExternalSuperProcessRole a owl:Class ; rdfs:subClassOf :ProcessT .
:ExternalSubProcessRole a owl:Class ; rdfs:subClassOf :ProcessT .

# ===== ВЗАИМОИСКЛЮЧЕНИЕ РОЛЕЙ ПРОЦЕССА =====
:SuperProcessRole owl:disjointWith :SubProcessRole .
:SuperProcessRole owl:disjointWith :ExternalSuperProcessRole .
:SuperProcessRole owl:disjointWith :ExternalSubProcessRole .

:SubProcessRole owl:disjointWith :ExternalSuperProcessRole .
:SubProcessRole owl:disjointWith :ExternalSubProcessRole .

:ExternalSuperProcessRole owl:disjointWith :ExternalSubProcessRole .
```

**Однако** в VADO v0.1 типы процессов задаются **предикатами** (`:имеетРодителя`, `:имеетРебенка`, `:заимствует`, `:заимствован`), а не классами. Поэтому disjointness на уровне классов-ролей — это **дополнительное** ограничение, которое можно ввести, если требуется строгая типизация. В базовой версии достаточно семантики предикатов: процесс не может одновременно иметь и не иметь родителя, но это уже ограничение кардинальности, а не disjointness классов.

**Рекомендация:** для VADO v0.1 оставить типы процессов как **предикаты** (как в таблице 11 утверждений), а disjointness классов-ролей ввести как **опциональное расширение** для случаев, когда требуется формальная проверка.

---

## 3. Пояснение: `owl:imports` vs `prefix`

**`@prefix`** в Turtle — это **сокращение для IRI**. Он не импортирует содержимое другой онтологии. Если написать `@prefix vado: <http://example.org/vado#>` и затем использовать `vado:ProcessT`, это лишь означает, что термин `vado:ProcessT` имеет указанный IRI. Но **аксиомы** (например, `rdfs:subClassOf`, `owl:disjointWith`) из файла `VADO.ttl` **не будут видны** в текущем графе, если файл не импортирован. Reasoner не узнает, что `:ProcessT` — класс, и не сможет применить ограничения.

**`owl:imports`** — это **семантический импорт**: он включает содержимое другой онтологии в текущую. Согласно [OWL 2 Primer (W3C)](https://www.w3.org/TR/owl2-primer/#6), «OWL allows the import of the contents of entire ontologies in other ontologies, using import statements». В Turtle это выглядит так:

```turtle
@prefix owl: <http://www.w3.org/2002/07/owl#> .
<http://example.org/vadoapp> a owl:Ontology ;
    owl:imports <http://example.org/vado> .
```

**Почему нельзя обойтись только `@prefix`:** потому что `@prefix` — это **синтаксическое** сокращение, а `owl:imports` — **семантическая** связь. Без импорта термины из другой онтологии не включаются в модель, и reasoner не видит их аксиом. Если все термины определены в одном файле, импорт не нужен; но при разделении на `VADO` и `VADOapp` импорт обязателен.

---

## 4. Переименование онтологий и подключение в ABox

- **`VADO`** (бывшая `VADO_Meta`) — базовая метамодель.
- **`VADOapp`** (бывшая `VADO_Applied`) — прикладная типология (`Предмет`, `Документ` и их подклассы).

**Как подключать в ABox:**

- **Вариант А (рекомендуемый):** ABox импортирует **только `VADOapp`**, а `VADOapp` импортирует `VADO`. Это обеспечивает транзитивность: ABox видит и прикладные типы, и базовую метамодель. В Turtle:

```turtle
<http://example.org/abox> a owl:Ontology ;
    owl:imports <http://example.org/vadoapp> .
```

- **Вариант Б:** ABox импортирует **обе** онтологии (`VADO` и `VADOapp`). Это тоже корректно, но избыточно: если `VADOapp` уже импортирует `VADO`, повторный импорт не нужен. **Чем хуже?** Технически — ничем, кроме дублирования и потенциальных конфликтов при обновлении. Если `VADOapp` изменит импорт, ABox всё равно будет тянуть `VADO` напрямую, что может привести к рассинхронизации. Поэтому **вариант А предпочтительнее**.

---

## 5. Mermaid: разные фигуры для `ProcessT` и `ObjectT`

В Mermaid `flowchart` можно задать разные формы узлов:

- `ProcessT` — **прямоугольник**: `id[Text]`
- `ObjectT` — **скруглённый прямоугольник**: `id(Text)`

Пример:

```mermaid
flowchart TB
    P1["proc_stool_01 : ProcessT"]:::process
    O1("doska_01 : Input"):::object

    O1 -->|являетсяВходом| P1

    classDef process fill:#e1f5fe,stroke:#01579b;
    classDef object fill:#fff3e0,stroke:#e65100;
```

**Однако** в `flowchart` формы задаются синтаксисом узла, а не классом. Чтобы избежать слипания названий, лучше использовать **`classDiagram`** — там классы и связи отображаются более структурированно:

```mermaid
classDiagram
    class ProcessT {
        <<ProcessType>>
        +string id
        +string label
    }
    class ObjectT {
        <<ObjectType>>
    }
    class Input
    class Output
    class MAndIResource
    class Role
    class Tool

    ObjectT <|-- Input
    ObjectT <|-- Output
    ObjectT <|-- MAndIResource
    ObjectT <|-- Role
    ObjectT <|-- Tool

    ProcessT "1" --> "*" Input : имеетВход
    ProcessT "1" --> "*" Output : имеетВыход
    ProcessT "1" --> "*" MAndIResource : имеетРесурс
    ProcessT "1" --> "*" Role : имеетИсполнителя
    ProcessT "1" --> "*" Tool : используетИнструмент
```

В `classDiagram` формы классов различаются автоматически (классы — прямоугольники, стереотипы — подписи), и названия не слипаются.

---

## 6. TBOX, файл 1: `VADO.ttl` (базовая метамодель)

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:VADO a owl:Ontology ;
    rdfs:label "VADO v0.1 MetaModel"@en ;
    rdfs:comment "Базовая метамодель VAD-представления процесса."@ru .

# ===== БАЗОВЫЕ КЛАССЫ =====
:ProcessT a owl:Class ;
    rdfs:label "ProcessType" ;
    rdfs:comment "Процесс (функция) в VAD-представлении."@ru .

:ObjectT a owl:Class ;
    rdfs:label "ObjectType" ;
    rdfs:comment "Объект, участвующий в VAD-представлении."@ru .

:ProcessT owl:disjointWith :ObjectT .

# ===== СЛОТЫ ObjectT =====
:Input a owl:Class ; rdfs:subClassOf :ObjectT .
:Output a owl:Class ; rdfs:subClassOf :ObjectT .
:MAndIResource a owl:Class ; rdfs:subClassOf :ObjectT .
:Role a owl:Class ; rdfs:subClassOf :ObjectT .
:Tool a owl:Class ; rdfs:subClassOf :ObjectT .

# ===== ВЗАИМОИСКЛЮЧЕНИЕ СЛОТОВ =====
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

# ===== СВОЙСТВА (11 утверждений, группы I/O, Resource, Hierarchy, Workflow, Adopt) =====
:являетсяВходом a owl:ObjectProperty ; rdfs:domain :Input ; rdfs:range :ProcessT ; owl:inverseOf :имеетВход .
:имеетВход a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :Input .

:являетсяВыходом a owl:ObjectProperty ; rdfs:domain :Output ; rdfs:range :ProcessT ; owl:inverseOf :имеетВыход .
:имеетВыход a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :Output .

:являетсяРесурсом a owl:ObjectProperty ; rdfs:domain :MAndIResource ; rdfs:range :ProcessT ; owl:inverseOf :имеетРесурс .
:имеетРесурс a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :MAndIResource .

:являетсяИсполнителем a owl:ObjectProperty ; rdfs:domain :Role ; rdfs:range :ProcessT ; owl:inverseOf :имеетИсполнителя .
:имеетИсполнителя a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :Role .

:являетсяИнструментом a owl:ObjectProperty ; rdfs:domain :Tool ; rdfs:range :ProcessT ; owl:inverseOf :используетИнструмент .
:используетИнструмент a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :Tool .

:имеетРодителя a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT ; owl:inverseOf :имеетРебенка .
:имеетРебенка a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT .

:имеетПоследующий a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT ; owl:inverseOf :имеетПредыдущий .
:имеетПредыдущий a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT .

:заимствует a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT ; owl:inverseOf :заимствован .
:заимствован a owl:ObjectProperty ; rdfs:domain :ProcessT ; rdfs:range :ProcessT .

# ===== ОГРАНИЧЕНИЕ КАРДИНАЛЬНОСТИ (только для имеетРодителя) =====
:RestrParentMax1 a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT ;
    rdfs:comment "У процесса не более одного родителя."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .
```

---

## 7. TBOX, файл 2: `VADOapp.ttl` (прикладная типология)

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:VADOapp a owl:Ontology ;
    rdfs:label "VADO v0.1 Applied"@en ;
    rdfs:comment "Прикладная часть: типы предметов и документов."@ru ;
    owl:imports <http://example.org/vado> .   # Импорт базовой метамодели VADO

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

## 8. ABOX-пример 1: изготовление табуретки (исправленный)

**Исправления:** столяр — `Role` (а не `M&I-resource`); стамеска — `Tool`; гвозди и доска — `Input` (расходуются); клей — `M&I-resource` (не расходуется, используется как средство).

```turtle
@prefix : <http://example.org/vado#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# ===== ПРОЦЕССЫ =====
:proc_furniture_01 a :ProcessT ; :имеетРебенка :proc_stool_01 .
:proc_stool_01 a :ProcessT ; :имеетРодителя :proc_furniture_01 ; :имеетПоследующий :proc_paint_01 ; :имеетПредыдущий :proc_cut_01 .
:proc_cut_01 a :ProcessT ; :имеетПоследующий :proc_stool_01 .
:proc_paint_01 a :ProcessT ; :имеетПредыдущий :proc_stool_01 .
:proc_ext_super_01 a :ProcessT ; :заимствует :proc_stool_01 .
:proc_ext_sub_01 a :ProcessT ; :заимствован :proc_stool_01 .

# ===== ВХОД (РАСХОДУЕМЫЕ МАТЕРИАЛЫ) =====
:doska_01 a :Zagotovka, :Input ; :являетсяВходом :proc_stool_01 .
:gvozdi_01 a :Input ; :являетсяВходом :proc_stool_01 .

# ===== ВЫХОД (РЕЗУЛЬТАТ) =====
:taburetka_01 a :Izdelye, :Output ; :являетсяВыходом :proc_stool_01 .

# ===== НЕИЗМЕНЯЕМЫЙ РЕСУРС =====
:kley_01 a :MAndIResource ; :являетсяРесурсом :proc_stool_01 .

# ===== ИСПОЛНИТЕЛЬ (Role) =====
:stolyar_01 a :Role ; :являетсяИсполнителем :proc_stool_01 .

# ===== ИНСТРУМЕНТ (Tool) =====
:stameska_01 a :Tool ; :являетсяИнструментом :proc_stool_01 .
```

### Схема ABOX 1 (Mermaid, classDiagram)

```mermaid
classDiagram
    class proc_furniture_01 {
        <<ProcessT>>
    }
    class proc_stool_01 {
        <<ProcessT>>
    }
    class proc_cut_01 {
        <<ProcessT>>
    }
    class proc_paint_01 {
        <<ProcessT>>
    }
    class proc_ext_super_01 {
        <<ProcessT>>
    }
    class proc_ext_sub_01 {
        <<ProcessT>>
    }
    class doska_01 {
        <<Zagotovka, Input>>
    }
    class gvozdi_01 {
        <<Input>>
    }
    class taburetka_01 {
        <<Izdelye, Output>>
    }
    class kley_01 {
        <<M&I-resource>>
    }
    class stolyar_01 {
        <<Role>>
    }
    class stameska_01 {
        <<Tool>>
    }

    proc_furniture_01 --> proc_stool_01 : имеетРебенка
    proc_cut_01 --> proc_stool_01 : имеетПоследующий
    proc_stool_01 --> proc_paint_01 : имеетПоследующий
    proc_stool_01 --> proc_furniture_01 : имеетРодителя
    proc_ext_super_01 --> proc_stool_01 : заимствует
    proc_ext_sub_01 --> proc_stool_01 : заимствован
    doska_01 --> proc_stool_01 : являетсяВходом
    gvozdi_01 --> proc_stool_01 : являетсяВходом
    proc_stool_01 --> taburetka_01 : имеетВыход
    kley_01 --> proc_stool_01 : являетсяРесурсом
    stolyar_01 --> proc_stool_01 : являетсяИсполнителем
    stameska_01 --> proc_stool_01 : являетсяИнструментом
```

---

## 9. ABOX-пример 2: документы (исправленный)

```turtle
@prefix : <http://example.org/vado#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# ===== ПРОЦЕССЫ =====
:proc_docflow_01 a :ProcessT ; :имеетРебенка :proc_sign_01 .
:proc_sign_01 a :ProcessT ; :имеетРодителя :proc_docflow_01 ; :имеетПредыдущий :proc_create_01 ; :имеетПоследующий :proc_register_01 .
:proc_create_01 a :ProcessT ; :имеетПоследующий :proc_sign_01 .
:proc_register_01 a :ProcessT ; :имеетПредыдущий :proc_sign_01 .
:proc_ext_super_01 a :ProcessT ; :заимствует :proc_sign_01 .
:proc_ext_sub_01 a :ProcessT ; :заимствован :proc_sign_01 .

# ===== ВХОД =====
:zayavlenie_01 a :ShablonDokumenta, :Input ; :являетсяВходом :proc_sign_01 .

# ===== ВЫХОД =====
:zayavlenie_podpisano_01 a :PodpisannyDokument, :Output ; :являетсяВыходом :proc_sign_01 .

# ===== НЕИЗМЕНЯЕМЫЙ РЕСУРС =====
:reglament_01 a :MAndIResource ; :являетсяРесурсом :proc_sign_01 .

# ===== ИСПОЛНИТЕЛЬ =====
:sekretar_01 a :Role ; :являетсяИсполнителем :proc_sign_01 .

# ===== ИНСТРУМЕНТ =====
:sed_01 a :Tool ; :являетсяИнструментом :proc_sign_01 .
```

### Схема ABOX 2 (Mermaid, classDiagram)

```mermaid
classDiagram
    class proc_docflow_01 {
        <<ProcessT>>
    }
    class proc_sign_01 {
        <<ProcessT>>
    }
    class proc_create_01 {
        <<ProcessT>>
    }
    class proc_register_01 {
        <<ProcessT>>
    }
    class proc_ext_super_01 {
        <<ProcessT>>
    }
    class proc_ext_sub_01 {
        <<ProcessT>>
    }
    class zayavlenie_01 {
        <<ShablonDokumenta, Input>>
    }
    class zayavlenie_podpisano_01 {
        <<PodpisannyDokument, Output>>
    }
    class reglament_01 {
        <<M&I-resource>>
    }
    class sekretar_01 {
        <<Role>>
    }
    class sed_01 {
        <<Tool>>
    }

    proc_docflow_01 --> proc_sign_01 : имеетРебенка
    proc_create_01 --> proc_sign_01 : имеетПоследующий
    proc_sign_01 --> proc_register_01 : имеетПоследующий
    proc_sign_01 --> proc_docflow_01 : имеетРодителя
    proc_ext_super_01 --> proc_sign_01 : заимствует
    proc_ext_sub_01 --> proc_sign_01 : заимствован
    zayavlenie_01 --> proc_sign_01 : являетсяВходом
    proc_sign_01 --> zayavlenie_podpisano_01 : имеетВыход
    reglament_01 --> proc_sign_01 : являетсяРесурсом
    sekretar_01 --> proc_sign_01 : являетсяИсполнителем
    sed_01 --> proc_sign_01 : являетсяИнструментом
```

---

## 10. Ссылки на близкие онтологии и источники (без Habr и GitHub)

| Источник | Что содержит | Ссылка |
|---|---|---|
| **ARIS Architect Help: Wertschöpfungskettendiagramm** | Официальная документация ARIS по VAD: моделирующие конвенции, требование ровно одного объекта типа «Процесс» | [docs.aris.com](https://docs.aris.com/latest/yaa-architect/de/427643-wertschöpfungskettendiagramm.html) |
| **OWL 2 Web Ontology Language Primer (W3C)** | Раздел об `owl:imports`: семантический импорт онтологий | [w3.org](https://www.w3.org/TR/owl2-primer/#6) |
| **OWL Web Ontology Language Guide (W3C)** | Раздел «Disjoint Classes»: `owl:disjointWith`, попарное взаимоисключение | [w3.org](https://www.w3.org/TR/owl-guide/#5) |
| **Mermaid Flowcharts: Node Shapes** | Синтаксис фигур узлов (прямоугольник, скруглённый, круг и т.д.) | [mermaid.js.org](https://mermaid.js.org/syntax/flowchart.html) |
| **Arena et al. (2019). Semantic Model-Driven PLM Data Interoperability** (Springer) | IDEF0-онтология: Inputs, Outputs, Controls, Mechanisms как OWL-классы | [link.springer.com](https://link.springer.com/content/pdf/10.1007/978-3-030-30000-5_38.pdf) |
| **Самарский университет: Нотация VAD** | Описание VAD: процессы соединяются связью «is predecessor of» | [repo.ssau.ru](http://repo.ssau.ru) |
| **БГУ: Информационная модель ARIS** | VAD описывает функции, создающие добавленную стоимость | [sgal.bgu.ru](http://www.sgal.bgu.ru) |
| **ARIS VAD: моделирование верхнего уровня** | VAD как нотация функционального моделирования верхнего уровня | [portfolio.vvsu.ru](http://portfolio.vvsu.ru) |

**Примечание:** источники Habr и GitHub исключены из рассмотрения, как вы просили.

---

## 11. Итог

- **Столяр** исправлен: это `Role`, а не `M&I-resource`. `M&I-resource` — только неизменяемые ресурсы (регламент, СЭД, клей).
- **Взаимоисключение слотов `ObjectT`** введено попарным `owl:disjointWith` (10 утверждений).
- **Взаимоисключение типов процессов** предложено как опциональное расширение через классы-роли (6 утверждений).
- **`owl:imports`** пояснён: это семантический импорт, в отличие от `@prefix` (синтаксическое сокращение).
- **Онтологии переименованы:** `VADO` (метамодель) и `VADOapp` (прикладная типология). ABox импортирует `VADOapp`, который импортирует `VADO` — это предпочтительный вариант.
- **Mermaid:** предложен `classDiagram` с разными стереотипами для `ProcessT` и `ObjectT`, чтобы избежать слипания названий.
- **Список источников** расширен (ARIS docs, W3C, Springer, академические материалы); Habr и GitHub исключены.

 ## 1.1
@prefix в Turtle — это сокращение для IRI. Он не импортирует содержимое другой онтологии.  
Если написать @prefix vado: <http://example.org/vado#> и затем использовать vado:ProcessT, это лишь означает, что термин vado:ProcessT имеет указанный IRI. Но аксиомы (например, rdfs:subClassOf, owl:disjointWith) из файла VADO.ttl не будут видны в текущем графе, если файл не импортирован. 

но ведь в vado не импортированы owl: а объявлены префиксом:
@prefix owl: <http://www.w3.org/2002/07/owl#> .
и тем не менее все правила заимствуются. 
Может просто в ABox нужно также добавить  @prefix owl: <http://www.w3.org/2002/07/owl#> .

---

Вы правы в наблюдении: в файле `VADO` нет `owl:imports` для самого `owl:`, `rdf:`, `rdfs:`, но правила из этих словарей «работают». Однако это **не аналогичный случай**. Разница принципиальная: `owl:`, `rdf:`, `rdfs:` — это **встроенные (built-in) словари**, чьи аксиомы являются частью самой семантики OWL/RDF и доступны любому ризонеру автоматически. А `VADO` — это **пользовательская онтология**, её аксиомы не встроены ни в один стандарт, поэтому без явного импорта они не попадут в граф.

### 1. Почему `owl:` «работает» без импорта

`@prefix owl: <http://www.w3.org/2002/07/owl#>` — это только синтаксическое сокращение для IRI. Но за этим IRI стоит **стандартный словарь OWL**, семантика которого определена в спецификациях W3C. Когда вы пишете:

```turtle
:ProcessT owl:disjointWith :ObjectT .
```

ризонер **знает**, что означает `owl:disjointWith` — не потому, что вы где-то импортировали «онтологию OWL», а потому что это **встроенный примитив языка OWL**. Аналогично `rdfs:subClassOf`, `rdf:type`, `owl:inverseOf` — это часть базовой семантики, а не содержимое отдельного файла, который нужно загружать.

Иными словами, `owl:`, `rdf:`, `rdfs:` — это **словарный запас самого языка**, а не импортируемые модули. Их не нужно импортировать, как не нужно «импортировать» ключевые слова `class` или `if` в языке программирования.

### 2. Почему `VADO` без импорта не «работает»

`VADO` — это **пользовательская онтология**, вы её создали. Её аксиомы (`:ProcessT owl:disjointWith :ObjectT`, `:RestrParentMax1 a owl:Restriction`, и т.д.) **не являются частью стандарта OWL**. Ризонер не может знать о них, если они не загружены в модель. `@prefix vado: <http://example.org/vado#>` лишь сокращает запись IRI, но **не говорит ризонеру**: «загрузи файл по этому адресу и включи его аксиомы».

Именно для этого существует `owl:imports`:

> «Instead of requiring the copying of this information, OWL allows the import of the contents of entire ontologies in other ontologies, using import statements».

То есть `owl:imports` — это **семантическая директива**: «включи аксиомы другой онтологии в мою модель». Согласно OWL 2 Structural Specification, импорт даёт доступ к «entities, expressions, and axioms» импортируемой онтологии, обеспечивая модульность.

### 3. Что произойдёт, если в ABox добавить только `@prefix owl:`

Если в ABox написать:

```turtle
@prefix : <http://example.org/vado#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .

:proc_stool_01 a :ProcessT ;
    :имеетРодителя :proc_furniture_01 .
```

то:
- `owl:` и `:ProcessT` будут корректно развёрнуты в полные IRI;
- но **аксиомы из `VADO.ttl`** (что `:ProcessT` — класс, что `:RestrParentMax1` — ограничение, что `:ProcessT rdfs:subClassOf :RestrParentMax1`) **не будут загружены**. Ризонер увидит только те триплеты, которые явно записаны в ABox. Он не узнает, что `:ProcessT` имеет ограничение на кардинальность, потому что это ограничение описано в другом файле, который не импортирован.

`@prefix owl:` решает только проблему **сокращения записи**, но не проблему **загрузки аксиом**. Для второго нужен `owl:imports`.

### 4. Ссылки на источники

| Источник | Что подтверждает | Ссылка |
|---|---|---|
| **OWL 2 Web Ontology Language Primer (W3C), раздел 6** | Прямо противопоставляет `@prefix` (синтаксис) и `owl:imports` (семантический импорт): «Instead of requiring the copying of this information, OWL allows the import of the contents of entire ontologies… using import statements» | [w3.org/TR/owl2-primer/#6](https://www.w3.org/TR/owl2-primer/#6) |
| **OWL 2 Structural Specification, раздел 3.4 «Imports»** | Импорт даёт доступ к «entities, expressions, and axioms» другой онтологии; это механизм модульности | [w3.org/TR/owl2-syntax/#Imports](https://www.w3.org/TR/owl2-syntax/#Imports) |
| **RDF 1.1 Turtle (W3C), раздел 2.4** | `@prefix` — это директива, которая «associates a prefix label with an IRI»; она только сокращает запись, а не загружает содержимое | [w3.org/TR/turtle/#sec-prefix](https://www.w3.org/TR/turtle/#sec-prefix) |

### 5. Вывод

- `@prefix owl:` работает не потому, что «импортирует OWL», а потому что `owl:` — **встроенный словарь языка**, чья семантика задана стандартом.
- `@prefix vado:` не импортирует `VADO` — это лишь сокращение IRI.
- Чтобы ABox «увидел» аксиомы `VADO`, нужен `owl:imports <http://example.org/vado>`.
- Добавление `@prefix owl:` в ABox **не заменяет** импорт `VADO`; оно лишь позволяет использовать сокращения для встроенных терминов OWL.

  
