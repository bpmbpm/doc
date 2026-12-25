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

## 1.1
