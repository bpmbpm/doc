## link
- https://inria.hal.science/hal-02419195/document
- http://www.semanticweb.org/DILECO/DILECO_ не открывает
## 1
**DILECO OWL** — это онтология (формальная модель предметной области), разработанная в рамках проекта DILECO. Её цель — обеспечить семантическую интероперабельность (взаимозаменяемость данных) в экосистеме инструментов PLM (Product Lifecycle Management) для наземного функционального тестирования самолётов с учётом критериев экодизайна. [```1```](https://inria.hal.science/hal-02419195/document)[```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)

## Как устроена онтология

DILECO OWL построена с опорой на базовую формальную онтологию (BFO — Basic Formal Ontology), которая служит верхней онтологией для этой предметной области. При её создании частично переиспользованы компоненты ещё трёх онтологических моделей: Relation Ontology (RO), Information Artifact Ontology (IAO) и Ontology for Biomedical Investigations (OBI). [```1```](https://inria.hal.science/hal-02419195/document)[```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)

**Основные элементы онтологии:**
* **Классы** — представляют сущности из предметной области (например, активности, входы, выходы).
* **Объектные свойства (Object Properties)** — описывают отношения между экземплярами классов.
* **Свойства данных (Data Properties)** — связывают индивиды с литералами (например, значение параметра).

**Логика, которая задаёт потоки информации**, закодирована с использованием языка SWRL (сочетание OWL и RML). Это позволяет системе не только хранить данные, но и выводить новые факты на основе аксиом. [```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)[```1```](https://inria.hal.science/hal-02419195/document)


[![CS 7810 - Knowledge Representation and Reasoning (for the Semantic Web) - 06 - The Web Ontology Language (OWL)](https://www.w3.org/TR/owl2-overview/OWL2-structure2-800.png)](https://daselab.cs.ksu.edu/sites/default/files/06-owl.pdf)

## Как это работает на практике

Для разработки и работы с онтологией использовались такие инструменты, как редактор Protégé и рассуждающий модуль HermiT. HermiT способен проверять согласованность онтологии, выявлять отношения подкласса (subsumption) и делать другие выводы. [```1```](https://inria.hal.science/hal-02419195/document)[```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)

**Пример вывода:** система может автоматически заключить, что активность A22 имеет конкретный вход [DILECO:000188], который представляет собой информацию iDMU для обработки [DILECO:000055]. При этом структура этой информации (iDMU Information to Process XML Data Structure [DILECO:000810]) эквивалентна другой структуре [DILECO:000601] — это достигается за счёт правил SWRL. [```1```](https://inria.hal.science/hal-02419195/document)[```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)

## Контекст проекта

Проект DILECO финансировался в рамках программы Horizon 2020 (Joint Undertaking under the EU Horizon 2020 Research and Innovation programme, Grant Agreement No. 785367). Его задача — создать инструменты PLM, которые позволят сделать производственную линию более связной, внедрить цифровизацию жизненного цикла наземного тестирования и учесть критерии экодизайна. [```1```](https://inria.hal.science/hal-02419195/document)

Если вам нужно глубже погрузиться в детали (например, посмотреть конкретные SWRL-правила или структуру классов), рекомендую изучить исходные материалы проекта или научные публикации, где описывается эта онтология. [```1```](https://inria.hal.science/hal-02419195/document)[```14```](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria)

## 1.1
Короткий честный ответ: страницы для DILECO OWL на semanticweb.org **нет**. Я проверила поиск и вики semanticweb.org — онтология там не зарегистрирована. В их каталоге [Lists of ontologies - W3C Wiki](https://www.w3.org/wiki/Lists_of_ontologies) вообще упоминается лишь небольшой список известных словарей, и DILECO в него не входит.

Это, в общем, закономерно: semanticweb.org исторически пополнялся энтузиастами, а DILECO OWL — нишевая отраслевая онтология из проекта Horizon 2020 про PLM-тестирование самолётов, она нигде в публичных реестрах онтологий (semanticweb.org, LOV, BioPortal) не числится.

Что можно использовать вместо неё:

- **Оригинальная публикация** (по сути, каноническое описание онтологии): [Semantic Model-Driven PLM Data Interoperability…](https://inria.hal.science/hal-02419195/document) на HAL/Inria.
- **ResearchGate-версия** той же статьи: [researchgate.net](https://www.researchgate.net/publication/335371553_Semantic_Model-Driven_PLM_Data_Interoperability_An_Application_for_Aircraft_Ground_Functional_Testing_with_Eco-Design_Criteria) — там есть и фрагмент онтологии в Protégé.

Если вы сами хотите, чтобы DILECO OWL был доступен как страница в вики semanticweb.org — там можно завести новую страницу как у обычной MediaWiki: `semanticweb.org/wiki/DILECO_OWL` с описанием, префиксом и ссылкой на исходный OWL-файл. Могу помочь набросать текст такой страницы, если это ваш случай.
