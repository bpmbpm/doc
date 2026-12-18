## 1
exportRDF.md  
start https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/draft/task1.md#31-exporting-to-owlrdf

## 1 Exporting to OWL/RDF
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

## 2
Есть другие системы Не "BPM (управление бизнес-процессами) систем и EA (архитектура предприятия)", которые также позволяют рисовать схемы и выгружать их в OWL-RDF или иные с формальной семантикой.  
Например, выгрузка Сети Петри и подобное.  

---

Да, таких систем заметно больше — просто они живут в соседних нишах: визуальные онтологические редакторы, концептуальные/UML-инструменты и сообщество сетей Петри. Разбил по трём группам.

## Визуальные редакторы онтологий: рисуешь — получаешь OWL/RDF

Здесь схема и есть онтология, без потерь на трансформацию.

| Инструмент | Что рисуешь | Что получаешь |
|---|---|---|
| OWLGrEd | OWL 2 в UML-подобной нотации | .owl, SVG, RDF |
| Eddy (язык Graphol) | Онтологию целиком как граф-диаграмму | OWL 2, Graphol |
| OntoGrapher (web) | ОнтоUML/SKOS-концептуальные модели | OWL, SKOS, Turtle (gUFO) |
| Protégé + VOWL/OntoGraf | Таблично-графовое редактирование | RDF(S), OWL, XML Schema |
| yEd + Graffoo | OWL-диаграммы стандартной палитрой yEd | OWL через конвертер |

**OWLGrEd** — классика: UML-нотация плюс Manchester-синтаксис для выражений, экспорт онтологии в `.owl` в два клика и визуализация готовых `.owl`-файлов. Есть расширенная версия OWLGrEd/S для разметки аксиом как ограничений целостности под Stardog — полезно, если вам нужна закрыто-мировая семантика для СУБД, а не чистый открытый мир. [```12```](https://owlgred.lumii.lv/get_started)[```43```](https://stackoverflow.com/questions/66720/are-there-any-tools-to-visualize-a-rdf-graph-please-include-a-screenshot)

**Eddy и Graphol** — самый интересный случай «формальности»: Graphol — полностью графический язык, доказанно эквивалентный OWL 2, то есть каждая диаграмма точно соответствует набору аксиом и наоборот. Eddy умеет импортировать готовые OWL 2-онтологии обратно в диаграммы. Рядом лежит **Graffoo** — графическая нотация для OWL в виде палитры для yEd, если хочется остаться в привычном редакторе. [```35```](https://www.researchgate.net/publication/362107423_From_OWL_to_Graphol_Importing_Ontologies_into_Eddy_the_Editor)[```38```](https://www.mdpi.com/1999-5903/14/3/78)

**OntoGrapher** — веб-инструмент чешской команды, нативно работает с OWL-онтологиями и SKOS-тезаурусами из репозиториев с RDF4J-API, экспортирует модель в OWL и Turtle-онтологию gUFO; сами модели хранятся сразу в triplestore. [```41```](https://ceur-ws.org/Vol-3115/paper2.pdf)

Protégé — не «рисовалка», но де-факто стандарт: экспорт в RDF(S), OWL, XML Schema, плюс визуализация через плагины VOWL/OntoGraf. [```15```](https://ru.wikipedia.org/wiki/Prot%C3%A9g%C3%A9)[```38```](https://www.mdpi.com/1999-5903/14/3/78)

## Концептуальные/UML-инструменты с трансформацией в OWL

Здесь рисуют «обычные» диаграммы, а формальную семантику даёт конвертер.

| Инструмент | Подход |
|---|---|
| OpenPonk | Платформа с вариантами: OntoUML, сети Петри, конечные автоматы, BORM — c RDF-экспортом |
| Menthor Editor | OntoUML → OWL/RDF (+ проверка моделей через Alloy) |
| OLED | Лёгкий OntoUML-редактор, основа для трансформации в OWL/SWRL |
| UML2OWL, umlTUowl | XMI-модели (Visual Paradigm, Visio, ArgoUML) → OWL 2 DL |

**OpenPonk** — пожалуй, самый близкий к вашему запросу проект: метамоделирующая платформа на Pharo, где в одной среде есть варианты для UML-классов, OntoUML, **сетей Петри**, конечных автоматов и BORM ORD; для BORM реализован экспорт моделей в RDF поверх OWL-онтологии метамодели (трёхуровневая схема: онтология → модель → экземпляры процессов в RDF). [```39```](https://www.scitepress.org/publishedPapers/2021/106539/pdf/index.html)[```23```](https://ontouml.org/ontouml/tooling/)

**Экосистема OntoUML**: онтоUML — UML-профиль с онтологической семантикой из UFO, у сообщества есть отдельный портал инструментов (OpenPonk, OLED и др.) с генерацией RDF/OWL; **Menthor Editor** прямо позиционировался как редактор с выгрузкой в OWL/RDF; существует и автоматная трансформация OntoUML → OWL + SWRL. Минус Menthor — проект фактически заморожен. [```23```](https://ontouml.org/ontouml/tooling/)[```46```](https://issemantic.net/rdf-visualizer)[```21```](https://www.academia.edu/22331916/An_Automated_Transformation_from_OntoUML_to_OWL_and_SWRL)

**UML → OWL конвертеры**: UML2OWL принимает XMI из Visual Paradigm, MS Visio и ArgoUML; тулзовина umlTUowl из Венского техуниверситета появилась ровно потому, что существующие конвертеры ломались на XMI разных версий Visual Paradigm — учитывайте это, если пойдёте через XMI: версии XMI у одного и того же вендора несовместимы между собой. [```16```](https://sourceforge.net/projects/uml2owl/)[```19```](https://qse.ifs.tuwien.ac.at/publication/IFS-CDL-14-42.pdf)

Из «универсальных рисовалок» с прямой поддержкой RDF известен один приличный проект — **DrawRDF**, расширение draw.io для экспорта диаграмм в RDF-графы (сделано в рамках проекта по графовому архивному описанию). Визио же остаётся на пути «свой макрос/XSLT», как мы обсуждали в контексте SemanticBPM. [```6```](https://github.com/gbad-project/drawio)

## Сети Петри: формальная семантика «в ядре», RDF — через онтологию

Здесь ситуация зеркальная: у самих сетей семантика формальна по определению, а обмен идёт через XML-стандарт PNML (ISO/IEC 15909), у которого формальной семантики как формата нет — эту роль играют онтологии.

- **PNML** — стандарт обмена между Petri-инструментами; его поддерживают ePNK, PNML Framework, Wolfgang и другие. **WoPeD** рисует workflow-nets (расширение сетей Петри для процессов) и экспортирует в PNML. [```25```](https://www.pnml.org/tools.php)[```29```](https://sourceforge.net/projects/woped/files/woped/3.6.0/)
- **Petri net ontology** — онтология сетей Петри, описанная в UML и реализованная в RDF/OWL через Protégé; инструмент **P3** конвертирует PNML ↔ RDF XSLT-преобразованиями и валидирует модели против онтологии. Есть и онтология высокоуровневых сетей (HLPN), совместимая с PNML и реализованная в OWL и F-Logic. [```27```](http://elib.mi.sanu.ac.rs/files/journals/csis/2/010205.pdf)[```26```](https://www.academia.edu/85957984/PNML_Framework_An_Extendable_Reference_Implementation_of_the_Petri_Net_Markup_Language)
- **PN2OWL** — прототип автоматического построения OWL-онтологий из PNML-моделей с доказанной корректностью трансформации. [```33```](https://www.igi-global.com/article/automatic-construction-of-owl-ontologies-from-petri-nets/217011)
- В обратную сторону тоже есть работа: алгоритм трансформации RDF-моделей онтологии в цветные сети Петри (CPN) — классы и свойства маппятся на позиции, утверждения на переходы фишек. [```4```](https://www.researchgate.net/publication/264097069_An_Algorithm_to_Transform_RDF_Models_into_Colored_Petri_Nets)
- Свежий пример живого пайплайна — FOI-O: BPMN- и PNML-артефакты плюс экспорт в RDF и SHACL для семантической валидации. [```24```](https://arxiv.org/pdf/2607.02947)

## Практический вывод для вашего triplestore

- Если нужна максимальная формальность «по построению» — **Eddy/Graphol** или **OWLGrEd**: диаграмма и есть OWL 2, ничего не теряется.
- Если нужен компромисс «знакомый UML → семантика» — **OpenPonk / OntoUML-стек**; бонусом там же сети Петри и автоматы в одной платформе.
- Если хотите остаться в draw.io — **DrawRDF**, но готовьтесь к самописному маппингу стенсилов на онтологию.
- Для сетей Петри рабочая связка: рисуете в WoPeD/ePNK → PNML → XSLT в RDF по Petri net ontology → triplestore; а если задача обратная (онтология → исполняемая модель), есть готовый алгоритм RDF → CPN.

Сказать честно, у этой группы инструментов общая беда — большинство активных проектов старше пяти лет и живут на «жизненной поддержке» сообществ. Единственные живые и развиваемые сейчас — OpenPonk и чешский стек (OntoGrapher, KBSS-конвертеры), так что если выбираете под долгосрочный пайплайн, я бы смотрела в их сторону. Разобрать какой-то из путей подробнее — например, как Looks связка WoPeD → PNML → RDF легла бы в ваш существующий triplestore-процесс?

---

## 2.1
https://alice.yandex.ru/chat/01a2840e-3a13-4000-803a-e548f8153d59  
Найди системы, которые позволяют рисовать схемы (не графы, как Protege) и имеют репозитарий объектов, при этом или export в RDF или даже встроенную поддержку например SPARQL.  
Т.е. системы сочетающие: редактор схем, репозитарий объектов (excel, flatFile, СУБД) и RDF (иной семантический стандарт).

--- 

Хороший фильтр — «редактор схем + репозитарий объектов + RDF/SPARQL». Пройдусь по поиску, есть ли живые примеры помимо уже упомянутых.
Есть зацепки — теперь уточню детали по кандидатам: Simantics, VUE, CmapTools, TopBraid, русская связка АрхиГраф/Onto.pro, metaphacts.
Почти всё есть; проверю пару спорных мест — судьбу TopBraid Composer и есть ли у VUE экспорт в RDF (или только импонт онтологий).
Таких систем набирается полный «букет», но компоновка триады «рисовалка + репозитарий + семантика» встречается в разных пропорциях. Я разбила их на группы — от полного соответствия вашим требованиям до частичного.

## Каноничная тройка «схемы + репозитарий + RDF» (уже знакомые, но попадают в фильтр)

- **Sparx Enterprise Architect** — репозитарий модели (EAP-файл или СУБД), свободное рисование в десятках нотаций, экспорт OWL/RDF через метамодель ODM. Нет SPARQL, но это самый цельный EA-вариант. [```6```](https://sparxsystems.com/enterprise_architect_user_guide/16.0/modeling_languages/odm_commands.html)
- **ADOxx** — серверный репозитарий моделей + экспериментальный RDF Exporter.
- **OntoGrapher** — веб-редактор, модели сразу живут в RDF4J-репозитории, экспорт OWL/SKOS/Turtle.

## Онтологические платформы: RDF-native хранилище + SPARQL + визуальное моделирование

| Система | Рисование | Репозитарий | Семантика |
|---|---|---|---|
| TopBraid Composer / TopBraid EDG | Графические формы и диаграммы поверх RDF | Собственное RDF-хранилище | SPARQL View, SPIN/SHACL |
| metaphactory | Визуальный редактор + формы (тяготеет к графам) | Подключается к GraphDB, Blazegraph, Neptune и др. | SPARQL, SHACL |
| PoolParty | Дерево таксономии + визуальный граф | Собственный RDF-стек | SPARQL endpoint |

**TopBraid Composer** — исторически самая плотная связка: RDF-хранилище, формы и диаграммы поверх RDF, встроенный SPARQL View как редактор запросов и просмотрщик результатов, плюс SPIN-правила (SPARQL как логика вывода) — ровно то, что вы строите на triplestore. В Maestro-редакции есть автоконвертеры из Excel, XML, email в RDF. Актуальная линейка TopQuadrant — веб-ориентированный TopBraid EDG; Composer живёт как настольный «старший брат» с тихим ритмом обновлений. [```31```](https://franz.com/agraph/support/documentation/6.4.1/TBCplugin.html)[```32```](https://download.topquadrant.com/evn/362doc/adminguide.html)

**metaphactory** — веб-платформа поверх любого triplestore: авторинг онтологий, словарей, датасетов и запросов, валидация, происхождение данных, приложения-дашборды поверх графа. Минус для вас: визуальная часть близка к node-графам, а не к свободным схемам. [```40```](https://metaphacts.com/product)[```43```](https://docs.amazonaws.cn/en_us/neptune/latest/userguide/visualization-metaphacts.html)

**PoolParty** — редактор таксономий/тезаурусов/онтологий с низким порогом входа, хранит всё в RDF с SPARQL-endpoint, умеет извлечение, классификацию и семантический поиск. Рисование — деревья и графы, не произвольные схемы. [```103```](https://www.ovaledge.com/blog/ontology-management-tools)[```106```](https://www.itechguides.com/products/poolparty-semantic-suite/)

## Концепт-карты: самый честный случай «не графы»

**CmapTools + COE (IHMC)** — сильнейший кандидат. CmapTools рисует концепт-карты (прямоугольники-связи-предложения, свободная композиция), а его расширение COE двусторонне переводит RDF и OWL в концепт-карты и обратно — мост между человеческим рисованием и машинным формальным выводом. Экспорт онтологий в OWL, N-Triples, Turtle и XML, плюс сетевые CmapServers как коллективный репозитарий карт. Это буквально ваш запрос, только в нотации концепт-карт. [```23```](https://www.researchgate.net/publication/228998001_FORMALIZING_THE_INFORMAL_A_CONFLUENCE_OF_CONCEPT_MAPPING_AND_THE_SEMANTIC_WEB)[```100```](https://cmapspublic.ihmc.us/rid=1177054394828_558145566_8462/cmc2006-p199.pdf)[```26```](https://spectrum.library.concordia.ca/id/eprint/7377/1/Ghaemi_MASc_S2011.pdf)

**VUE (Tufts)** — рисует концепт-карты и умеет импортировать онтологии RDF-S/OWL: типы объектов и связей берутся из онтологии, так что карта остаётся семантически размеченной. Но экспорта в RDF нет — только собственный XML, изображения и PDF. Полукомплект: семантика на входе, а не на выходе. [```11```](https://github.com/vancegroup-mirrors/visual-understanding-environment/blob/master/VUE2/src/tufts/vue/VueResources.properties)[```116```](https://evolkov.blogspot.com/2011/03/visual-understanding-environment.html)[```150```](https://decidesoftware.com/visual-understanding-environment/)

## Симуляционно-инженерные платформы со семантическим ядром

**Simantics** — открытая платформа для моделирования и симуляции с клиент-серверной архитектурой: внутри семантическая онтологическая база моделей (собственный язык онтологий Layer 0), Eclipse-клиент с 2D-diagram framework для схем процессов. Репозитарий объектов встроен — это его суть. Слабое место — межформатный RDF-обмен: экспорт в RDF/OWL наружу не «из коробки», семантика живёт внутри платформы. [```82```](https://web.archive.org/web/20140207091446/https://www.simantics.org/simantics)[```79```](https://www.marekgayer.com/data/mg/download/publications/gayer10scsc.pdf)[```81```](https://www.ida.liu.se/~petfr27/MODPROD2010talks/Day1/modprod2010-Day1-Hannu-Niemisto-SimanticsSystemSemantics-basedIntegratedModeling.pdf)

## Российские системы: репозитарий + Excel + RDF

**Онтологии Осихрис (Onto.pro / АрхиГраф)** — редактор онтологий Onto.pro, результат используется в системе управления мастер-данными АрхиГраф.MDM и СУЗ, экспорт в RDF/XML. У АрхиГраф.Мир заявлены импорт/экспорт модели через Excel, RDF/XML и nTriples — редкий случай, когда Excel-репозитарий встроен в продукты официально. Под ваш интерес к triplestore выглядит очень уместно. Рядом — **ОНТОЛИС**, адаптируемый визуальный редактор онтологий, тоже российский. [```55```](https://trinidata.ru/files/OntoUserGuide.pdf)[```86```](https://reestr.digital.gov.ru/reestr/308640/)[```56```](https://cyberleninka.ru/article/n/ontolis-adaptiruemyy-vizualnyy-redaktor-ontologiy)

## Вне формата: вики и свежие платформы

- **Semantic MediaWiki + RDFIO** — вики-страницы как репозитарий объектов, экспорт в RDF, а RDFIO добавляет SPARQL-endpoint и импорт произвольных триплетов. Редактора схем нет — это паттерн «репозитарий без рисования», полезен как дополнение. [```57```](https://www.semantic-mediawiki.org/wiki/Help:RDF_export)[```124```](https://www.mediawiki.org/wiki/Extension:RDFIO)
- **Microsoft Fabric Ontology (Preview)** — онтология в Fabric сериализует концепции в RDF, RDFS, OWL, SKOS в Turtle — репозитарий и семантика есть, рисования схем нет. [```3```](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-import-export)
- **Onto4ALL** — бесплатный веб-редактор онтологий с экспортом в OWL и SVG, но без репозитария. [```49```](https://github.com/Piazzi/Onto4ALL)

## Вывод

Если ранжировать по closeness к вашей формуле «рисование схем не-графами + репозитарий + RDF/SPARQL»:

1. **CmapTools + COE** — свободное рисование, двусторонний OWL/RDF, сетевой репозитарий карт; SPARQL нет.
2. **TopBraid Composer** — RDF-родное хранилище, SPARQL, формы и диаграммы, Excel-конвертеры; рисование в основном через формы и графы.
3. **АрхиГраф/Onto.pro** — MDM-репозитарий + Excel + RDF/XML; локальный продукт, рисование в рамках своей метамодели.
4. **Sparx EA** — максимальная свобода схем, но семантику наружу даёт только через ODM.

Замечу честно: идеального совпадения «все три качества в максимум» на рынке нет — инструменты обычно сильны в двух из трёх измерений, а третье добирается конвертером. Если бы я выбирала под ваш triplestore-пайплайн, смотрела бы связку CmapTools/COE (рисование → OWL/Turtle) или TopBraid (RDF-native с SPARQL).

Хотите, разберу детальнее какой-то один — например, как выглядит выгрузка COE в Turtle и ляжет ли она на ваши префиксы и онтологии?

