## 1 pub-task
### 1
Детально описать и опубликовать МетаМодель VAD одной или нескольких BPM-систем.
### 2
Показать как выгружать из BPM-системы МетаМодель VAD в "родном" (обычной таблицей как в ARIS, см. [ARIS_Method_Reference.pdf](https://github.com/bpmbpm/doc/tree/main/BPM/ARIS/SCHEER/BASE)) несемантическом формате.
### 3 
Выгрузить из BPM-системы МетаМодель VAD в несемантическом (родном) формате и показать как из неё руками собрать онтологию (МетаМодель в семантическом формате), т.е. в формализме DL\LD, например, на языке OWL\RDF, см. [6-tbox](https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_VADO_v1e.md#6-tbox-%D1%84%D0%B0%D0%B9%D0%BB-1-vadottl-%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D0%B0%D1%8F-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D1%8F-%D0%BC%D0%B5%D1%82%D0%B0%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C).  
### 4 
Выгрузка из BPM-системы Онтологии VAD в OWL\RDF, т.е. в семантическом формате (формализме). При наличии в BPM-системе OWL\RDF экспорта онтологии VAD. Точнее любого экспорта типа Exporting to OWL/RDF, например, [sparx](https://sparxsystems.com/enterprise_architect_user_guide/17.0/modeling_languages/exporting__owl_rdf_xml.html). Экспорт как онтологий (МетаМоделй), так и самих моделей в стандарт (тем более семантический) типа OWL/RDF претендует на универсальный механизм для обмена между разными BPM-системами.  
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




 
