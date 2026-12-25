## info
- https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers
  - Инструмент вышел из практики TQM конца 1980-х и восходит к модели процесса Филипа Кросби. Six Sigma, Lean и BPM его унаследовали, но не придумали. 
  - SIPOC — одностраничная таблица из пяти колонок (поставщики, входы, процесс, выходы, клиенты), которая фиксирует границы процесса до начала его улучшения.
  - Клиенты и поставщики бывают внутренними. Их пропуск — одна из двух самых частых ошибок.
  - Справочные материалы относят SIPOC как минимум к программам всеобщего управления качеством (Total Quality Management, TQM) конца 1980-х. Там же указан более ранний источник: SIPOC — упрощённая версия инструмента, который специалист по качеству Филип Кросби (Philip Crosby) называл моделью процесса (Process Model). 

## TQM 
- https://orgdevtools.ru/methods/vseobschee-upravlenie-kachestvom-tqm
  - Корни современного понимания TQM — в послевоенной Японии, куда были приглашены американские эксперты по качеству, прежде всего Уильям Эдвардс Деминг и Джозеф Джуран, чьи идеи легли в основу японского движения за качество. Прямым текстовым предшественником термина считается книга Арманда Фейгенбаума «Всеобщий контроль качества» (Total Quality Control, 1951), впервые предложившая идею качества как задачи всей организации, а не отдельного подразделения контроля.
  - Важный факт о происхождении самого термина TQM: сам термин «Total Quality Management» был введён в оборот Командованием военно-морских авиационных систем США (Naval Air Systems Command) в середине 1980-х годов для описания японского подхода к управлению качеством, применённого к военным закупкам, и лишь к концу 1980-х годов закрепился как общепризнанный термин в языке специалистов по качеству. При этом ни Деминг, ни Джуран, ни Исикава — признанные основоположники философии, лежащей в основе TQM, — сами термин «TQM» не использовали в своих ключевых работах.

## best
- https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers

## 1
SIPOC — это высокоуровневая таблица-карта процесса из пяти колонок: **S**uppliers → **I**nputs → **P**rocess → **O**utputs → **C**ustomers. Инструмент описания процесса «с высоты птичьего полёта»: фиксирует границы, кто что даёт и кто получает результат. По классификации это инструмент *описания и определения границ процесса* (scoping), а не блок-схема и не карта потока — он отвечает «что мы рассматриваем», а не «как это движется». [```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers)[```26```](https://elma365.com/ru/baza-znaniy/sipoc/)

## Классификация

- **По назначению:** инструмент первичного описания/скопирования процесса (Define-фаза), а не измерения или детального моделирования.
- **По формату:** таблица (5 колонок) либо схема со стрелками, соединяющими поставщиков с входами и выходы с клиентами. [```3```](https://weeek.net/ru/blog/sipoc-diagram)
- **По уровню детализации:** 4–7 (у ASQ — 5–7) высокоуровневых шагов в колонке Process, каждый с глагола; подробности уходят в блок-схему. Если шагов больше — масштаб выбран неверно, процесс нужно дробить на подпроцессы (sub-SIPOC). [```19```](https://meetriver.com/templates/sipoc-template)[```23```](https://innovaromorir.com/en/sipoc-diagram-guide-examples-quality-management/)
- **По происхождению:** инструмент школ качества — TQM, Six Sigma, Lean Six Sigma, Kaizen. [```4```](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fslidemodel.com%2Fmake-sipoc-diagram%2F)

## Вариации и расширения

| Вариация | Что добавляет / меняет | Когда применять |
|---|---|---|
| **SIPOC (классический)** | 5 колонок, независимые списки | Обследование существующего процесса, фиксация границ |
| **COPIS** | те же 5 элементов в обратном порядке: Customers → Outputs → Process → Inputs → Suppliers; заполняется «от клиента» | Проектирование нового процесса/продукта, клиентоцентричные проекты, взгляд «снаружи внутрь» — сначала потребности клиента и CTQ, затем процесс, входы и поставщики [```23```](https://innovaromorir.com/en/sipoc-diagram-guide-examples-quality-management/)[```2```](https://www.mindonmap.com/ru/blog/what-is-sipoc-diagram/) |
| **SIPOC-R** | 6-я колонка — Requirements (требования к входам и особенно к выходам); связывает выходы с CTQ из Voice of Customer | Когда нужно зафиксировать ожидания каждого клиента к каждому выходу [```22```](https://whimsical.com/learn/guides/sipoc-diagram)[```25```](https://www.heflo.com/guides/lean-six-sigma/measure/sipoc) |
| **SIPOC+CM** (официальное расширение ASQ) | + Constraints (ограничения: регуляторные, бюджетные, технические, по срокам) и + Measures (метрики: время цикла, уровень сервиса, доля ошибок, OTIF) | Когда надо сразу связать обзор процесса с показателями и ограничениями [```19```](https://meetriver.com/templates/sipoc-template)[```20```](https://scmana.com/799-2/) |
| **SIRPORC** | Requirements вставляются дважды: к входам и к выходам (Supplier–Input–Requirements–Process–Output–Requirements–Customer) | Когда требования существуют и к входам, и к выходам, а требования к входу формулирует именно поставщик [```9```](https://www.cfin.ru/management/iso9000/qm/sipoc.shtml) |
| **IPO** | усечённая форма без S и C (Inputs → Process → Outputs) | Внутренний контур процесса, когда внешний контекст уже определён; SIPOC = IPO + окружение [```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers) |
| **Sub-SIPOC** | каскад детализации: каждый шаг процесса верхнего уровня становится своим SIPOC | Развертывание верхнего уровня в детальные карты; многостраничные описания [```23```](https://innovaromorir.com/en/sipoc-diagram-guide-examples-quality-management/) |

Американское общество качества (ASQ) определяет каждую часть SIPOC на своей диаграмме SIPOC+CM   
Замечания по практике:
- Порядок букв — это названия колонок, а не обязательный порядок заполнения. Рабочий порядок обычно: границы → Process → Outputs/Customers → Inputs/Suppliers; COPIS — это фактически «рекомендуемый порядок заполнения, вынесенный в название». [```8```](https://webask.io/glossary/sipoc)[```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers)
- «Customer» иногда трактуется как Client — на суть не влияет. [```9```](https://www.cfin.ru/management/iso9000/qm/sipoc.shtml)
- Типичная ловушка: один участник бывает одновременно Supplier и Customer (отправил заявку — получил решение) — это две разные роли одного человека, их надо показывать в обеих колонках. [```26```](https://elma365.com/ru/baza-znaniy/sipoc/)

## Где и как используется

- **Six Sigma — DMAIC:** основной ареал. На фазе Define SIPOC строится рядом с Project Charter, чтобы команда согласовала границы до измерений; уточняется на старте Measure, после чего задаёт точки старта/конца детальной as-is карты. [```12```](https://vzlet.media/blog/six-sigma-metodologiya/)[```25```](https://www.heflo.com/guides/lean-six-sigma/measure/sipoc)
- **Six Sigma — DMADV / DFSS (IDOV):** при проектировании новых процессов SIPOC фиксирует требуемые входы и выходы будущего процесса. [```13```](https://dzen.ru/a/ZNn2TwV81mveUiMH)
- **Lean Six Sigma:** SIPOC соседствует с VSM (Value Stream Map); SIPOC даёт структуру, VSM — динамику потока. [```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers)[```12```](https://vzlet.media/blog/six-sigma-metodologiya/)
- **Kaizen и TQM:** используется как «карта для обсуждения» при инициировании улучшений; часто это первый технический шаг формальной инициативы по улучшению или реинжинирингу. [```4```](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fslidemodel.com%2Fmake-sipoc-diagram%2F)[```23```](https://innovaromorir.com/en/sipoc-diagram-guide-examples-quality-management/)
- **ISO 9001:2015 / менеджмент качества:** SIPOC — практичный способ выполнить требования к определению процессов и их входов/выходов, назначить владельцев и критерии. [```21```](https://iso9001-2026.com/article/sipoc-process-boundaries-before-detailed-mapping)
- **BPM / обследование процессов:** в практике BPM CBOK SIPOC — быстрый структурный старт проекта: границы, входы/выходы и потребители фиксируются до ухода в BPMN/EPC. [```29```](https://stormbpmn.com/blog/bpm/vad-sipok-imitaciya-protsessa-rukovodstvo)
- **Анализ вариативности (Six Sigma-практика):** каждый элемент в I и P рассматривается как потенциальный источник вариации выхода; на основе этого строят программу качества поставщиков (Supplier Quality Assurance) по критичным входам и планы управления (control plans). [```7```](https://www.isixsigma.com/sipoc-copis/sipoc-beyond-process-mapping/)
- **Отраслевые методики:** AHRQ публикует SIPOC-инструмент для здравоохранения; в образовании SIPOC применяют как взгляд «снаружи внутрь» при структурировании процессов вуза. [```21```](https://iso9001-2026.com/article/sipoc-process-boundaries-before-detailed-mapping)[```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers)

Чего SIPOC не делает: не показывает ветвления, решения, последовательности и время — при попытке показать ветвление это признак неверного масштаба; для этого после SIPOC строят блок-схему, BPMN, EPC или VSM. [```15```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)[```5```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers)

Учитывая вашу работу с ARIS: SIPOC хорошо ложится на VAD — колонка Process по сути соответствует цепочке функций VAD, а Suppliers/Customers сопоставимы с окружением процесса (события старта, поставщики входов как Technical term/Class у входов функций, получатели выходов). Если хотите, могу построить сопоставление «колонка SIPOC → тип объекта VAD/EPC» в виде таблицы, как мы делали с типами входных данных.

---

## 1.1
разновидности SIPOC класса «как это движется»  
- статический (канонический) \ динамический (табличный, многострочный, где строка - шаг)
- один Процесс - по сути один шаг и название его - заголовок SIPOC
  
---

Да, такие формы существуют — только важно понимать, откуда они берутся. Канонический SIPOC статичен: пять независимых списков, «что есть на границе процесса». Всё, что показывает «как это движется» — последовательность, передачи, время, ветвления, — появляется у него двумя путями: **графические оформления самой SIPOC-схемы** и **карты-продолжения, в которые разворачивается колонка Process**. Собрал их по этим двум линиям.

## Линия 1. Графические формы SIPOC, где появляется движение

| Форма | Что показывает | Что добавляет к таблице |
|---|---|---|
| **SIPOC-диаграмма со стрелками** (блок-схемная форма) | S→I → цепочка шагов P → O→C, стрелки соединяют поставщиков с входами и выходы с клиентами | Направление движения; видно, какой поставщик питает какой вход, какой выход уходит какому клиенту [```1```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)[```29```](https://www.wrike.com/workflow-guide/process-mapping/) |
| **Каскадный (пошаговый) SIPOC** | Каждый из 4–7 шагов получает собственную мини-SIPOC; выход шага 1 = вход шага 2 | Движение «через» процесс: передача результатов между шагами становится явной, без единой стрелочной схемы [```1```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)[```18```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers) |
| **Timeline/zigzag-оформление** | Шаги P вытянуты в ленту времени со стрелками между сегментами | Очередность шагов на презентационном уровне; формат скорее подачи, чем методики [```31```](https://slidebazaar.com/blog/sipoc-examples/) |

Каскадный вариант — самый интересный практически: формально это всё ещё набор SIPOC-таблиц, но за счёт правила «выход одного шага — вход другого» возникает сквозной поток, который потом легко превратить в настоящую карту движения.

## Линия 2. Карты-продолжения: во что разворачивается колонка P

В Six Sigma-практике сложилась стандартная «лестница»: SIPOC → top-down/process map → swimlane → flowchart → VSM. Каждый уровень добавляет свою размерность движения: [```37```](https://www.isixsigma.com/dictionary/process-map/)[```28```](https://isssp.org/simplified-value-stream-mapping/)

| Карта | Размерность «движения» | Связь с SIPOC |
|---|---|---|
| **Top-down process map** (уровни L1–L5, от SIPOC до keystroke-level) | Иерархическая детализация шагов P; 6–12 активностей между стартом и финишем, с drill-down до уровня корневой причины | Старт/финиш и шаги берутся прямо из SIPOC; L1 — это и есть SIPOC [```37```](https://www.isixsigma.com/dictionary/process-map/)[```39```](https://www.benchmarksixsigma.com/forum/topic/35730-process-mapping/) |
| **Swimlane / cross-functional map** (Раммлер–Брейч) | Поток работы **между ролями**: каждая стрелка через «дорожку» — точка передачи (handoff) | SIPOC фиксирует границы, swimlane показывает, как работа течёт между исполнителями внутри этих границ; suppliers/customers могут получить свои дорожки [```23```](https://www.heflo.com/guides/bpm-cbok/process-modeling/swimlane-diagrams)[```37```](https://www.isixsigma.com/dictionary/process-map/) |
| **Flowchart / блок-схема** | Последовательность + ветвления, решения, циклы | SIPOC остаётся линейным; все ветвления выносятся сюда — их появление внутри P считается признаком неверного масштаба [```1```](https://skillbox.ru/media/management/izuchaem-sipoc-odin-iz-glavnykh-instrumentov-dlya-opisaniya-biznesprotsessov/)[```18```](https://orgdevtools.ru/methods/sipoc-suppliers-inputs-process-outputs-customers) |
| **BPMN** | События, шлюзы, пулы, потоки сообщений; маршрут работы во времени | Шаги колонки P переносятся в BPMN один к одному: «verify details → decision → process/reject» превращается в задачи и шлюзы [```33```](https://ba-copilot.com/glossary/sipoc-diagram) |
| **VSM (Value Stream Map)** | Материальный и информационный потоки **с временем**: время цикла, время ожидания, запасы, потери | Развёртывание SIPOC с добавлением process time и wait time (в Lean Ohio — буквально наклейками поверх карты процесса); SIPOC задаёт границы, VSM считает поток внутри них [```28```](https://isssp.org/simplified-value-stream-mapping/)[```24```](https://boardmix.com/articles/sipoc-in-value-stream-mapping/) |

Практический порядок эксплуатации лестницы: сначала SIPOC (согласованные границы), затем top-down или swimlane по шагам P, затем детальная блок-схема только для проблемных шагов, и VSM — если вопрос про потери и время. [```37```](https://www.isixsigma.com/dictionary/process-map/)[```39```](https://www.benchmarksixsigma.com/forum/topic/35730-process-mapping/)

## Как это ложится на ваш ARIS-набор

Здесь соответствие почти прямое, и это стоит зафиксировать явно:

- **P → VAD:** 4–7 шагов колонки Process — это ровно цепочка функций VAD. Старт/финиш процесса из SIPOC становятся начальным и конечным событием диаграммы, входы — объектами у функций, поставщики и клиенты — окружением (оргединицы).
- **Flowchart/BPMN → EPC:** ветвления и решения из блок-схемы в ARIS-мире выражаются через функции + события + правила (операторы XOR/AND) — EPC и есть «движущаяся» форма VAD.
- **Swimlane → EPC/VAD в lanes по оргединицам:** в ARIS ролики (позиции, отделы) привязываются к функциям, и передачи работы видны как переходы между оргединицами соседних функций — это swimlane-семантика в нотации ARIS.
- **VSM → ARIS EPC + метрики:** время цикла и ожидания в EPC добавляются как атрибуты функций; полноценный VSM-анализ в ARIS обычно ведут отдельно, но границы и скелет потока — оттуда же, из SIPOC/VAD.

То есть ваша интуиция верна: колонка P — это «свёрнутая» VAD, а весь класс «как это движется» — способы её развёртывания, от простых стрелок между шагами до потоков с временем.

Если хотите, могу сделать практическую демонстрацию: взять один процесс (например, тот же «Заявка → Оплата»), развернуть его SIPOC в каскад пошаговых SIPOC и показать, как тот же поток выглядит в VAD/EPC — в виде таблицы соответствия «шаг P → функция VAD → события EPC».

