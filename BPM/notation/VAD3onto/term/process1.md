## 1
место в SUMO бизнес-процесс и природный процесс.

Сейчас уточню точную иерархию по исходникам SUMO, чтобы не перечислить детям лишнего.
Нашёл полезный источник со страницами понятий SUMO — вытащу точные списки дочерних классов.
Теперь картина сложилась — покажу место обоих видов процессов в SUMO и выпишу классы с родителями и детьми. Сразу оговорка о честности: часть списков я сверила по исходникам (Merge.kif, history-файлы, factguru), часть — по ядру SUMO из своих знаний; состав детей менялся от версии к версии, поэтому для сверточных целей список стоит перепроверить в браузере Sigma по текущему Merge.kif.

## Где сидят оба процесса

Корневая развилка не меняется: `(partition Entity Physical Abstract)`, а внутри Physical — `(partition Physical Object Process)`, то есть весь процессный мир лежит в ветке `Process` ветки `Physical`. Дальше дерево расходится ровно там, где вы спрашиваете: [```55```](http://ontolog.cim3.net/file/resource/ontology/SUMO/merge.txt)

```
Entity
└── Physical  (partition: Object | Process)
    └── Process
        ├── IntentionalProcess  ← БИЗНЕС-ПРОЦЕСС (и его ближайшие классы)
        │   ├── OrganizationalProcess      ← ближайший аналог бизнес-процесса
        │   │   ├── PoliticalProcess
        │   │   ├── Founding ~
        │   │   ├── ManagerialControl ~
        │   │   ├── Hiring ~
        │   │   └── EducationalProcess ~
        │   ├── Communication → LinguisticCommunication → Stating, Requesting, Ordering…
        │   ├── FinancialTransaction → Buying, Selling, Funding, CashTransfer…
        │   ├── SocialInteraction → Contest → ViolentContest → War
        │   ├── IntentionalPsychologicalProcess → Planning, Deciding, Selecting, Learning…
        │   ├── ContentDevelopment → Writing, Interpreting…
        │   ├── Guiding, Keeping, Maintaining → Repairing, Poking, Making, Searching
        │   ├── RecreationOrExercise, Ritual
        │   └── Maneuver ~ («intentional move or play within a Contest»)
        │
        └── NaturalProcess  ← ПРИРОДНЫЙ ПРОЦЕСС
            ├── MechanicalProcess → Friction
            ├── ElectricalProcess
            ├── Resonance → MechanicalResonance, ElectricalResonance
            └── GeologicalProcess ~
```

**Бизнес-процесс.** Класса `BusinessProcess` в ядре SUMO нет — это принципиальная позиция: SUMO даёт `OrganizationalProcess` («An IntentionalProcess that involves an Organization») и слой доменных онтологий (Economy.kif, FinancialOntology.kif), куда «деловые» процессы добавляют как подклассы. Канонический приём виден в примере life-events онтологии: там прямо пишут `(subclass LifeEvent IntentionalProcess)`, а затем `(partition LifeEvent BusinessRelatedLifeEvent CitizensRelatedLifeEvent)`. Ключевая аксиома ветки: у любого `IntentionalProcess` агент — `CognitiveAgent`, и у процесса есть намеренная цель (`hasPurposeForAgent`); у любого `OrganizationalProcess` агент — организация или её член. Заметьте: `NaturalProcess` живёт *рядом*, а не под `IntentionalProcess` — они сиблинги с разными родителями на один уровень выше. [```89```](https://www.ontologyportal.org/doc/Odict.html)[```129```](https://dl.ifip.org/db/conf/kmgov/kmgov2004/BercicV04.pdf)[```103```](https://www.site.uottawa.ca/~tcl/factguru1/sumo/CognitiveAgent.html)[```16```](https://www.site.uottawa.ca/~tcl/factguru1/sumo/PoliticalProcess.html)

**Природный процесс.** Класс `NaturalProcess` существует с ранних версий: в старых файлах он соседствовал с парой `IntentionallyCausedProcess`/`NonintentionalProcess`, определение — «Process that occurs irrespective of the intentions of Humans or Animals». В текущем репозитории он жив и используется: engineering.kif объявляет `(subclass MechanicalProcess NaturalProcess)`, `(subclass ElectricalProcess NaturalProcess)`, `(subclass Resonance NaturalProcess)`, а отображение DBpedia мапит `NaturalEvent` на `sumo:NaturalProcess`. [```48```](https://ontologyportal.org/SUMOhistory/SUMO1.15.txt)[```49```](https://ontologyportal.com/SUMOhistory/SUMO1.16.txt)[```11```](https://github.com/ontologyportal/sumo/blob/master/engineering.kif)[```3```](https://github.com/ontologyportal/sumo/blob/master/mappings/DBpediaMapping.ttl)

## Выписка терминов

Символ `~` — место в иерархии по ядру SUMO, но состав менялся между версиями; без `~` — проверено по исходникам.

| Класс | Родитель | Прямые дети (основные) | Определение |
|---|---|---|---|
| `Process` | `Physical` | IntentionalProcess, NaturalProcess, Motion, InternalChange, BiologicalProcess, WeatherProcess, DualObjectProcess, Damaging, Creation, Destruction, Radiating | «То, что происходит, а не длится»; имеет временные части [```8```](https://www.swi-prolog.org/pack/file_details/logicmoo_base/t/KBs/Merge.kif) |
| `IntentionalProcess` | `Process` | OrganizationalProcess, Communication, FinancialTransaction, SocialInteraction, IntentionalPsychologicalProcess, ContentDevelopment, Guiding, Keeping, Maintaining, Poking, Making, Searching, RecreationOrExercise, Ritual, Maneuver ~ | Процесс с агентом-`CognitiveAgent` и намеренной целью [```103```](https://www.site.uottawa.ca/~tcl/factguru1/sumo/CognitiveAgent.html) |
| `OrganizationalProcess` | `IntentionalProcess` | PoliticalProcess, Founding ~, ManagerialControl ~, Hiring ~, EducationalProcess ~; в основном пополняется доменными онтологиями | «An IntentionalProcess that involves an Organization» [```89```](https://www.ontologyportal.org/doc/Odict.html) |
| `PoliticalProcess` | `OrganizationalProcess` | MilitaryProcess ~ (в текущем ядре) | Орг-процесс, который ведут официально конституированные правительства или который направлен на их смену [```16```](https://www.site.uottawa.ca/~tcl/factguru1/sumo/PoliticalProcess.html) |
| `FinancialTransaction` | `DualObjectProcess` ~ | Buying, Selling, Funding, CashTransfer ~ | Обмен измеримой величиной; `Buying` и `Selling` — родные дети по ядру [```61```](https://ontologyportal.org/SUMOhistory/SUMO1.41.txt) |
| `DualObjectProcess` | `Process` | Transaction, Substituting, Comparing, Attaching, Detaching, Combining, Separating | Процесс, требующий двух различных `patient` [```8```](https://www.swi-prolog.org/pack/file_details/logicmoo_base/t/KBs/Merge.kif) |
| `NaturalProcess` | `Process` | MechanicalProcess, ElectricalProcess, Resonance; далее доменные (геологические и физ.) | Процесс, происходящий «независимо от намерений людей и животных» [```49```](https://ontologyportal.com/SUMOhistory/SUMO1.16.txt)[```11```](https://github.com/ontologyportal/sumo/blob/master/engineering.kif) |
| `BiologicalProcess` | `Process` | PhysiologicProcess ~ → OrganismProcess ~ → Birth, Death, Growth, Reproduction; AutonomicProcess ~ → Breathing, Sleeping, Digesting | Процессы живых организмов; `Birth`/`Death` — под `OrganismProcess` [```126```](https://arxiv.org/pdf/1808.04620v1) |
| `WeatherProcess` | `Process` ~ (в части версий относят к NaturalProcess) | Raining, Snowing, Hurricane, Cloudburst, WinterStorm | Погодные процессы |
| `Communication` | `IntentionalProcess` | LinguisticCommunication (→ Stating, Committing, Informing, Questioning, Ordering, Requesting, Acknowledging, Expressing), DirectCommunication, Disseminating, Demonstrating | «Бизнесовый» координационный слой |
| `SocialInteraction` | `IntentionalProcess` | Contest → ViolentContest → War, Battle | Взаимодействие агентов |
| `IntentionalPsychologicalProcess` | `IntentionalProcess` | Planning, Deciding, Selecting, Judging, Learning, Remembering, Imagining | Ментальные процессы [```105```](https://www.ontologyportal.org/professional/COGSYS_455.pdf) |
| `Attribute` | `Abstract` | RelationalAttribute (→ SocialRole → Position ~), InternalAttribute (→ PhysicalState), NormativeAttribute, SubjectiveAssessmentAttribute, BiologicalAttribute, ShapeAttribute, ColorAttribute | Ветка приписываемых свойств (наша «абстрактная» ветка) |

Важная поправка к нашему словарю: класс **`ProcessAttribute` в ядре SUMO я не нашёл** — в известном мне ядре перечислены `RelationalAttribute`, `InternalAttribute`, `NormativeAttribute` и т. д., но не `ProcessAttribute`. В прошлых ответах я использовал его как класс для состояний и KPI — относитесь к нему как к **вашему собственному доменному классу**, который нужно явно объявить: `(subclass ProcessAttribute Attribute)`. Если хотите опираться на готовое — состояния устройств в SUMO сделаны через `DeviceState` (`DeviceOn`/`DeviceOff`) с предикатами `attribute` и `holdsDuring`, и это тот же паттерн, который вам нужен для «в процессе / завершён». [```114```](https://www.ixa.eus/sites/default/files/dokumentuak/13051/2020.mmw-1.1.pdf)[```118```](https://boballen.info/RBA/PAPERS/ARXIV2020/SemanticModeling.pdf)

## KIF-скетч обоих ответвлений

```
;; одна ветка — намеренная (бизнес)
(instance OrderProcessing OrganizationalProcess)        ;; родитель IntentionalProcess
(instance OrderProcessing CustomBusinessProcess)        ;; ваш доменный подкласс
(subclass CustomBusinessProcess OrganizationalProcess)

;; другая ветка — природная
(instance Erosion42 NaturalProcess)
(instance ResonanceGearFailure MechanicalProcess)      ;; родитель NaturalProcess
```

Практический вывод для вашей классификации: SUMO сама предлагает главный водораздел — **IntentionalProcess vs NaturalProcess** — и для бизнес-процессов правильное место это `OrganizationalProcess` (или ваш подкласс под ним), а не дихотомия «материальное/абстрактное»: она применяется не к процессу, а к его *свойствам*, как мы разобрали в предыдущих шагах.

Если нужно — сверстаю эту иерархию вместе со словарём и классификацией свойств в единый файл-справочник; скажите формат (Word, PDF, Markdown).
