## 1 pub-task
### 1
Детально описать и опубликовать МетаМодель VAD одной или нескольких BPM-систем.
### 2
Показать как выгружать из BPM-системы МетаМодель VAD в "родном" (обычной таблицей как в ARIS, см. [ARIS_Method_Reference.pdf](https://github.com/bpmbpm/doc/tree/main/BPM/ARIS/SCHEER/BASE)) несемантическом формате.
### 3 
Выгрузить из BPM-системы МетаМодель VAD в несемантическом (родном) формате и показать как из неё руками собрать онтологию (МетаМодель в семантическом формате), т.е. в формализме DL\LD, например, на языке OWL\RDF, см. [6-tbox](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_VADO_v1e.md#6-tbox-%D1%84%D0%B0%D0%B9%D0%BB-1-vadottl-%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D0%B0%D1%8F-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D1%8F-%D0%BC%D0%B5%D1%82%D0%B0%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C).  
### 4 
Выгрузка из BPM-системы Онтологии VAD в OWL\RDF, т.е. в семантическом формате (формализме). При наличии в BPM-системе OWL\RDF экспорта онтологии VAD. Точнее любого экспорта типа Exporting to OWL/RDF, например, [sparx](https://sparxsystems.com/enterprise_architect_user_guide/17.0/modeling_languages/exporting__owl_rdf_xml.html), см. обзор ниже *п. 3.1 Exporting to OWL/RDF*. Экспорт как онтологий (МетаМоделй), так и самих моделей в стандарт (тем более семантический) типа OWL/RDF претендует на универсальный механизм для обмена между разными BPM-системами.  
### 5 
Показать подход как из несемантической BPM-системы сделать семантическую BPM-систему. По аналогии как из несемантической Wiki-системы MediaWiki сделана семантическая Wiki-система [Semantic MediaWiki](https://habr.com/ru/articles/173877/).
### 6 
Обзорная статья \ публикация по семантике в BPM-системах и формализме ее представления (DL\LD): от таблиц как в ARIS до Semantic BPM. Semantic Repositories, граф знаний, условно: "BPM-система на принципах wikidata". 
### 7
Исследование и изложение (описание) любого направления из https://github.com/bpmbpm/doc/tree/main/BPM/notation/VAD3onto/ver1#9-evolution

---

## 2 term
### DL\LD
- DL [Description logic](https://web.archive.org/web/20160514000856/https://ru.wikipedia.org/wiki/%D0%94%D0%B5%D1%81%D0%BA%D1%80%D0%B8%D0%BF%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D0%B0%D1%8F_%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D0%B0) ; [Intro](https://www.inf.unibz.it/~franconi/dl/course/dlhb/dlhb-01.pdf)
- LD [Linked data](https://ru.wikipedia.org/wiki/Linked_data) 
### BPM-systems
BPM-система, EA-система и подобное, где есть репозитарий объектов. Тут "BPM-система" упоминается как синоним EA-система.
  - BPM, Business Process Management (mgmt), Управление бизнес-процессами
  - EA, Enterprise Architecture, Архитектура предприятия \ корпоративная архитектура 

"BPM-система №1" - это ARIS TollSet (1992). Не ARIS Express, а именно система документирования (моделирования) процессов с графической составляющей (схемы процессов) в связке с репозитарием объектов (единый реестр, включающий свойства объектов). Наличие выделенного репозитария объектов (отдельного от схем процессов) отличает класс систем BPM «Рисовалка бизнес-процессов» (например, ARIS Express, visio, drawio) от BPM-систем (ARIS TollSet, BPM-X, visio + excel). 

### wikidata 
Семантическиий вариант Википедии: 
- https://www.wikidata.org/wiki/Wikidata:Main_Page
- https://habr.com/ru/articles/804035/
### OWL\RDF
- RDF https://ru.wikipedia.org/wiki/Resource_Description_Framework
- Semantic Repositories https://gate.ac.uk/wiki/TrainingCourseAug2010/track4-slides/module-15.pdf
- https://trinidata.ru/tech_tech.htm

---

## 3 annex
### 3.1 Exporting to OWL/RDF
Анализ BPM-систем (управление бизнес-процессами) и EA (архитектура предприятия), которые имеют выгрузку моделей или онтологий (метамоделей) в форматы RDF \ OWL или иные с формальной семантикой.

---
Коротко: «из коробки» RDF/OWL умеют единицы — из EA это в первую очередь **Sparx Enterprise Architect** (нативная поддержка ODM/OWL-RDF), из BPM — скорее **экосистема конвертеров и исследовательских прототипов** вокруг BPMN 2.0, чем классические BPMS (ARIS, HOPEX, ADONIS). Ниже — разбор по обоим классам.

## EA-инструменты

| Инструмент | Путь к RDF/OWL | Зрелость |
|---|---|---|
| Sparx Enterprise Architect | Нативно: импорт/экспорт OWL/RDF XML в рамках ODM | Продуктовая |
| Archi (ArchiMate, open source) | Плагины/внешние проекты: OWLExchange, Linked.Archi | Полупродуктовая |
| ADOxx (платформа BOC) | Экспериментальный RDF/OWL-экспортер | Экспериментальная |
| MEGA HOPEX, Bizzdesign, Alfabet, LeanIX | Только проприетарные форматы и API; OWL — самодельным ETL | — |

**Sparx Enterprise Architect** — единственный классический EA-инструмент с встроенной поддержкой онтологий: есть метамодель ODM (Ontology Definition Metamodel) и команды импорта/экспорта содержимого пакетов `owlOntology`/`rdfDocument` в файлы `.owl`/`.rdf`. Показательно, что FIBO (финансовая онтология EDMC) изначально моделировалась именно в Sparx EA, который умеет читать OWL, хоть и с ограничениями. Есть и дополнение `Data Tango / ea+rdf` — адд-ин для импорта/экспорта онтологий с генерацией HTML и кода, как «низкий порог входа» в графы знаний для EA-практиков. [```1```](https://sparxsystems.com/enterprise_architect_user_guide/17.0/modeling_languages/exporting__owl_rdf_xml.html)[```6```](https://sparxsystems.com/enterprise_architect_user_guide/16.0/modeling_languages/odm_commands.html)[```14```](https://fib-dm.com/finance-ontology-transform-data-model/)[```26```](https://gitlab.com/data-tango/ea-rdf)

**Archi** — самой из коробки экспорта в OWL нет, официальная позиция сообщества: либо XSLT над сырым `*.archimate`, либо свой плагин на OWL API. Реальные пути: плагин `archimatetool/OWLExchange` на OWL API (правда, собран под старую версию Archi 3), проект `ArchiMate_Ontology` — онтология ArchiMate 3.2 в OWL/RDF с визуализацией и SPARQL, и связка **Linked.Archi** — семантические ассеты ArchiMate 4.0 (онтология в Turtle, SHACL для ограничений, SPARQL для дериваций и анализа влияния). [```7```](https://forum.archimatetool.com/index.php?topic=309.0)[```27```](https://github.com/archimatetool/OWLExchange)[```8```](https://github.com/yasenstar/ArchiMate_Ontology)[```9```](https://meta.linked.archi/docs/guide/archimate/archimate-4.0-modeling-guide/)

**ADOxx** — платформа BOC (на ней построен ADONIS) имеет экспериментальный компонент RDF Exporter с выгрузкой моделей в RDF. MEGA HOPEX и Bizzdesign в публичных материалах RDF/OWL не экспортируют — там путь только через проприетарные API. [```39```](https://www.adoxx.org/live/documents/10157/86654/ADOxx_RDF_EXPORT.pdf/02b2aab5-e818-4e31-8386-76d71dc6c3ec)

## BPM-системы

| Инструмент/подход | Что выгружает | Зрелость |
|---|---|---|
| QualiBPMN (freebpmnquality) | BPMN 2.0 + OWL/RDF прямо в браузере | Рабочий прототип |
| BPMN2SBPM | BPMN-файл → S-BPM OWL | Прототип |
| bpmn2stampo (KBSS, Чешский техуниверситет) | BPMN 2.0 → онтология BBO (Turtle) | Рабочий конвертер |
| S-BPM стандарт | Синтаксис сам определён OWL-онтологией | Стандартизован |
| ARIS, HOPEX, Camunda и др. | Нативной выгрузки OWL нет; BPMN XML как промежуточник | — |

**QualiBPMN** — открытый браузерный инструмент, позиционируется как «BPMN 2.0 & OWL/RDF semantic process modeling in a browser»; проект также делает контроль качества моделей (синтаксическая и семантическая проверка). [```11```](https://sourceforge.net/projects/bpmnview/)[```65```](https://freebpmnquality.github.io/services/analytics/)

**Конвертеры BPMN → OWL** — самая живая зона. `BPMN2SBPM` берёт BPMN-файл и генерирует S-BPM OWL-файл через OWL API. Конвертер `bpmn2stampo` принимает валидный BPMN 2.0 и преобразует процессы вместе с оргструктурой в онтологию BBO в Turtle — совместим с любым инструментом, экспортирующим BPMN 2.0 (в тестах — модели из Bonita). В академической среде есть наборы правил трансформации аннотированных BPMN-моделей в OWL2 и готовые онтологии: BBO (BPMN 2.0 Based Ontology) и BPMN-onto, извлечённая из спецификации BPMN 2.0. [```74```](https://github.com/reiterma13/BPMN-to-S-BPM-Ontology)[```13```](https://dspace.cvut.cz/server/api/core/bitstreams/2c0f8227-edf3-4982-8d50-fa7b86f029fa/content)[```5```](https://www.researchgate.net/publication/351241524_Transformation_of_BPMN_Model_into_an_OWL2_Ontology)

Отдельная ветка — **S-BPM**: синтаксис стандарта формально определён через OWL-онтологию, а семантика исполнения — через абстрактные машины состояний; реализован обмен моделью в виде OWL-файла. [```12```](https://arxiv.org/pdf/1905.00499)

**ARIS** и другие классические BPMS нативного RDF/OWL не имеют: они основаны на «семантике, но нестандартной», хранят модели в закрытых форматах (ARIS Document Format и т. п.) и вращаются вокруг цикла импорт-экспорт собственных XML. 

## Практический вывод

Для вашего стека (triplestore + Linked Data) реалистичные сценарии:

- **BPM-контур**: моделируйте в любом BPMN 2.0-совместимом редакторе (это де-факто открытый формат обмена) и гоните через конвертер в BBO/S-BPM OWL в triplestore — с SPARQL-запросами по процессам, как в PM2ONTO, который генерирует OWL автоматически и идёт с готовыми SPARQL-запросами. [```67```](https://stormbpmn.com/blog/bpmn/bpmn-polnoe-rukovodsko-na-primeryah)[```5```](https://www.researchgate.net/publication/351241524_Transformation_of_BPMN_Model_into_an_OWL2_Ontology)
- **EA-контур**: Sparx EA (нативный ODM-экспорт) либо Archi + Linked.Archi — вторая интереснее: там вся семантика ArchiMate 4.0 разложена на OWL-классы и SHACL-шейпы, причём ограничения целостности живут именно в SHACL, а не в OWL. [```9```](https://meta.linked.archi/docs/guide/archimate/archimate-4.0-modeling-guide/)

Главный риск во всех вариантах — потеря точности при маппинге метамоделей: ограничения, кардинальности и-defined classes не всегда переносятся один к одному (классический пример — трансформация объектных свойств OWL в модель данных с неоднозначностью и потерями), а обратное преобразование «OWL → схема» без ссылки на исходную нотацию теряет визуальную часть. Если хотите, могу глубже разобрать один из конкретных путей — например, схему трансформации BPMN → BBO в Turtle и как её встроить в ваш triplestore-пайплайн. [```14```](https://fib-dm.com/finance-ontology-transform-data-model/)

 
