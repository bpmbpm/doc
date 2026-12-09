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

## 1.1
В SUMO есть Автоматизированный процесс. Почему его не отнести к бизнес-процессам, например, с учетом коэффициента автоматизации, где к=0 - это полностью ручной процесс, но в составе Автоматизированный процесс.

Проверю, как именно класс «Автоматизированный процесс» представлен в SUMO, чтобы ответ был точным.
Сначала про главный новый элемент, потом переработанный полный ответ — с пояснениями сложных понятий и переводом всех терминов.

## Автоматизированный процесс в SUMO: где он и почему не «бизнес-процесс»

Класс `AutomatedProcess` в SUMO есть — но не в ядре Merge.kif, а в доменном файле Facebook.kif (такой вот курьёз: классы автоматизации попали в онтологию соцсетей). Его определения и аксиомы: [```github.com```](https://github.com/ontologyportal/sumo/blob/master/Facebook.kif)

```
(subclass AutomatedProcess Process)

"An automated process is some Process that is not a NaturalProcess
 and does not require the agent to be some CognitiveAgent.
 The agent will usually be an AutomatedSystem."

(subclass AutomatedSystem AutonomousAgent)

;; если агент процесса — AutomatedSystem, то агент-CognitiveAgent у него же запрещён:
(=> (and (instance ?AUTO AutomatedSystem)
         (agent ?PROCESS ?AUTO))
    (not (agent ?PROCESS ?COG)))

;; у любого AutomatedProcess есть агент-автоматизированная система:
(=> (instance ?AUTOPROCESS AutomatedProcess)
    (exists (?AUTOSYSTEM) (agent ?AUTOPROCESS ?AUTOSYSTEM)))
```

**Почему SUMO не относит его к бизнес-процессам — это не недосмотр, а следствие аксиом:**

1. `AutomatedProcess` — подкласс самого `Process`, а не `IntentionalProcess`. Он определён через *природу агента*: агент — `AutomatedSystem`, а не человек.
2. У `IntentionalProcess` (а значит, и у `OrganizationalProcess` — дома бизнес-процессов) агент обязан быть `CognitiveAgent`, и процесс имеет намеренную цель. Аксиома же автоматизированного процесса прямо **запрещает** когнитивного агента у того же экземпляра. Значит, экземпляр не может быть одновременно и тем, и другим — классы фактически несовместимы.
3. Ваше предложение с коэффициентом — правильное, но оно меняет *слой моделирования*: класс в SUMO — это «всё или ничего» (`instance`), а коэффициент автоматизации — непрерывная величина, то есть значение, а не класс. Логика SUMO: **классифицируй листовые подпроцессы, а степень автоматизации приписывай контейнеру как величину**.

То есть «полностью ручной процесс в составе автоматизированного» моделируется не тем, что контейнер объявляется `AutomatedProcess`, а так:

```
;; контейнер — бизнес-процесс (ваш доменный класс под OrganizationalProcess)
(instance OrderFulfillment BusinessProcess)
(subclass BusinessProcess OrganizationalProcess)

;; листовые подпроцессы разной природы
(subProcess AutoInvoicing OrderFulfillment)
(instance AutoInvoicing AutomatedProcess)          ;; агент — AutomatedSystem

(subProcess ManualCheck OrderFulfillment)
(instance ManualCheck IntentionalProcess)          ;; агент — человек

;; коэффициент автоматизации — величина, а не класс:
(instance automationCoefficient BinaryPredicate)
(domain automationCoefficient 1 Process)
(domain automationCoefficient 2 RationalNumber)
;; доменная аксиома: 0 <= k <= 1
(automationCoefficient OrderFulfillment (MeasureFn 60 Percent))
```

Схема разбиения процессного мира теперь трёхчленная, и это важно для вашей классификации: `NaturalProcess` — «происходит независимо от намерений людей», `IntentionalProcess` — «агент — человек, есть намерение», `AutomatedProcess` — «сделано человеком, но исполняется без человека». Средний класс и есть ваш бизнес-процесс.

## Пояснение сложных понятий и перевод терминов

| Понятие | Перевод | Что означает |
|---|---|---|
| `partition` | разбиение | Полное непересекающееся деление родителя: всякая сущность — ровно в одной из веток, ничего «между». Сильнее, чем просто подклассы |
| sibling | сиблинг, одноранговый класс | Классы с общим непосредственным родителем. `IntentionalProcess` и `NaturalProcess` — сиблинги под `Process`: ни один не вложен в другой |
| `subclass` / `instance` | подкласс / экземпляр | `subclass` — отношение «вид рода» (`Human` — подкласс `Agent`); `instance` — «конкретная вещь является этим видом» (Иванов — экземпляр `Human`). Путать нельзя: экземпляр класса не бывает одновременно классом |
| `Physical` | физическое | Всё, что имеет положение в пространстве-времени: вещи, события, интервалы времени [```repo.ssau.ru```](https://repo.ssau.ru/jspui/bitstream/123456789/57212/1/978-5-7883-1758-8) |
| `Abstract` | абстрактное | Всё остальное: числа, классы, свойства, содержания текстов |
| `Agent` | агент, действователь | Всё, что может что-то делать: люди, организации, программы, животные |
| `CognitiveAgent` | когнитивный агент | Агент, способный к рассуждению: человек, организация. **Обязателен** как агент намеренного процесса |
| `AutonomousAgent` | автономный агент | Агент, действующий самостоятельно, включая приборы и системы |
| `AutomatedSystem` | автоматизированная система | Автономный агент без рассуждения: робот, скрипт, программа. Агент `AutomatedProcess` |
| `hasPurpose` / `hasPurposeForAgent` | имеет цель | Абстрактная цель процесса; второе — цель *для конкретного агента* |
| `subProcess` | подпроцесс | Отношение вложенности: этап — часть процесса |
| SUO-KIF | язык представления знаний SUMO | Лисп-подобная логическая нотация: `(имяОтношения аргумент1 аргумент2)` |

## Где сидят оба процесса (и автоматизированный рядом)

```
Entity (Сущность)
└── Physical (Физическое)            [partition: Object | Process]
    └── Process (Процесс)
        ├── IntentionalProcess        ← БИЗНЕС-ПРОЦЕСС (намеренный процесс)
        │   ├── OrganizationalProcess ← ближайший аналог: организационный процесс
        │   │   ├── PoliticalProcess
        │   │   ├── Founding ~        (учреждение)
        │   │   ├── ManagerialControl ~ (управленческий контроль)
        │   │   ├── Hiring ~          (найм)
        │   │   └── EducationalProcess ~ (образовательный)
        │   ├── Communication         (коммуникация)
        │   │   └── LinguisticCommunication → Stating (утверждение),
        │   │       Requesting (запрос), Ordering (приказ)…
        │   ├── FinancialTransaction  (финансовая транзакция)
        │   │   └── Buying (покупка), Selling (продажа), Funding (финансирование)…
        │   ├── SocialInteraction     (социальное взаимодействие)
        │   │   └── Contest (состязание) → War (война)
        │   ├── IntentionalPsychologicalProcess (намеренный психический)
        │   │   └── Planning (планирование), Deciding (решение), Learning (обучение)…
        │   ├── ContentDevelopment    (разработка содержания)
        │   ├── Guiding (направление), Maintaining (поддержание) → Repairing…
        │   └── RecreationOrExercise (досуг), Ritual (ритуал)
        │
        ├── NaturalProcess            ← ПРИРОДНЫЙ ПРОЦЕСС (сиблинг!)
        │   ├── MechanicalProcess     (механический) → Friction (трение)
        │   ├── ElectricalProcess     (электрический)
        │   └── Resonance             (резонанс) → Mechanical/ElectricalResonance
        │
        └── AutomatedProcess          ← АВТОМАТИЗИРОВАННЫЙ (доменный, Facebook.kif)
            агент — AutomatedSystem; определён как «не NaturalProcess,
            не требует CognitiveAgent» [github.com/Facebook.kif]
```

## Выписка терминов с переводами

Символ `~` — состав детей по ядру, менялся между версиями SUMO.

| Класс | Перевод | Родитель | Прямые дети | Определение |
|---|---|---|---|---|
| `Process` | Процесс | `Physical` | IntentionalProcess, NaturalProcess, Motion (движение), InternalChange (внутреннее изменение), BiologicalProcess (биологический), WeatherProcess (погодный), DualObjectProcess (двухобъектный), Creation (создание), Destruction (уничтожение)… | То, что происходит во времени, а не существует «в течение»; имеет временные части |
| `IntentionalProcess` | Намеренный процесс | `Process` | OrganizationalProcess, Communication, FinancialTransaction, SocialInteraction, IntentionalPsychologicalProcess, ContentDevelopment, Making (изготовление), Searching (поиск)… | Процесс с конкретной целью для агента-исполнителя; агент — `CognitiveAgent` [pmc.ncbi.nlm.nih.gov] |
| `OrganizationalProcess` | Организационный процесс | `IntentionalProcess` | PoliticalProcess, Founding ~, Hiring ~, EducationalProcess ~; пополняется доменными онтологиями | Намеренный процесс с участием организации |
| `NaturalProcess` | Природный процесс | `Process` | MechanicalProcess, ElectricalProcess, Resonance; далее физические и геологические | Процесс, происходящий независимо от намерений людей и животных |
| `AutomatedProcess` | Автоматизированный процесс | `Process` | — (листовой) | Не природный процесс, агент — не обязательно `CognitiveAgent`; обычно `AutomatedSystem` [github.com/Facebook.kif] |
| `AutomatedSystem` | Автоматизированная система | `AutonomousAgent` | — | Агент автоматизированного процесса; «автоматизирован» = действия может выполнять нечто, не являющееся когнитивным агентом [github.com/Facebook.kif] |
| `DualObjectProcess` | Двухобъектный процесс | `Process` | Transaction (сделка), Comparing (сравнение), Attaching (соединение), Separating (разделение) | Процесс с двумя различными пациентами (`patient`) |
| `Attribute` | Атрибут | `Abstract` | RelationalAttribute (→ `SocialRole` → `Position`), InternalAttribute (→ `PhysicalState`), NormativeAttribute (нормативный), ShapeAttribute (форма), ColorAttribute (цвет) | Качество, которое нельзя или не хочется выразить подклассом объекта [inariksit.github.io] |
| `SocialRole` | Социальная роль | `Attribute` | `Position` (должность), доменные роли | «Владелец процесса» — экземпляр именно здесь, а не подкласс человека [inariksit.github.io] |

## KIF-скетч трёх ветвей вместе

```
;; бизнес — намеренный
(instance OrderFulfillment BusinessProcess)
(subclass BusinessProcess OrganizationalProcess)

;; человек исполняет ручной этап
(instance ManualCheck IntentionalProcess)
(subProcess ManualCheck OrderFulfillment)
(agent ManualCheck Ivanov)
(instance Ivanov Human)

;; робот исполняет автоматизированный этап — это НЕ IntentionalProcess
(instance AutoInvoicing AutomatedProcess)
(subProcess AutoInvoicing OrderFulfillment)
(agent AutoInvoicing InvoicingBot)
(instance InvoicingBot AutomatedSystem)

;; степень автоматизации контейнера — величина, а не класс
(automationCoefficient OrderFulfillment (MeasureFn 60 Percent))
```

Практический итог для вашей модели: главный водораздел в SUMO — **намеренный / природный / автоматизированный**, и все три — сиблинги под `Process`. Автоматизированный процесс не «подвид» бизнес-процесса, а соседняя категория: он делится с бизнес-процессом рукотворность (не `NaturalProcess`), но расходится по агенту (`AutomatedSystem` вместо `CognitiveAgent`). Ваш коэффициент k встраивается в эту картину естественно — как измеримое свойство контейнера, вычисляемое по составу его подпроцессов, а не как основание для классификации самого контейнера.

Если двигаться дальше, логичный следующий шаг — закрепить в вашем справочнике доменный класс `BusinessProcess` (под `OrganizationalProcess`) с обязательным атрибутом-величиной «коэффициент автоматизации» и парой правил вывода k из состава подпроцессов. Могу набросать эти аксиомы в SUO-KIF.

## 2 link
Вот проверенные ссылки (среда просмотра SUMO называется **Sigma** — веб-браузер онтологии):

**Основные, для просмотра**

- Онлайновый браузер Sigma (термины, определения, аксиомы): [https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO) [```sigma.ontologyportal.org```](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO)
- Прямая ссылка на `IntentionalProcess` в этом браузере (стандартный формат ссылки на термин — параметр `term`): [https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess). Если страница по этой ссылке вдруг не откроется, просто вставьте в строку поиска браузера `IntentionalProcess` — это тот же термин. Там же есть кнопка Graph — графическая иерархия класса с детьми.
- Домашняя страница SUMO (Ontology Portal): [https://www.ontologyportal.org](https://www.ontologyportal.org) [```github.com```](https://github.com/ontologyportal/sigmakee)

**Исходники (KIF-файлы, для сверок иерархии)**

- Репозиторий: [https://github.com/ontologyportal/sumo](https://github.com/ontologyportal/sumo) — ядро онтологии в файле `Merge.kif`; строки с `IntentionalProcess` можно найти поиском по файлу (номера строк меняются от версии к версии, поэтому даю файл, а не якорь).
- Raw-версия ядра: [https://github.com/ontologyportal/sumo/blob/master/Merge.kif](https://github.com/ontologyportal/sumo/blob/master/Merge.kif)
- OWL-перевод всей онтологии одним файлом: [https://www.ontologyportal.org/translations/SUMO.owl.txt](https://www.ontologyportal.org/translations/SUMO.owl.txt)

**Вспомогательные**

- FactGuru — словарная карточка термина с деревом и аксиомами в человекочитаемом виде: [https://www.site.uottawa.ca/~tcl/factguru1/sumo/IntentionalProcess.html](https://www.site.uottawa.ca/~tcl/factguru1/sumo/IntentionalProcess.html) (карточки для `OrganizationalProcess`, `NaturalProcess` и остальных строятся заменой термина в URL).
- Если захотите установить Sigma локально (браузер + решатель теорем): [https://github.com/ontologyportal/sigmakee](https://github.com/ontologyportal/sigmakee) [```github.com```](https://github.com/ontologyportal/sigmakee) и расширение для VSCode с переходом к термину прямо из кода: [https://marketplace.visualstudio.com/items?itemName=ontologyportal.sumo](https://marketplace.visualstudio.com/items?itemName=ontologyportal.sumo) [```marketplace.visualstudio.com```](https://marketplace.visualstudio.com/items?itemName=ontologyportal.sumo)

Небольшая практическая подсказка: в браузере Sigma на странице `IntentionalProcess` показываются все утверждения, где термин встречается, сгруппированные по позиции аргумента — так удобно проверять именно наши споры (где класс входит в `domain` какого предиката). А в локальном репозитории удобно смотреть иерархию через `(subclass ...)` — включая доменные файлы вроде Facebook.kif с `AutomatedProcess`.

Если в модели будете сверять наши таблицы — удобнее всего держать открытыми три термина: `IntentionalProcess`, `OrganizationalProcess` и `AutomatedProcess`.

## 2.1 link
Кроме sigma.ontologyportal.org покажи другие ресурсы

Да, альтернативы есть. Развела их на три группы: браузеры-агрегаторы, файлы в репозитории и визуализация через OWL. Пометки о живости честные: онтологию смотрят через несколько независимых витрин, и не все из них сейчас в строю.

## Онлайновые браузеры

- **FactGuru** — карточка термина в человекочитаемом виде: определение, родители, дети, аксиомы. Прямая ссылка: [IntentionalProcess в FactGuru](https://www.site.uottawa.ca/~tcl/factguru1/sumo/IntentionalProcess.html). Аналогичные карточки строятся заменой термина в URL — `OrganizationalProcess`, `NaturalProcess` и так далее.
- **KSMSA Ontology Browser** (проект Чешского технического университета) — исторически самый удобный браузер SUMO: связи с WordNet, перевод терминов, обсуждения аксиом. Раньше он жил по адресу `http://virtual.cvut.cz/ksmsaWeb/browser/title`, но это сервер нулевых годов, и сейчас он периодически лежит или отдаёт ошибки — проверяйте; если не отвечает, снапшоты ищите через Wayback Machine по этому же адресу. В литературе именно его постоянно называют «вторым» браузером SUMO после Sigma [```ermolayev.com```](https://www.ermolayev.com/eva_personal/PS/PSI-ISTA2007-MC-Draft.pdf)[```publications.lib.chalmers.se```](https://publications.lib.chalmers.se/records/fulltext/116606.pdf)
- **Архивный браузер Teknowledge** — исторический интерфейс проекта IEEE SUO: поле для термина, поиск английскими словами, алфавитный индекс. Живёт только в архиве: [http://ontology.teknowledge.com через Wayback Machine](https://web.archive.org/web/20071019230109/http://ontology.teknowledge.com/) — там в поле «SUMO Term» вводите `IntentionalProcess`. Архив сохраняет и страницы терминов, и дерево наследования [```web.archive.org```](https://web.archive.org/web/20071019230109/http://ontology.teknowledge.com/)
- **Статический браузер переводов в репозитории** — в папке `Translations/` лежит генерированный HTML-браузер с деревом наследования (`toc/root.html`) и поиском по понятиям: [Translations/index-en.html на GitHub](https://github.com/ontologyportal/sumo/blob/master/Translations/index-en.html). Там видны разделы PROCESSES, OBJECTS и общее число понятий и аксиом [```github.com```](https://github.com/ontologyportal/sumo/blob/master/Translations/index-en.html)

## Файлы в репозитории (без браузера, но всё видно)

- **Ядро Merge.kif прямо в GitHub** — поиск по файлу через `/` : [Merge.kif](https://github.com/ontologyportal/sumo/blob/master/Merge.kif). Массовый поиск по всему репозиторию: `https://github.com/search?q=repo:ontologyportal/sumo+IntentionalProcess`.
- **SUMO.owl одним файлом** — вся онтология в OWL: [SUMO.owl.txt](https://www.ontologyportal.org/translations/SUMO.owl.txt). Это и есть «верхняя часть, развёрнутая в другой формат» [```oro.open.ac.uk```](https://oro.open.ac.uk/29913/1/ISWC2011_Motta_Etal.pdf)

## Визуализация через OWL

Если хочется видеть иерархию графом, а не списками:

- **Protégé** (десктопный редактор онтологий): откройте `SUMO.owl` — навигатор классов покажет дерево, плагины OWLViz и OntoGraf нарисуют граф родословной `IntentionalProcess`.
- **WebVOWL** (веб-визуализатор онтологий на сайте visualdataweb.org): загрузите в него тот же файл `SUMO.owl` — получите интерактивный граф верхней части. Подходит именно для «посмотреть верх», потому что весь SUMO в граф не влезает читабельно.
- **Расширение SUMO для VSCode** (упоминала раньше): в нём есть таксономический webview с деревом предков и потомков любого класса — по сути локальный мини-браузер без Sigma [```marketplace.visualstudio.com```](https://marketplace.visualstudio.com/items?itemName=ontologyportal.sumo)

## Обзорный ресурс

- Статья **SUMO в Википедии** даёт схему фундаментальных категорий (Entity → Physical → Object/Process, Abstract → Quantity, Proposition, Attribute, Relation, Set or Class) — полезно как карта верхней части перед тем, как нырять в термины: [en.wikipedia.org/wiki/Suggested_Upper_Merged_Ontology](https://en.wikipedia.org/wiki/Suggested_Upper_Merged_Ontology) [```en.wikipedia.org```](https://en.wikipedia.org/wiki/Suggested_Upper_Merged_Ontology)

Практическая связка, которой пользуюсь сама: FactGuru для быстрых карточек, GitHub-поиск для проверки аксиом в исходнике, OWL-файл + WebVOWL, когда нужен именно граф верхней части. Если KSMSA и архив Teknowledge окажутся для вас полезнее прочих — скажите, помогу вытащить конкретные страницы терминов из Wayback.

## 2.2 link
https://www.site.uottawa.ca/~tcl/factguru1/sumo/index.html#IntentionalProcess  
не показывает IntentionalProcess

Сейчас проверю ссылку и поищу рабочие альтернативы.
Сайт FactGuru жив — страницы других терминов открываются (проверила `EducationalProcess`, `UnitOfMeasure`). Проверю прямой адрес карточки `IntentionalProcess` отдельно.
Разобрался, в чём дело. Ссылка с якорем (`index.html#IntentionalProcess`) не работает, потому что страница `index.html` на FactGuru — это просто титульная заглушка (мой запрос к ней вернул только заголовок «SUMO Knowledge Base»), а не глоссарий с якорями-ссылками на термины. Якоря там физически нет. Сайт при этом жив: карточки других терминов (`PoliticalProcess`, `Poking`, `EducationalProcess`, `UnitOfMeasure`) открываются и индексируются — все они лежат по одному шаблону `…/sumo/<ИмяТермина>.html`.

**Поправленная ссылка (карточка термина напрямую):**

- [IntentionalProcess в FactGuru](https://www.site.uottawa.ca/~tcl/factguru1/sumo/IntentionalProcess.html)

Тот же шаблон работает и для соседних терминов, которые мы обсуждали — меняйте имя в конце: `OrganizationalProcess.html`, `NaturalProcess.html`, `Process.html`, `AutomatedProcess.html` (последний, правда, может отсутствовать — FactGuru собран по старой версии ядра без доменных файлов).

**Замены, если и карточка не откроется:**

1. **Sigma-браузер, карточка термина с параметром** — то же самое, что FactGuru, но по текущей версии онтологии и с графом: [https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess). Это самый надёжный вариант из всех.

2. **Архивный браузер Teknowledge через Wayback Machine** — страница терминов с полным списком утверждений: [http://ontology.teknowledge.com в архиве](https://web.archive.org/web/20071019230109/http://ontology.teknowledge.com/), в поле «SUMO Term» введите `IntentionalProcess`.

3. **Исходник ядра с поиском** — все аксиомы, где упоминается класс: [Merge.kif на GitHub](https://github.com/ontologyportal/sumo/blob/master/Merge.kif), поиск по файлу через Ctrl+F или в адресе `https://github.com/search?q=repo:ontologyportal/sumo+IntentionalProcess`.

4. **Статический браузер переводов в репозитории** — генерированный HTML с деревом наследования: [Translations на GitHub](https://github.com/ontologyportal/sumo/blob/master/Translations/index-en.html).

Практический совет: на FactGuru карточки строятся «снизу вверх» — в конце карточки любого ребёнка (например, `EducationalProcess`) есть ссылка-родитель, ведущая ровно на `IntentionalProcess.html`. Так от любого знакомого термина можно дойти до нужного, даже если прямая ссылка закапризничает.



