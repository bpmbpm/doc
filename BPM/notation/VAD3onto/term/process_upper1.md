## 1
Рассмотри известные upper онтологии и прикладные (прикладные - наиболее релевантные к BPM - business process mgmt), где есть близкий термин "business process".  
Составить список и его ранжируй по наиболее близкому смыслу. К каждому классу указывай родительский (толкование термина + перевод) и все дочерние.  
Также покажи противопоставление в этих онтологиях к термину "природный процесс" (business process vs "природный процесс"), в том числе через взаимоисключение (Disjointness).    

Ниже — ранжированный обзор онтологий, где встречается близкий к BPM термин **business process** («бизнес-процесс»), с сопоставлением с **natural process** («природный процесс»). Наиболее близкую семантику дают **UFO** и **IOF**: бизнес-процесс трактуется как целенаправленная, организационно заданная совокупность действий; в верхнеуровневых онтологиях чаще используется более общий **Process**. [hal](https://hal.science/hal-02537970v1/document)

## Ранжирование по близости к BPM

| Ранг | Онтология / модель | Термин | Насколько близок к BPM | Основание |
|---:|---|---|---|---|
| 1 | **UFO** | `Business Process` | Максимально близок: явно социальный, целенаправленный процесс бизнес-системы |  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| 2 | **IOF** | `Business Process` | Очень близок: деятельность ради организационной цели; связан с планом |  [hal](https://hal.science/hal-02537970v1/document) |
| 3 | **BPM-онтологии / BPMN-подходы** | `Business Process` | Прямо BPM-ориентирован: координируемые действия, входы и выходы |  [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) |
| 4 | **SUMO** | `BusinessProcess` / `Process` | Близок терминологически, но онтологическая спецификация в открытых источниках менее развёрнута |  [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/) |
| 5 | **DOLCE** | `Process` / `Accomplishment` | Средняя близость: даёт философскую основу для действий и событий, но не фиксирует бизнес-цель |  [hal](https://hal.science/hal-04383614/document) |
| 6 | **BFO** | `Process` | Низкая непосредственная близость: универсальная категория, из которой BPM-процессы специализируются |  [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) |
| 7 | **CCO** | `Natural Process` | Не бизнес-процесс, но наиболее явный термин для противопоставления |  [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) |

## 1. UFO: Business Process

**Оригинал определения:**  
> “**business process**: This is a social interaction process that occurs in the context of a business system and serves a purpose of that system.” [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Перевод:**  
> «Бизнес-процесс — это процесс социального взаимодействия, который происходит в контексте бизнес-системы и служит цели этой системы.» [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

- **Родительский класс:** `Social Interaction Process` — «процесс социального взаимодействия», то есть процесс, в котором участвуют социальные агенты и их взаимоотношения/действия.
- **Дочерние классы:** в приведённом источнике для `Business Process` отдельное дерево подклассов не раскрывается; UFO задаёт его как специализацию социального взаимодействия, а не как контейнер конкретных BPM-шагов. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- **Противопоставление природному процессу:** в UFO бизнес-процесс принципиально предполагает **социальных агентов**, контекст бизнес-системы и **цель**. Природный процесс может протекать без намерения, агента и организационной цели; поэтому они не совпадают по существенным условиям.

## 2. IOF: Business Process

**Оригинал определения:**  
> “A business process is a structured set of activities performed to achieve an organizational objective.” [hal](https://hal.science/hal-02537970v1/document)

**Перевод:**  
> «Бизнес-процесс — это структурированная совокупность деятельностей, выполняемых для достижения организационной цели.» [hal](https://hal.science/hal-02537970v1/document)

Также в IOF-материале даётся более онтологизированная формулировка:

> “A Business process is an Accomplishment that realizes a Business Process Plan.” [hal](https://hal.science/hal-02537970v1/document)

**Перевод:**  
> «Бизнес-процесс — это свершение (*accomplishment*), которое реализует план бизнес-процесса.» [hal](https://hal.science/hal-02537970v1/document)

- **Родительский класс:** `Accomplishment` — «свершение»: процесс, направленный на достижение результата или цели.
- **Связанный класс:** `Business Process Plan` — «план бизнес-процесса»: спецификация/проект, который бизнес-процесс реализует.
- **Дочерние классы:** в доступном источнике не приведены; IOF определяет бизнес-процесс через план и организационную цель, а не через фиксированный список подтипов. [hal](https://hal.science/hal-02537970v1/document)
- **Противопоставление природному процессу:** бизнес-процесс здесь **планово обусловлен** и целенаправлен; природный процесс не реализует бизнес-план и не имеет организационной цели. Это делает классы существенно различными, хотя оба могут быть частными случаями более общего `Process`.

## 3. BPM-онтологии: Business Process

В BPM-литературе используется определение, близкое к промышленной практике:

> “A process is thus a specific ordering of work activities across time and space, with a beginning and an end, and clearly defined inputs and outputs.” [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

**Перевод:**  
> «Процесс — это определённый порядок рабочих деятельностей во времени и пространстве, имеющий начало и конец, а также ясно определённые входы и выходы.» [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

И более современная формулировка:

> “A business process [is] a set of activities that are performed in coordination in an organizational and technical environment.” [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

**Перевод:**  
> «Бизнес-процесс — это совокупность деятельностей, выполняемых скоординированно в организационной и технической среде.» [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

- **Родительский класс:** обычно `Process` — «процесс»: упорядоченная во времени совокупность деятельностей/событий.
- **Дочерние классы:** зависят от конкретной BPM-онтологии; типовые специализации — операционный процесс, поддерживающий процесс, процесс управления, автоматизированный процесс и т. п. В цитируемом обзоре такая иерархия не задаётся формально. [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)
- **Противопоставление природному процессу:** BPM-процесс имеет **начало и конец, входы, выходы, координацию и организационную среду**. Природный процесс может не иметь проектного входа/выхода и не быть координируемым набором работ.

## 4. SUMO: Process и BusinessProcess

SUMO относится к числу крупных верхнеуровневых онтологий наряду с BFO, DOLCE, UFO и GFO.  В SUMO базовым является `Process`; специализированные бизнес-процессы обычно моделируются как процессы, связанные с организацией, агентом, целью или транзакцией. [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/)

- **Родительский класс:** `Process` — «процесс»: происходящее во времени изменение или последовательность событий.
- **Дочерние классы:** SUMO содержит многочисленные специализации процессов, но точное дерево для `BusinessProcess` зависит от версии и модуля; в открытых источниках, доступных в этом обзоре, оно не раскрыто.
- **Противопоставление природному процессу:** в SUMO противопоставление обычно проводится не жёстким `disjointWith` между «бизнес» и «природа», а через тип участника, наличие намерения, агента и цели. Например, природное событие может быть процессом, но не быть бизнес-процессом, поскольку не является организационно целенаправленной деятельностью.

## 5. DOLCE: Process / Accomplishment

DOLCE — дескриптивная верхнеуровневая онтология, ориентированная на категории естественного языка, познания и социальных практик.  В DOLCE процессы и события относятся к **пердшурантам** (*perdurants*) — сущностям, разворачивающимся во времени. [hal](https://hal.science/hal-04383614/document)

- **Родительский класс:** `Perdurant` — «пердшурант»: сущность, существующая во времени через последовательные temporal parts, например событие, процесс или деятельность.
- **Дочерние классы:** `Event` — «событие», `Process` — «процесс», `Accomplishment` — «свершение/достижение».
- **Business process:** самостоятельного канонического класса `Business Process` в базовой DOLCE нет; бизнес-процесс обычно моделируют как `Accomplishment` или `Process` с дополнительными организационными ролями, агентами и целями. [arxiv](https://arxiv.org/html/2306.17514)
- **Противопоставление природному процессу:** DOLCE не вводит универсального бинарного деления «бизнес vs природа». Однако `Accomplishment` предполагает целенаправленность или достижение, тогда как природный процесс может быть спонтанным и нецеленаправленным.

## 6. BFO: Process

В BFO `Process` — очень общая категория оккуррента:

> “process — An occurrent that has some temporal proper part and for some time t, has some material entity as participant.” [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)

**Перевод:**  
> «Процесс — оккуррент, имеющий собственную темпоральную часть и в некоторый момент времени *t* имеющий материальную сущность в качестве участника.» [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)

- **Родительский класс:** `Occurrent` — «оккуррент»: сущность, которая происходит, разворачивается или имеет temporal parts; противопоставлена `Continuant` — «континуанту», сущности, сохраняющей идентичность во времени. [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- **Дочерние классы:** BFO сам по себе не содержит `Business Process`; в прикладных онтологиях над `Process` вводят, например, `Act`, `Intentional Act`, `Natural Process`, `Mechanical Process`. [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- **Противопоставление природному процессу:** в BFO `Business Process` и `Natural Process` не являются родными sibling-классами; они могут быть разными специализациями `Process`. Жёсткая дискjointness возможна только в конкретной прикладной онтологии, если она явно аксиоматизирует несовместимость условий, например «имеет организационную цель» и «не имеет агента/намерения».

## 7. CCO: Natural Process

CCO расширяет BFO и вводит `Natural Process` как complementary class к `Act`:

> “The intent behind this definition is to pick out those processes that are clearly always agential … (process and processkind value unintentional) sometimes called ‘natural process’, and (process and processkind value intentional) sometimes called act or intentional process.” [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Перевод:**  
> «Замысел этого определения — выделить процессы, которые заведомо являются агентными … процессы с неинтенциональным значением иногда называют “природным процессом”, а процессы с интенциональным значением — “актом” или “интенциональным процессом”.» [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

В обсуждении CCO также отмечено:

> “A Natural Process [is] a Process that take place in nature spontaneously.” [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)

**Перевод:**  
> «Природный процесс — это процесс, который происходит в природе спонтанно.» [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)

- **Родительский класс:** `Process` (BFO) — «процесс».
- **Дочерние классы / примеры:** в обсуждении CCO упоминаются `Birth` — «рождение», `Death` — «смерть», а также электрические, механические процессы и резонанс. [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)
- **Противопоставление бизнес-процессу:** CCO противопоставляет `Natural Process` не бизнес-процессу напрямую, а **`Act` / интенциональному процессу**. Бизнес-процесс попадает на сторону агента, намерения и организационной цели; природный процесс — на сторону спонтанности и отсутствия необходимой агентной интенции. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

## Disjointness: бизнес vs природа

Формальное взаимоисключение зависит от онтологии:

| Онтология | Есть ли явный `BusinessProcess disjointWith NaturalProcess`? | Как выражается противопоставление |
|---|---|---|
| **UFO** | Нет в приведённых источниках | Через сущностные условия: бизнес-процесс требует социального взаимодействия, бизнес-системы и цели.  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| **IOF** | Нет в приведённом источнике | Через `Business Process Plan` и организационную цель; природный процесс не реализует такой план.  [hal](https://hal.science/hal-02537970v1/document) |
| **BPM-онтологии** | Обычно нет | Через входы, выходы, координацию, организационную/техническую среду.  [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) |
| **BFO** | Нет | `Business Process` и `Natural Process` могут быть независимыми специализациями `Process`; disjointness задаётся прикладной онтологией.  [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) |
| **CCO** | Косвенно | `Natural Process` противопоставлен `Act`/интенциональному процессу, а не бизнес-процессу как таковому.  [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) |

Практически корректная формализация в BFO-подобной среде могла бы быть такой:

```text
BusinessProcess ⊑ Process
NaturalProcess ⊑ Process
BusinessProcess ⊓ NaturalProcess ⊑ ⊥
```

Но это допущение требует осторожности: например, человек может **намеренно** запустить таяние льда, и CCO прямо отмечает, что такой процесс всё равно может считаться природным в предполагаемом смысле термина. Поэтому более точная аксиоматизация — не «бизнес-процесс не природный», а «бизнес-процесс является интенциональным, организационно целенаправленным процессом», а `NaturalProcess` определяется через отсутствие обязательной агентной интенции. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

## Источники

- [UFO и бизнес-моделирование — Guizzardi](https://www.inf.ufes.br/~gguizzardi/book.pdf) [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- [IOF: Characterizing IOF Terms with DOLCE and UFO](https://hal.science/hal-02537970v1/document) [hal](https://hal.science/hal-02537970v1/document)
- [Business process languages: an ontology-based perspective](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)
- [CCO: Natural Process, discussion #398](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)
- [FOMI 2024: BFO-based definitions, process и natural processes](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- [DOLCE: descriptive ontology](https://hal.science/hal-04383614/document) [hal](https://hal.science/hal-04383614/document)
- [Behaviouristic approach to processes and DOLCE perdurants](https://arxiv.org/html/2306.17514) [arxiv](https://arxiv.org/html/2306.17514)
- [Обзор верхнеуровневых онтологий: SUMO, BFO, DOLCE, UFO, GFO](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/) [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/)
- [ICBO 2022: BFO, DOLCE, SUMO, UFO и natural process](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf) [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)
