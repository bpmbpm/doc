## 1
Prompt: 
В рамках VADO version 0.1 у объектов нет состояний, точнее они задаются подклассами. Например,
Объект
- Предмет
  - Заготовка
  - Изделие
- Документ
  - ШаблонДокумента
  - ПодписанныйДокумент

Сформулируй и добавь это уточнение.
Переформулируй и сформируй VADO version 0.1 (на основе схемы - рисунка, включая "Таблица семантических утверждений"), включая как текстовое описание, так и формализм (TBOX). 
Отдельно приведи два примера ABOX (один с классом Предмет, например, изготовление табуретки), второй с документами.

---

## VADO v0.1 — переработанная формулировка

Ниже — полная формулировка VADO v0.1 на основе вашей схемы и таблицы из 11 семантических утверждений, с уточнением о состояниях через подклассы, TBOX и двумя ABOX-примерами. Ссылки на ARIS — по тексту в формате markdown.

---

## 1. Текстовое описание VADO v0.1

**VADO (Value-Added chain Diagram Ontology), version 0.1** — онтология представления (viewpoint) процесса со стороны нотации VAD. Центральный объект — `Process [currentProcess]` типа `ProcessT`; смежные сущности — `ObjectT` (вход, выход, ресурс, роль, инструмент). Онтология покрывает **11 семантических утверждений** в **5 группах**:

| № | Субъект | Предикат | Обратный предикат | Объект | Группа |
|---|---|---|---|---|---|
| 1 | `Input (M&I)` | `являетсяВходом` | `имеетВход` | `Process` | I/O |
| 2 | `Output (M&I)` | `являетсяВыходом` | `имеетВыход` | `Process` | I/O |
| 3 | `M&I-resource` | `используетРесурс(M&I)` | `используетРесурс(M&I)` | `Process` | Resource |
| 4 | `Role` | `являетсяИсполнителем` | `имеетИсполнителя` | `Process` | Resource |
| 5 | `Tool` | `являетсяИнструментом` | `используетИнструмент` | `Process` | Resource |
| 6 | `superProcess` | `имеетРебенка, подпроцессы` | `имеетРодителя, явл.Дочерн.` | `Process` | Hierarchy |
| 7 | `subProcess` | `имеетРодителя` | `имеетРебенка, подпроцессы` | `Process` | Hierarchy |
| 8 | `previousProcess` | `имеетПоследующий` | `имеетПредыдущий, явл.След.` | `Process` | Workflow |
| 9 | `nextProcess` | `имеетПредыдущий, явл.След.` | `имеетПоследующий` | `Process` | Workflow |
| 10 | `externalSuperProcess` | `заимствует` | `заимствован, сам включен` | `Process` | Adopt |
| 11 | `externalSubProcess` | `заимствован` | `заимствует, включает` | `Process` | Adopt |

**Примечание к строке 3:** в вашей таблице субъект — `M&I-resource`, но семантически процесс использует ресурс, а не наоборот. В TBOX ниже принято направление `Process → M&I-resource` (`используетРесурс`), обратное — `используетсяВ`. В таблице это отражено как инверсия субъекта/объекта относительно семантического направления.

**Ограничения VAD-вида (из [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md)):** вне рассмотрения остаются события, логические развилки AND/OR/XOR, состояния, `Organizational unit`, `Process Category`, KPI. Они либо вынесены в «Свойства», либо относятся к другим онтологиям.

**Уточнение о состояниях объектов.** В VADO v0.1 у объектов **нет отдельного свойства состояния**. Состояния моделируются через **подклассы** классов объектов:

- `ObjectT` → `Предмет` → `Заготовка`, `Изделие`
- `ObjectT` → `Документ` → `ШаблонДокумента`, `ПодписанныйДокумент`

Один и тот же физический объект в разных состояниях — это **разные экземпляры разных подклассов** (например, `:zagotovka_1` типа `Заготовка` и `:taburetka_1` типа `Изделие`). Это позволяет избежать реификации состояний и сохранить простоту онтологии. Подклассы состояний объявлены **непересекающимися** через `owl:AllDisjointClasses`.

**Терминология `Process` vs `Function`:** в [ARIS Method Reference](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) центральный объект VAD — `Function (OT_FUNC)`. VADO сознательно использует `Process` как имя класса, что зафиксировано в [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md). Связи `has as output` (`CT_HAS_OUT`) и `produces` (`CT_PROCUCES`) из ARIS в VADO v0.1 не разделяются: используется одна связь `имеетВыход` / `являетсяВыходом`, что является осознанным упрощением бизнес-семантики VAD.

---

## 2. TBOX (Turtle)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс онтологии
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # OWL-конструкции
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .    # RDF-синтаксис
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .              # XSD-типы

:VADO a owl:Ontology ;                                           # Объявление онтологии
    rdfs:label "VADO v0.1"@en ;                                  # Имя
    rdfs:comment "Value-Added chain Diagram Ontology, v0.1. Представление процесса со стороны VAD."@ru .

# ===== КЛАССЫ =====

:ProcessT a owl:Class ;                                          # Процесс (функция) в VAD-виде
    rdfs:label "ProcessT" ;
    rdfs:comment "Процесс (функция) в VAD-представлении." .

:ObjectT a owl:Class ;                                           # Базовый класс объектов
    rdfs:label "ObjectT" ;
    rdfs:comment "Объект, участвующий в VAD-представлении." .

# --- Слоты ObjectT (роли в VAD-виде) ---
:Input a owl:Class ; rdfs:subClassOf :ObjectT ;                  # Вход процесса
    rdfs:label "Input" ;
    rdfs:comment "Вход процесса (преобразуемый объект)." .
:Output a owl:Class ; rdfs:subClassOf :ObjectT ;                 # Выход процесса
    rdfs:label "Output" ;
    rdfs:comment "Выход процесса (результат)." .
:MAndIResource a owl:Class ; rdfs:subClassOf :ObjectT ;          # Материальный/информационный ресурс
    rdfs:label "M&I-resource" ;
    rdfs:comment "Материальный или информационный ресурс." .
:Role a owl:Class ; rdfs:subClassOf :ObjectT ;                   # Исполнитель
    rdfs:label "Role" ;
    rdfs:comment "Исполнитель (роль)." .
:Tool a owl:Class ; rdfs:subClassOf :ObjectT ;                   # Инструмент
    rdfs:label "Tool" ;
    rdfs:comment "Инструмент (средство выполнения)." .

# --- Типология объектов: состояния — через подклассы ---
:Predmet a owl:Class ; rdfs:subClassOf :ObjectT ;                # Предмет
    rdfs:label "Предмет" ;
    rdfs:comment "Материальный объект." .
:Zagotovka a owl:Class ; rdfs:subClassOf :Predmet ;              # Состояние «заготовка»
    rdfs:label "Заготовка" ;
    rdfs:comment "Предмет в состоянии заготовки." .
:Izdelye a owl:Class ; rdfs:subClassOf :Predmet ;                # Состояние «изделие»
    rdfs:label "Изделие" ;
    rdfs:comment "Предмет в состоянии изделия." .

:Document a owl:Class ; rdfs:subClassOf :ObjectT ;               # Документ
    rdfs:label "Документ" .
:ShablonDokumenta a owl:Class ; rdfs:subClassOf :Document ;      # Состояние «шаблон»
    rdfs:label "ШаблонДокумента" ;
    rdfs:comment "Документ в состоянии шаблона." .
:PodpisannyDokument a owl:Class ; rdfs:subClassOf :Document ;    # Состояние «подписанный»
    rdfs:label "ПодписанныйДокумент" ;
    rdfs:comment "Документ в состоянии подписанного." .

# --- Состояния взаимоисключающие ---
[] a owl:AllDisjointClasses ;                                    # Пустой узел: все члены не пересекаются
   owl:members ( :Zagotovka :Izdelye ) .                         # Заготовка и Изделие не пересекаются
[] a owl:AllDisjointClasses ;
   owl:members ( :ShablonDokumenta :PodpisannyDokument ) .       # Шаблон и Подписанный не пересекаются

# ===== СВОЙСТВА =====

# --- Группа I/O ---
:являетсяВходом a owl:ObjectProperty ;                           # Объект является входом процесса
    rdfs:domain :Input ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетВход ;
    rdfs:label "являетсяВходом" .
:имеетВход a owl:ObjectProperty ;                                # Процесс имеет вход
    rdfs:domain :ProcessT ; rdfs:range :Input ;
    rdfs:label "имеетВход" .

:являетсяВыходом a owl:ObjectProperty ;                          # Объект является выходом процесса
    rdfs:domain :Output ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетВыход ;
    rdfs:label "являетсяВыходом" .
:имеетВыход a owl:ObjectProperty ;                               # Процесс имеет выход
    rdfs:domain :ProcessT ; rdfs:range :Output ;
    rdfs:label "имеетВыход" .

# --- Группа Resource ---
:используетРесурс a owl:ObjectProperty ;                         # Процесс использует M&I-ресурс
    rdfs:domain :ProcessT ; rdfs:range :MAndIResource ;
    owl:inverseOf :используетсяВ ;
    rdfs:label "используетРесурс" .
:используетсяВ a owl:ObjectProperty ;                            # Ресурс используется в процессе
    rdfs:domain :MAndIResource ; rdfs:range :ProcessT ;
    rdfs:label "используетсяВ" .

:являетсяИсполнителем a owl:ObjectProperty ;                     # Роль является исполнителем процесса
    rdfs:domain :Role ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетИсполнителя ;
    rdfs:label "являетсяИсполнителем" .
:имеетИсполнителя a owl:ObjectProperty ;                         # Процесс имеет исполнителя
    rdfs:domain :ProcessT ; rdfs:range :Role ;
    rdfs:label "имеетИсполнителя" .

:являетсяИнструментом a owl:ObjectProperty ;                     # Инструмент используется в процессе
    rdfs:domain :Tool ; rdfs:range :ProcessT ;
    owl:inverseOf :используетИнструмент ;
    rdfs:label "являетсяИнструментом" .
:используетИнструмент a owl:ObjectProperty ;                     # Процесс использует инструмент
    rdfs:domain :ProcessT ; rdfs:range :Tool ;
    rdfs:label "используетИнструмент" .

# --- Группа Hierarchy ---
:имеетРодителя a owl:ObjectProperty ;                            # Процесс имеет родителя (superProcess)
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетРебенка ;
    rdfs:label "имеетРодителя" .
:имеетРебенка a owl:ObjectProperty ;                             # Процесс имеет ребёнка (subProcess)
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    rdfs:label "имеетРебенка" .

# --- Группа Workflow ---
:имеетПоследующий a owl:ObjectProperty ;                         # Процесс имеет следующий в цепочке
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :имеетПредыдущий ;
    rdfs:label "имеетПоследующий" .
:имеетПредыдущий a owl:ObjectProperty ;                          # Процесс имеет предыдущий в цепочке
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    rdfs:label "имеетПредыдущий" .

# --- Группа Adopt ---
:заимствует a owl:ObjectProperty ;                               # Процесс заимствует (adopt) другой процесс
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    owl:inverseOf :заимствован ;
    rdfs:label "заимствует" .
:заимствован a owl:ObjectProperty ;                              # Процесс заимствован (adopted) другим
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;
    rdfs:label "заимствован" .

# ===== ОГРАНИЧЕНИЯ (кардинальности) =====

:ProcessT rdfs:subClassOf [                                      # У процесса не более одного родителя
    a owl:Restriction ;
    owl:onProperty :имеетРодителя ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT
] .

:ProcessT rdfs:subClassOf [                                      # У процесса не более одного следующего
    a owl:Restriction ;
    owl:onProperty :имеетПоследующий ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT
] .

:ProcessT rdfs:subClassOf [                                      # У процесса не более одного предыдущего
    a owl:Restriction ;
    owl:onProperty :имеетПредыдущий ;
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
    owl:onClass :ProcessT
] .
```

**Пояснения к TBOX:**

- `:Input`, `:Output`, `:MAndIResource`, `:Role`, `:Tool` — слоты `ObjectT` в VAD-виде; экземпляр может быть одновременно, например, `:Zagotovka` и `:Input` (множественное наследование в OWL).
- `:Zagotovka`, `:Izdelye`, `:ShablonDokumenta`, `:PodpisannyDokument` — подклассы состояний; состояния не являются отдельными свойствами.
- `owl:AllDisjointClasses` гарантирует, что экземпляр не может быть одновременно `Заготовкой` и `Изделием` (аналогично для документов).
- Кардинальности `maxQualifiedCardinality 1` для `имеетРодителя`, `имеетПоследующий`, `имеетПредыдущий` соответствуют разделу 5.2 [readme.md](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md).

---

## 3. ABOX-пример 1: изготовление табуретки (`Предмет`)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# --- Процессы ---
:proc_furniture a :ProcessT ;                                   # Родительский процесс «Произвести мебель»
    rdfs:label "Произвести мебель" ;
    :имеетРебенка :proc_stool .                                 # Имеет дочерний процесс «Изготовить табуретку»

:proc_stool a :ProcessT ;                                       # Текущий процесс «Изготовить табуретку»
    rdfs:label "Изготовить табуретку" ;
    :имеетРодителя :proc_furniture ;                            # Родитель — «Произвести мебель»
    :имеетПоследующий :proc_paint ;                             # Следующий — «Покрасить табуретку»
    :имеетПредыдущий :proc_cut ;                                # Предыдущий — «Распилить заготовку»

:proc_cut a :ProcessT ;                                         # Предыдущий процесс
    rdfs:label "Распилить заготовку" ;
    :имеетПоследующий :proc_stool .

:proc_paint a :ProcessT ;                                       # Следующий процесс
    rdfs:label "Покрасить табуретку" ;
    :имеетПредыдущий :proc_stool .

:proc_ext_super a :ProcessT ;                                   # Внешний super-процесс (adopt)
    rdfs:label "Производство корпусной мебели" ;
    :заимствует :proc_stool .                                   # Заимствует «Изготовить табуретку»

# --- Вход и выход (Предмет в разных состояниях) ---
:zagotovka_1 a :Zagotovka, :Input ;                             # Заготовка (доска) — вход
    rdfs:label "Доска 40×200×2000" ;
    :являетсяВходом :proc_stool .

:taburetka_1 a :Izdelye, :Output ;                              # Табуретка — выход (изделие)
    rdfs:label "Табуретка складная" ;
    :являетсяВыходом :proc_stool .

# --- Ресурсы ---
:gvozdi a :MAndIResource ;                                      # Гвозди — материальный ресурс
    rdfs:label "Гвозди 3×50" ;
    :используетсяВ :proc_stool .

:kley a :MAndIResource ;                                        # Клей — материальный ресурс
    rdfs:label "Клей ПВА" ;
    :используетсяВ :proc_stool .

# --- Исполнитель ---
:stolyar a :Role ;                                              # Столяр — исполнитель
    rdfs:label "Столяр" ;
    :являетсяИсполнителем :proc_stool .

# --- Инструменты ---
:stameska a :Tool ;                                             # Стамеска — инструмент
    rdfs:label "Стамеска" ;
    :являетсяИнструментом :proc_stool .

:molotok a :Tool ;                                              # Молоток — инструмент
    rdfs:label "Молоток" ;
    :являетсяИнструментом :proc_stool .
```

---

## 4. ABOX-пример 2: документы (`Документ`)

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS

# --- Процессы ---
:proc_docflow a :ProcessT ;                                     # Родительский процесс «Документооборот»
    rdfs:label "Документооборот" ;
    :имеетРебенка :proc_sign .                                  # Имеет дочерний процесс «Подписать заявление»

:proc_sign a :ProcessT ;                                        # Текущий процесс «Подписать заявление»
    rdfs:label "Подписать заявление" ;
    :имеетРодителя :proc_docflow ;
    :имеетПредыдущий :proc_create ;                             # Предыдущий — «Создать заявление»
    :имеетПоследующий :proc_register .                          # Следующий — «Зарегистрировать заявление»

:proc_create a :ProcessT ;                                      # Предыдущий процесс
    rdfs:label "Создать заявление" ;
    :имеетПоследующий :proc_sign .

:proc_register a :ProcessT ;                                    # Следующий процесс
    rdfs:label "Зарегистрировать заявление" ;
    :имеетПредыдущий :proc_sign .

:proc_ext_super a :ProcessT ;                                   # Внешний super-процесс (adopt)
    rdfs:label "Административный регламент" ;
    :заимствует :proc_sign .                                    # Заимствует «Подписать заявление»

:proc_ext_sub a :ProcessT ;                                     # Внешний sub-процесс (adopt)
    rdfs:label "Проверка контрагента" ;
    :заимствован :proc_sign .                                   # Заимствован процессом «Подписать заявление»

# --- Вход и выход (Документ в разных состояниях) ---
:zayavlenie_1 a :ShablonDokumenta, :Input ;                     # Шаблон заявления — вход
    rdfs:label "Заявление клиента (шаблон)" ;
    :являетсяВходом :proc_sign .

:zayavlenie_podpisano_1 a :PodpisannyDokument, :Output ;        # Подписанное заявление — выход
    rdfs:label "Заявление клиента (подписанное)" ;
    :являетсяВыходом :proc_sign .

# --- Ресурсы ---
:reglament a :MAndIResource ;                                   # Регламент — информационный ресурс
    rdfs:label "Регламент подписания заявлений" ;
    :используетсяВ :proc_sign .

# --- Исполнитель ---
:sekretar a :Role ;                                             # Секретарь — исполнитель
    rdfs:label "Секретарь" ;
    :являетсяИсполнителем :proc_sign .

# --- Инструменты ---
:sed a :Tool ;                                                  # СЭД — инструмент
    rdfs:label "СЭД «Дело»" ;
    :являетсяИнструментом :proc_sign .

:electronic_signature a :Tool ;                                 # Электронная подпись — инструмент
    rdfs:label "Электронная подпись" ;
    :являетсяИнструментом :proc_sign .
```

---

## 5. Итог

- **VADO v0.1** формализована в TBOX: 2 базовых класса (`ProcessT`, `ObjectT`), 5 слотов `ObjectT`, 2 ветви типологии объектов с подклассами состояний, 11 семантических утверждений в 5 группах, 2 `AllDisjointClasses` для взаимоисключающих состояний, 3 ограничения кардинальности.
- **Состояния объектов** моделируются через подклассы (`Zagotovka`/`Izdelye`, `ShablonDokumenta`/`PodpisannyDokument`), без отдельного свойства `hasState`. Это зафиксировано в текстовом описании и в комментариях TBOX.
- **Два ABOX-примера** демонстрируют оба класса объектов: `Предмет` (изготовление табуретки) и `Документ` (подписание заявления), с полным набором связей из 11 утверждений.
- **Ссылки на ARIS** — по тексту: [ARIS Method Reference](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) и [readme.md VADO](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/readme.md).

## 2
Prompt:  
замени  
п.3 прямой предикат `используетсяВпроцессе(M&I)` заменил на `являетсяРесурсом(M&I)`, а `используетРесурс(M&I)` заменил на `имеетРесурс(M&I)`

Убери блок Терминология Process vs Function

про "Пустой узел:" дай детальное пояснение (со ссылками на источники). По возможности не используй вообще пустые узлы, а взаимоисключение классов покажи иначе (может есть что-то более понятное, пусть и из других онтологий).

Продублируй https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_resume1.md#3-mermaid-vado-v01 с учетом `являетсяРесурсом(M&I)` и `имеетРесурс(M&I)`  
Для каждого фрагмента turtle дай  
- схему в нотации, близкой к https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_resume1.md#3-mermaid-vado-v01
- граф RDF (RDF grapher)

В TBox добавь: для :ProcessT  rdfs:label "ProcessType" ;  
для :ObjectT  rdfs:label "ObjectType" ; (как это на схеме, рис. Рис. 1 Process.VAD (VADO version 0.1)  
ProcessT и ObjectT  укажи, что взаимоисключающие.   
Подробнее комментируй код. При объявлении экземпляров явно указывай: создание экземпляра класса такого-то. Id для экземпляров снабжай на конце числом, например, "01" (чтобы была ясность, что аналогично будут созданы другие).

---

Ниже — переработанная VADO v0.1 с учётом ваших правок: строка №3 исправлена на `являетсяРесурсом(M&I)` / `имеетРесурс(M&I)`, блок «Терминология Process vs Function» удалён, пустые узлы исключены, для каждого Turtle-фрагмента даны схема и RDF-граф, а экземпляры снабжены числовыми суффиксами.

---

## 1. Исправленная таблица 11 семантических утверждений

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
| 10 | `externalSuperProcess` | `заимствует` | `заимствован, сам включен` | `Process` | Adopt |
| 11 | `externalSubProcess` | `заимствован` | `заимствует, включает` | `Process` | Adopt |

---

## 2. Про «пустой узел» (blank node): подробное пояснение

**Blank node** — ресурс RDF без IRI. В Turtle обозначается `[]` или `_:b0`. Согласно [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/#section-blank-nodes), blank node — это локальный анонимный ресурс; в семантике RDF он ведёт себя как экзистенциальная переменная: «существует некоторый ресурс, который…». Он не может быть адресован извне документа. В [Turtle 1.1](https://www.w3.org/TR/turtle/#sec-blank-nodes) `[]` — синтаксический сахар для blank node.

В OWL blank nodes часто возникают в аксиомах ограничений (`owl:Restriction`) и в `owl:AllDisjointClasses` с `owl:members`, потому что `owl:members` требует RDF-списка, а список в стандартной сериализации состоит из blank-узлов (`rdf:first` / `rdf:rest`). См. [OWL 2 Structural Specification](https://www.w3.org/TR/owl2-syntax/#Disjoint_Classes).

**Как обойтись без blank nodes:**

1. **Взаимоисключение классов — попарно через `owl:disjointWith`.** Это самая простая и читаемая конструкция, не порождающая blank nodes: `:A owl:disjointWith :B . :B owl:disjointWith :C .` [OWL 2 Primer](https://www.w3.org/TR/owl2-primer/#Disjoint_Classes).
2. **Ограничения — через именованные классы ограничений.** Вместо `:ProcessT rdfs:subClassOf [ ... ]` объявляем `:RestrParentMax1 a owl:Restriction ; owl:onProperty :имеетРодителя ; ...` и затем `:ProcessT rdfs:subClassOf :RestrParentMax1 .` Это даёт именованный ресурс, который можно переиспользовать и отлаживать.
3. **Групповое взаимоисключение без blank nodes.** Если нужен именно `owl:AllDisjointClasses`, можно объявить его именованным узлом: `:disjointStates a owl:AllDisjointClasses ; owl:members ( :A :B :C ) .` Но `owl:members` всё равно разворачивается в RDF-список, и стандартная сериализация создаст blank nodes для ячеек списка. Полностью без blank nodes можно обойтись, только если писать список именованными `rdf:List`-узлами (`:list1 rdf:first :A ; rdf:rest :list2 .` и т.д.) — это громоздко. Поэтому для классов состояний проще попарный `owl:disjointWith`.
4. **OWL Functional Syntax** позволяет записать `DisjointClasses(:A :B :C)` без blank nodes — если вы готовы работать не в Turtle.

В VADO v0.1 ниже используются **попарные `owl:disjointWith`** и **именованные restriction-классы**, так что blank nodes в онтологии отсутствуют.

---

## 3. Схема метамодели VADO v0.1 (Mermaid, с исправленной строкой 3)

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

    subgraph HIER["Группа Hierarchy (родословная)"]
        SUP["superProcess (ProcessT)"]
        SUB["subProcess (ProcessT)"]
    end

    subgraph EXT["Группа Adopt (заимствование)"]
        ESUP["externalSuperProcess (ProcessT)"]
        ESUB["externalSubProcess (ProcessT)"]
    end

    subgraph WF["Группа Workflow (цепочка)"]
        PREV["previousProcess (ProcessT)"]
        NEXT["nextProcess (ProcessT)"]
    end

    PROC["Process [currentProcess] (ProcessT)<br/>Свойства: id, label и т.п."]

    IN -->|"1: являетсяВходом (обратное: имеетВход)"| PROC
    PROC -->|"2: имеетВыход (обратное: являетсяВыходом)"| OUT
    MI -->|"3: являетсяРесурсом(M&I) (обратное: имеетРесурс(M&I))"| PROC
    ROLE -->|"4: являетсяИсполнителем (обратное: имеетИсполнителя)"| PROC
    TOOL -->|"5: являетсяИнструментом (обратное: используетИнструмент)"| PROC
    SUP -->|"6: имеетРебенка, подпроцессы (обратное: имеетРодителя, явл.Дочерн.)"| PROC
    PROC -->|"7: имеетРодителя [subProcess] (обратное: имеетРебенка, подпроцессы)"| SUB
    PREV -->|"8: имеетПоследующий (обратное: имеетПредыдущий, явл.След.)"| PROC
    PROC -->|"9: имеетПоследующий [nextProcess] (обратное: имеетПредыдущий, явл.След.)"| NEXT
    PROC -.->|"10: заимствован подпроцессом в сторонний — «нематеринский» процесс (обратное: заимствует)"| ESUP
    PROC -.->|"11: заимствует (содержит сторонний — «нематеринский» подпроцесс) (обратное: заимствован)"| ESUB
```

**Примечание о направлении стрелок:** на схеме направление выбрано для наглядности (от периферии к центру или от центра к периферии); активный и обратный предикаты указаны в подписи. В таблице раздела 1 направления соответствуют субъект → объект.

---

## 4. TBOX VADO v0.1 (Turtle)

### 4.1. Код TBOX с подробными комментариями

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс онтологии VADO
@prefix owl: <http://www.w3.org/2002/07/owl#> .                 # Пространство OWL
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .    # Пространство RDF
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # Пространство RDFS
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .              # Пространство XSD-типов

# ===== Объявление онтологии =====
:VADO a owl:Ontology ;                                          # Создание онтологии VADO
    rdfs:label "VADO v0.1"@en ;                                  # Человекочитаемое имя
    rdfs:comment "Value-Added chain Diagram Ontology v0.1: представление процесса со стороны VAD."@ru .  # Описание

# ===== Базовые классы =====
:ProcessT a owl:Class ;                                         # Класс «Процесс» (ProcessType)
    rdfs:label "ProcessType" ;                                  # Ярлык по требованию: ProcessType
    rdfs:comment "Процесс (функция) в VAD-представлении."@ru .

:ObjectT a owl:Class ;                                          # Класс «Объект» (ObjectType)
    rdfs:label "ObjectType" ;                                   # Ярлык по требованию: ObjectType
    rdfs:comment "Объект, участвующий в VAD-представлении."@ru .

# Взаимоисключение ProcessT и ObjectT (без пустых узлов, попарно)
:ProcessT owl:disjointWith :ObjectT .                           # Ни один индивид не может быть одновременно ProcessT и ObjectT

# ===== Слоты ObjectT (роли в VAD-виде) =====
:Input a owl:Class ; rdfs:subClassOf :ObjectT ;                 # Класс «Вход» — подкласс ObjectT
    rdfs:label "Input" ; rdfs:comment "Вход процесса (преобразуемый объект)."@ru .
:Output a owl:Class ; rdfs:subClassOf :ObjectT ;                # Класс «Выход» — подкласс ObjectT
    rdfs:label "Output" ; rdfs:comment "Выход процесса (результат)."@ru .
:MAndIResource a owl:Class ; rdfs:subClassOf :ObjectT ;         # Класс «M&I-resource» — материальный/информационный ресурс
    rdfs:label "M&I-resource" ; rdfs:comment "Материальный или информационный ресурс."@ru .
:Role a owl:Class ; rdfs:subClassOf :ObjectT ;                  # Класс «Role» — исполнитель
    rdfs:label "Role" ; rdfs:comment "Исполнитель (роль)."@ru .
:Tool a owl:Class ; rdfs:subClassOf :ObjectT ;                  # Класс «Tool» — инструмент
    rdfs:label "Tool" ; rdfs:comment "Инструмент (средство выполнения)."@ru .

# ===== Типология «Предмет»: состояния через подклассы =====
:Predmet a owl:Class ; rdfs:subClassOf :ObjectT ;               # Класс «Предмет» — подкласс ObjectT
    rdfs:label "Предмет" ; rdfs:comment "Материальный объект."@ru .
:Zagotovka a owl:Class ; rdfs:subClassOf :Predmet ;             # «Заготовка» — состояние предмета
    rdfs:label "Заготовка" ; rdfs:comment "Предмет в состоянии заготовки."@ru .
:Izdelye a owl:Class ; rdfs:subClassOf :Predmet ;               # «Изделие» — состояние предмета
    rdfs:label "Изделие" ; rdfs:comment "Предмет в состоянии изделия."@ru .
:Zagotovka owl:disjointWith :Izdelye .                          # Заготовка и Изделие взаимоисключающие

# ===== Типология «Документ»: состояния через подклассы =====
:Document a owl:Class ; rdfs:subClassOf :ObjectT ;              # Класс «Документ» — подкласс ObjectT
    rdfs:label "Документ" ; rdfs:comment "Документ."@ru .
:ShablonDokumenta a owl:Class ; rdfs:subClassOf :Document ;     # «ШаблонДокумента» — состояние документа
    rdfs:label "ШаблонДокумента" ; rdfs:comment "Документ в состоянии шаблона."@ru .
:PodpisannyDokument a owl:Class ; rdfs:subClassOf :Document ;   # «ПодписанныйДокумент» — состояние документа
    rdfs:label "ПодписанныйДокумент" ; rdfs:comment "Документ в состоянии подписанного."@ru .
:ShablonDokumenta owl:disjointWith :PodpisannyDokument .        # Шаблон и Подписанный взаимоисключающие

# ===== Группа I/O =====
:являетсяВходом a owl:ObjectProperty ;                          # Предикат: объект является входом процесса
    rdfs:domain :Input ; rdfs:range :ProcessT ;                 # Домен — Input, диапазон — ProcessT
    owl:inverseOf :имеетВход ;                                  # Обратный предикат
    rdfs:label "являетсяВходом" .

:имеетВход a owl:ObjectProperty ;                               # Предикат: процесс имеет вход
    rdfs:domain :ProcessT ; rdfs:range :Input ;                 # Домен — ProcessT, диапазон — Input
    rdfs:label "имеетВход" .

:являетсяВыходом a owl:ObjectProperty ;                         # Предикат: объект является выходом процесса
    rdfs:domain :Output ; rdfs:range :ProcessT ;                # Домен — Output, диапазон — ProcessT
    owl:inverseOf :имеетВыход ;                                 # Обратный предикат
    rdfs:label "являетсяВыходом" .

:имеетВыход a owl:ObjectProperty ;                              # Предикат: процесс имеет выход
    rdfs:domain :ProcessT ; rdfs:range :Output ;                # Домен — ProcessT, диапазон — Output
    rdfs:label "имеетВыход" .

# ===== Группа Resource (строка 3 исправлена) =====
:являетсяРесурсом a owl:ObjectProperty ;                        # Предикат: M&I-resource является ресурсом процесса
    rdfs:domain :MAndIResource ; rdfs:range :ProcessT ;         # Домен — MAndIResource, диапазон — ProcessT
    owl:inverseOf :имеетРесурс ;                                # Обратный предикат
    rdfs:label "являетсяРесурсом(M&I)" .

:имеетРесурс a owl:ObjectProperty ;                             # Предикат: процесс имеет ресурс
    rdfs:domain :ProcessT ; rdfs:range :MAndIResource ;         # Домен — ProcessT, диапазон — MAndIResource
    rdfs:label "имеетРесурс(M&I)" .

:являетсяИсполнителем a owl:ObjectProperty ;                    # Предикат: роль является исполнителем процесса
    rdfs:domain :Role ; rdfs:range :ProcessT ;                  # Домен — Role, диапазон — ProcessT
    owl:inverseOf :имеетИсполнителя ;                           # Обратный предикат
    rdfs:label "являетсяИсполнителем" .

:имеетИсполнителя a owl:ObjectProperty ;                        # Предикат: процесс имеет исполнителя
    rdfs:domain :ProcessT ; rdfs:range :Role ;                  # Домен — ProcessT, диапазон — Role
    rdfs:label "имеетИсполнителя" .

:являетсяИнструментом a owl:ObjectProperty ;                    # Предикат: инструмент используется процессом
    rdfs:domain :Tool ; rdfs:range :ProcessT ;                  # Домен — Tool, диапазон — ProcessT
    owl:inverseOf :используетИнструмент ;                       # Обратный предикат
    rdfs:label "являетсяИнструментом" .

:используетИнструмент a owl:ObjectProperty ;                    # Предикат: процесс использует инструмент
    rdfs:domain :ProcessT ; rdfs:range :Tool ;                  # Домен — ProcessT, диапазон — Tool
    rdfs:label "используетИнструмент" .

# ===== Группа Hierarchy =====
:имеетРодителя a owl:ObjectProperty ;                           # Предикат: процесс имеет родителя
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    owl:inverseOf :имеетРебенка ;                               # Обратный предикат
    rdfs:label "имеетРодителя" .

:имеетРебенка a owl:ObjectProperty ;                            # Предикат: процесс имеет ребёнка (подпроцесс)
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    rdfs:label "имеетРебенка" .

# ===== Группа Workflow =====
:имеетПоследующий a owl:ObjectProperty ;                        # Предикат: процесс имеет следующий в цепочке
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    owl:inverseOf :имеетПредыдущий ;                            # Обратный предикат
    rdfs:label "имеетПоследующий" .

:имеетПредыдущий a owl:ObjectProperty ;                         # Предикат: процесс имеет предыдущий в цепочке
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    rdfs:label "имеетПредыдущий" .

# ===== Группа Adopt =====
:заимствует a owl:ObjectProperty ;                              # Предикат: процесс заимствует другой процесс
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    owl:inverseOf :заимствован ;                                # Обратный предикат
    rdfs:label "заимствует" .

:заимствован a owl:ObjectProperty ;                             # Предикат: процесс заимствован другим
    rdfs:domain :ProcessT ; rdfs:range :ProcessT ;              # Домен и диапазон — ProcessT
    rdfs:label "заимствован" .

# ===== Ограничения кардинальности (именованные классы, без пустых узлов) =====
:RestrParentMax1 a owl:Restriction ;                            # Именованный класс ограничения: не более одного родителя
    owl:onProperty :имеетРодителя ;                             # Ограничение на свойство «имеетРодителя»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;   # Максимум 1
    owl:onClass :ProcessT ;                                     # Значение — ProcessT
    rdfs:comment "Не более одного родителя у процесса."@ru .

:ProcessT rdfs:subClassOf :RestrParentMax1 .                    # ProcessT подчиняется ограничению

:RestrNextMax1 a owl:Restriction ;                              # Не более одного следующего процесса
    owl:onProperty :имеетПоследующий ;                          # Ограничение на «имеетПоследующий»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;   # Максимум 1
    owl:onClass :ProcessT .                                     # Значение — ProcessT

:ProcessT rdfs:subClassOf :RestrNextMax1 .                      # ProcessT подчиняется ограничению

:RestrPrevMax1 a owl:Restriction ;                              # Не более одного предыдущего процесса
    owl:onProperty :имеетПредыдущий ;                           # Ограничение на «имеетПредыдущий»
    owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;   # Максимум 1
    owl:onClass :ProcessT .                                     # Значение — ProcessT

:ProcessT rdfs:subClassOf :RestrPrevMax1 .                      # ProcessT подчиняется ограничению
```

### 4.2. Схема для TBOX

Схема метамодели для TBOX — это диаграмма из раздела 3 (VADO v0.1). Дополнительно ниже — RDF-граф классов TBOX.

### 4.3. RDF-граф TBOX (классы и взаимоисключения)

```mermaid
flowchart TB
    ProcessT["ProcessT (ProcessType)"]
    ObjectT["ObjectT (ObjectType)"]
    Input["Input"]
    Output["Output"]
    MAndI["M&I-resource"]
    Role["Role"]
    Tool["Tool"]
    Predmet["Предмет"]
    Document["Документ"]
    Zagotovka["Заготовка"]
    Izdelye["Изделие"]
    Shablon["ШаблонДокумента"]
    Podpis["ПодписанныйДокумент"]

    Input -->|rdfs:subClassOf| ObjectT
    Output -->|rdfs:subClassOf| ObjectT
    MAndI -->|rdfs:subClassOf| ObjectT
    Role -->|rdfs:subClassOf| ObjectT
    Tool -->|rdfs:subClassOf| ObjectT
    Predmet -->|rdfs:subClassOf| ObjectT
    Document -->|rdfs:subClassOf| ObjectT
    Zagotovka -->|rdfs:subClassOf| Predmet
    Izdelye -->|rdfs:subClassOf| Predmet
    Shablon -->|rdfs:subClassOf| Document
    Podpis -->|rdfs:subClassOf| Document

    ProcessT -.->|owl:disjointWith| ObjectT
    Zagotovka -.->|owl:disjointWith| Izdelye
    Shablon -.->|owl:disjointWith| Podpis
```

**RDF-граф свойств (обратные пары):**

```mermaid
flowchart LR
    p1["являетсяВходом"] <-->|owl:inverseOf| p1i["имеетВход"]
    p2["являетсяВыходом"] <-->|owl:inverseOf| p2i["имеетВыход"]
    p3["являетсяРесурсом(M&I)"] <-->|owl:inverseOf| p3i["имеетРесурс(M&I)"]
    p4["являетсяИсполнителем"] <-->|owl:inverseOf| p4i["имеетИсполнителя"]
    p5["являетсяИнструментом"] <-->|owl:inverseOf| p5i["используетИнструмент"]
    p6["имеетРодителя"] <-->|owl:inverseOf| p6i["имеетРебенка"]
    p7["имеетПоследующий"] <-->|owl:inverseOf| p7i["имеетПредыдущий"]
    p8["заимствует"] <-->|owl:inverseOf| p8i["заимствован"]
```

---

## 5. ABOX-пример 1: изготовление табуретки (`Предмет`)

### 5.1. Код ABOX 1 с комментариями

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS для label

# ===== Процессы =====
# Создание экземпляра класса ProcessT: родительский процесс (superProcess)
:proc_furniture_01 a :ProcessT ;                                # Экземпляр ProcessT №01
    rdfs:label "Произвести мебель" ;                            # Название процесса
    :имеетРебенка :proc_stool_01 .                              # Имеет дочерний процесс «Изготовить табуретку»

# Создание экземпляра класса ProcessT: текущий процесс
:proc_stool_01 a :ProcessT ;                                    # Экземпляр ProcessT №01 текущего процесса
    rdfs:label "Изготовить табуретку" ;                         # Название процесса
    :имеетРодителя :proc_furniture_01 ;                         # Родитель — «Произвести мебель»
    :имеетПоследующий :proc_paint_01 ;                          # Следующий — «Покрасить табуретку»
    :имеетПредыдущий :proc_cut_01 .                             # Предыдущий — «Распилить заготовку»

# Создание экземпляра класса ProcessT: предыдущий процесс
:proc_cut_01 a :ProcessT ;                                      # Экземпляр ProcessT №01
    rdfs:label "Распилить заготовку" ;                          # Название процесса
    :имеетПоследующий :proc_stool_01 .                          # Следующий — «Изготовить табуретку»

# Создание экземпляра класса ProcessT: следующий процесс
:proc_paint_01 a :ProcessT ;                                    # Экземпляр ProcessT №01
    rdfs:label "Покрасить табуретку" ;                          # Название процесса
    :имеетПредыдущий :proc_stool_01 .                           # Предыдущий — «Изготовить табуретку»

# Создание экземпляра класса ProcessT: внешний super-процесс (adopt)
:proc_ext_super_01 a :ProcessT ;                                # Экземпляр ProcessT №01
    rdfs:label "Производство корпусной мебели" ;                # Название внешнего процесса
    :заимствует :proc_stool_01 .                                # Заимствует «Изготовить табуретку»

# Создание экземпляра класса ProcessT: внешний sub-процесс (adopt)
:proc_ext_sub_01 a :ProcessT ;                                  # Экземпляр ProcessT №01
    rdfs:label "Проверка качества" ;                            # Название внешнего подпроцесса
    :заимствован :proc_stool_01 .                               # Заимствован процессом «Изготовить табуретку»

# ===== Вход и выход (Предмет в разных состояниях) =====
# Создание экземпляра класса Zagotovka и Input: заготовка — вход
:zagotovka_01 a :Zagotovka, :Input ;                            # Экземпляр Zagotovka №01, одновременно Input
    rdfs:label "Доска 40×200×2000" ;                            # Название объекта
    :являетсяВходом :proc_stool_01 .                            # Является входом процесса «Изготовить табуретку»

# Создание экземпляра класса Izdelye и Output: табуретка — выход
:taburetka_01 a :Izdelye, :Output ;                             # Экземпляр Izdelye №01, одновременно Output
    rdfs:label "Табуретка складная" ;                           # Название объекта
    :являетсяВыходом :proc_stool_01 .                           # Является выходом процесса «Изготовить табуретку»

# ===== Ресурсы (M&I-resource) =====
# Создание экземпляра класса MAndIResource: гвозди
:gvozdi_01 a :MAndIResource ;                                   # Экземпляр MAndIResource №01
    rdfs:label "Гвозди 3×50" ;                                  # Название ресурса
    :являетсяРесурсом :proc_stool_01 .                          # Является ресурсом процесса «Изготовить табуретку»

# Создание экземпляра класса MAndIResource: клей
:kley_01 a :MAndIResource ;                                     # Экземпляр MAndIResource №01
    rdfs:label "Клей ПВА" ;                                     # Название ресурса
    :являетсяРесурсом :proc_stool_01 .                          # Является ресурсом процесса «Изготовить табуретку»

# ===== Исполнитель (Role) =====
# Создание экземпляра класса Role: столяр
:stolyar_01 a :Role ;                                           # Экземпляр Role №01
    rdfs:label "Столяр" ;                                       # Название роли
    :являетсяИсполнителем :proc_stool_01 .                      # Является исполнителем процесса «Изготовить табуретку»

# ===== Инструменты (Tool) =====
# Создание экземпляра класса Tool: стамеска
:stameska_01 a :Tool ;                                          # Экземпляр Tool №01
    rdfs:label "Стамеска" ;                                     # Название инструмента
    :являетсяИнструментом :proc_stool_01 .                      # Является инструментом процесса «Изготовить табуретку»

# Создание экземпляра класса Tool: молоток
:molotok_01 a :Tool ;                                           # Экземпляр Tool №01
    rdfs:label "Молоток" ;                                      # Название инструмента
    :являетсяИнструментом :proc_stool_01 .                      # Является инструментом процесса «Изготовить табуретку»
```

### 5.2. Схема для ABOX 1 (паттерн VAD для процесса «Изготовить табуретку»)

```mermaid
flowchart TB
    subgraph P["Процессы"]
        PF["proc_furniture_01 (superProcess)"]
        PS["proc_stool_01 (currentProcess)"]
        PC["proc_cut_01 (previousProcess)"]
        PP["proc_paint_01 (nextProcess)"]
        PES["proc_ext_super_01 (externalSuperProcess)"]
        PEB["proc_ext_sub_01 (externalSubProcess)"]
    end

    subgraph O["Объекты"]
        Z["zagotovka_01 : Zagotovka, Input"]
        T["taburetka_01 : Izdelye, Output"]
        G["gvozdi_01 : M&I-resource"]
        K["kley_01 : M&I-resource"]
        S["stolyar_01 : Role"]
        ST["stameska_01 : Tool"]
        M["molotok_01 : Tool"]
    end

    PF -->|"имеетРебенка"| PS
    PC -->|"имеетПоследующий"| PS
    PS -->|"имеетПоследующий"| PP
    PS -->|"имеетПредыдущий"| PC
    PS -->|"имеетРодителя"| PF
    PES -->|"заимствует"| PS
    PEB -->|"заимствован"| PS

    Z -->|"являетсяВходом"| PS
    PS -->|"имеетВыход"| T
    G -->|"являетсяРесурсом"| PS
    K -->|"являетсяРесурсом"| PS
    S -->|"являетсяИсполнителем"| PS
    ST -->|"являетсяИнструментом"| PS
    M -->|"являетсяИнструментом"| PS
```

### 5.3. RDF-граф ABOX 1

```mermaid
flowchart LR
    PF["proc_furniture_01 : ProcessT"]
    PS["proc_stool_01 : ProcessT"]
    PC["proc_cut_01 : ProcessT"]
    PP["proc_paint_01 : ProcessT"]
    PES["proc_ext_super_01 : ProcessT"]
    PEB["proc_ext_sub_01 : ProcessT"]
    Z["zagotovka_01 : Zagotovka, Input"]
    T["taburetka_01 : Izdelye, Output"]
    G["gvozdi_01 : M&I-resource"]
    K["kley_01 : M&I-resource"]
    S["stolyar_01 : Role"]
    ST["stameska_01 : Tool"]
    M["molotok_01 : Tool"]

    PF -->|имеетРебенка| PS
    PS -->|имеетРодителя| PF
    PS -->|имеетПредыдущий| PC
    PC -->|имеетПоследующий| PS
    PS -->|имеетПоследующий| PP
    PP -->|имеетПредыдущий| PS
    PES -->|заимствует| PS
    PEB -->|заимствован| PS

    Z -->|являетсяВходом| PS
    PS -->|имеетВыход| T
    G -->|являетсяРесурсом| PS
    K -->|являетсяРесурсом| PS
    S -->|являетсяИсполнителем| PS
    ST -->|являетсяИнструментом| PS
    M -->|являетсяИнструментом| PS
```

---

## 6. ABOX-пример 2: документы (`Документ`)

### 6.1. Код ABOX 2 с комментариями

```turtle
@prefix : <http://example.org/vado#> .                          # Базовый префикс
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .         # RDFS для label

# ===== Процессы =====
# Создание экземпляра класса ProcessT: родительский процесс
:proc_docflow_01 a :ProcessT ;                                  # Экземпляр ProcessT №01
    rdfs:label "Документооборот" ;                              # Название процесса
    :имеетРебенка :proc_sign_01 .                               # Имеет дочерний процесс «Подписать заявление»

# Создание экземпляра класса ProcessT: текущий процесс
:proc_sign_01 a :ProcessT ;                                     # Экземпляр ProcessT №01
    rdfs:label "Подписать заявление" ;                          # Название процесса
    :имеетРодителя :proc_docflow_01 ;                           # Родитель — «Документооборот»
    :имеетПредыдущий :proc_create_01 ;                          # Предыдущий — «Создать заявление»
    :имеетПоследующий :proc_register_01 .                       # Следующий — «Зарегистрировать заявление»

# Создание экземпляра класса ProcessT: предыдущий процесс
:proc_create_01 a :ProcessT ;                                   # Экземпляр ProcessT №01
    rdfs:label "Создать заявление" ;                            # Название процесса
    :имеетПоследующий :proc_sign_01 .                           # Следующий — «Подписать заявление»

# Создание экземпляра класса ProcessT: следующий процесс
:proc_register_01 a :ProcessT ;                                 # Экземпляр ProcessT №01
    rdfs:label "Зарегистрировать заявление" ;                   # Название процесса
    :имеетПредыдущий :proc_sign_01 .                            # Предыдущий — «Подписать заявление»

# Создание экземпляра класса ProcessT: внешний super-процесс
:proc_ext_super_01 a :ProcessT ;                                # Экземпляр ProcessT №01
    rdfs:label "Административный регламент" ;                   # Название внешнего процесса
    :заимствует :proc_sign_01 .                                 # Заимствует «Подписать заявление»

# Создание экземпляра класса ProcessT: внешний sub-процесс
:proc_ext_sub_01 a :ProcessT ;                                  # Экземпляр ProcessT №01
    rdfs:label "Проверка контрагента" ;                         # Название внешнего подпроцесса
    :заимствован :proc_sign_01 .                                # Заимствован процессом «Подписать заявление»

# ===== Вход и выход (Документ в разных состояниях) =====
# Создание экземпляра класса ShablonDokumenta и Input: шаблон заявления — вход
:zayavlenie_01 a :ShablonDokumenta, :Input ;                    # Экземпляр ShablonDokumenta №01, одновременно Input
    rdfs:label "Заявление клиента (шаблон)" ;                   # Название документа
    :являетсяВходом :proc_sign_01 .                             # Является входом процесса «Подписать заявление»

# Создание экземпляра класса PodpisannyDokument и Output: подписанное заявление — выход
:zayavlenie_podpisano_01 a :PodpisannyDokument, :Output ;       # Экземпляр PodpisannyDokument №01, одновременно Output
    rdfs:label "Заявление клиента (подписанное)" ;              # Название документа
    :являетсяВыходом :proc_sign_01 .                            # Является выходом процесса «Подписать заявление»

# ===== Ресурсы (M&I-resource) =====
# Создание экземпляра класса MAndIResource: регламент
:reglament_01 a :MAndIResource ;                                # Экземпляр MAndIResource №01
    rdfs:label "Регламент подписания заявлений" ;               # Название ресурса
    :являетсяРесурсом :proc_sign_01 .                           # Является ресурсом процесса «Подписать заявление»

# ===== Исполнитель (Role) =====
# Создание экземпляра класса Role: секретарь
:sekretar_01 a :Role ;                                          # Экземпляр Role №01
    rdfs:label "Секретарь" ;                                    # Название роли
    :являетсяИсполнителем :proc_sign_01 .                       # Является исполнителем процесса «Подписать заявление»

# ===== Инструменты (Tool) =====
# Создание экземпляра класса Tool: СЭД
:sed_01 a :Tool ;                                               # Экземпляр Tool №01
    rdfs:label "СЭД «Дело»" ;                                   # Название инструмента
    :являетсяИнструментом :proc_sign_01 .                       # Является инструментом процесса «Подписать заявление»

# Создание экземпляра класса Tool: электронная подпись
:ep_01 a :Tool ;                                                # Экземпляр Tool №01
    rdfs:label "Электронная подпись" ;                          # Название инструмента
    :являетсяИнструментом :proc_sign_01 .                       # Является инструментом процесса «Подписать заявление»
```

### 6.2. Схема для ABOX 2

```mermaid
flowchart TB
    subgraph P["Процессы"]
        PD["proc_docflow_01 (superProcess)"]
        PS["proc_sign_01 (currentProcess)"]
        PCR["proc_create_01 (previousProcess)"]
        PRG["proc_register_01 (nextProcess)"]
        PES["proc_ext_super_01 (externalSuperProcess)"]
        PEB["proc_ext_sub_01 (externalSubProcess)"]
    end

    subgraph O["Объекты"]
        Z["zayavlenie_01 : ShablonDokumenta, Input"]
        ZP["zayavlenie_podpisano_01 : PodpisannyDokument, Output"]
        R["reglament_01 : M&I-resource"]
        S["sekretar_01 : Role"]
        SED["sed_01 : Tool"]
        EP["ep_01 : Tool"]
    end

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
    EP -->|"являетсяИнструментом"| PS
```

### 6.3. RDF-граф ABOX 2

```mermaid
flowchart LR
    PD["proc_docflow_01 : ProcessT"]
    PS["proc_sign_01 : ProcessT"]
    PCR["proc_create_01 : ProcessT"]
    PRG["proc_register_01 : ProcessT"]
    PES["proc_ext_super_01 : ProcessT"]
    PEB["proc_ext_sub_01 : ProcessT"]
    Z["zayavlenie_01 : ShablonDokumenta, Input"]
    ZP["zayavlenie_podpisano_01 : PodpisannyDokument, Output"]
    R["reglament_01 : M&I-resource"]
    S["sekretar_01 : Role"]
    SED["sed_01 : Tool"]
    EP["ep_01 : Tool"]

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
    EP -->|являетсяИнструментом| PS
```

---

## 7. Итог

- Строка №3 исправлена: `M&I-resource — являетсяРесурсом(M&I) — Process`, обратный — `имеетРесурс(M&I)`.
- Блок «Терминология Process vs Function» удалён.
- Пустые узлы исключены: взаимоисключение задано попарным `owl:disjointWith`; ограничения кардинальности — именованными классами `:RestrParentMax1`, `:RestrNextMax1`, `:RestrPrevMax1`. Дано пояснение о blank nodes со ссылками на [RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/#section-blank-nodes) и [Turtle 1.1](https://www.w3.org/TR/turtle/#sec-blank-nodes).
- Метамодель VADO v0.1 продублирована в Mermaid с учётом исправленной строки 3.
- Для каждого Turtle-фрагмента (TBOX, ABOX 1, ABOX 2) приведены схема и RDF-граф.
- В TBOX добавлены `rdfs:label "ProcessType"` и `rdfs:label "ObjectType"`, указано взаимоисключение `ProcessT` и `ObjectT`.
- Экземпляры снабжены числовыми суффиксами `_01`; в комментариях явно указано «Создание экземпляра класса …».
  
