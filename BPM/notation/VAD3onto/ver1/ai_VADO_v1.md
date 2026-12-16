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
