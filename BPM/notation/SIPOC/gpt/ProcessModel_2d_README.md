# История возникновения Process Model и метамоделей бизнес-процессов

В исследовании необходимо разграничить:

- **Process Model** — модель процесса;
- **Business Process Modeling** — моделирование бизнес-процессов;
- **Метамодель процесса** — обобщённая концептуальная структура, определяющая элементы процесса и отношения между ними.

Задача исследования — установить ранние употребления термина в области деятельности предприятий и рассмотреть концепции устройства бизнес-процесса, а не сопоставлять графические нотации. Работы по лингвистике исключены из предметной области. Различие между предметной метамоделью и метамоделью конкретного языка моделирования рассмотрено в [Adamo et al., 2025, раздел 2.3 — Meta-models in business process modelling](https://doi.org/10.1017/S0269888925000049).

Все иллюстрации ниже — авторские концептуальные реконструкции по указанным источникам, а не факсимиле исторических рисунков. Ссылки на оригинальные рисунки и главы приведены непосредственно после соответствующих тезисов.

## 1. История возникновения термина Process Model

### 1.1. С. Уильямс — 1967 год

Одно из наиболее ранних известных употреблений термина *Business Process Modeling* относится к публикации С. Уильямса (S. Williams):

**Business Process Modeling Improves Administrative Control.** Automation, December 1967, pp. 44–50.

Перевод названия: «Моделирование бизнес-процессов улучшает административное управление».

В книге *The Complete Business Process Handbook* Марк фон Розинг и Кит Свенсон указывают:

> The term business process modeling was coined in the field of systems engineering by S. Williams in his 1967 article.

**Перевод:** Термин «моделирование бизнес-процессов» был введён в области системной инженерии С. Уильямсом в его статье 1967 года.

[The Complete Business Process Handbook — Phase 4: What Is Business Process Management?](https://www.bpmhandbook.com/volume-1/table-of-content/phase-4-what-is-business-process-management/)

Полный текст оригинальной статьи 1967 года не был доступен для проверки. Поэтому нельзя достоверно утверждать, что Уильямс использовал именно словосочетание **Process Model**, и установить, какую метамодель он предлагал.

### 1.2. IBM — 1978 год

Прямое документальное подтверждение использования термина *Process Model* в контексте бизнес-процессов обнаружено в руководстве IBM:

**Business Systems Planning: Information Systems Planning Guide**, October 1978, GE20-0527-2.

- Глава 6 — *Defining Business Processes* («Определение бизнес-процессов»).
- Подраздел — *Generic Process Model* («Обобщённая модель процесса»).
- Страница 32.
- Figure 16 — *Business Process Matrix* («Матрица бизнес-процессов»).

Авторы руководства определяют бизнес-процессы следующим образом:

> Groups of logically related decisions and activities required to manage the resources of the business.

**Перевод:** Группы логически связанных решений и действий, необходимых для управления ресурсами предприятия.

[IBM, Business Systems Planning, Chapter 6 — Defining Business Processes, 1978, p. 24](https://bitsavers.org/pdf/ibm/generalInfo/GE20-0527-2_Information_Systems_Planning_Guide_Oct78.pdf#page=31)

Предложенная IBM обобщённая модель выделяет пять составляющих деятельности предприятия:

| Элемент | Перевод | Назначение |
| --- | --- | --- |
| Requirements | Требования | Определение необходимых продуктов и услуг |
| Supply | Обеспечение | Получение ресурсов и производство |
| Demand | Спрос | Предоставление продуктов и услуг клиентам |
| Management | Управление | Планирование, контроль и измерение |
| Administration | Администрирование | Финансы, персонал и административная деятельность |

![Обобщённая модель процессов IBM](images3/ibm_bsp.png)

*Рисунок 1 — Условное представление компонентов модели IBM. [Generic Process Model, Figure 16: Business Process Matrix, p. 32](https://bitsavers.org/pdf/ibm/generalInfo/GE20-0527-2_Information_Systems_Planning_Guide_Oct78.pdf#page=39).*

Существует более ранняя редакция руководства IBM от августа 1975 года. Однако наличие в ней подраздела *Generic Process Model* не подтверждено. [Business Systems Planning: Information Systems Planning Guide, 1975](https://books.google.com/books/about/Business_Systems_Planning.html?id=DkqC0gEACAAJ).

Таким образом, **1978 год — наиболее раннее обнаруженное и проверенное в рамках данного поиска употребление термина Process Model в документе, непосредственно посвящённом определению бизнес-процессов.** Это не доказательство абсолютного первенства.

### 1.3. Васант Дхар — 1991 год

В декабре 1991 года Васант Дхар (Vasant Dhar) опубликовал исследование:

> A Value-Chain Based Process Model for Supporting Business Process Reengineering.

**Перевод:** Модель процесса на основе цепочки создания ценности для поддержки реинжиниринга бизнес-процессов.

Автор непосредственно опирается на концепцию цепочки создания ценности Майкла Портера 1985 года. Это свидетельствует о развитии Process Model как инструмента анализа создаваемой предприятием ценности. [Vasant Dhar, New York University, Working Paper IS-91-42, 1991](https://archive.nyu.edu/jspui/bitstream/2451/14399/1/IS-91-42.pdf).

---

## 2. История возникновения метамодели процесса

### 2.1. Норберт Винер — кибернетическая модель

1948 год — публикация книги Норберта Винера (Norbert Wiener) *Cybernetics: Or Control and Communication in the Animal and the Machine* («Кибернетика, или управление и связь в животном и машине»).

Кибернетический подход позволяет рассматривать объект как систему, которая получает входные воздействия, преобразует их, формирует выход и может управляться посредством обратной связи.

![Кибернетическая модель](images3/wiener.png)

*Рисунок 2 — Обобщённая кибернетическая модель.*

В научной статье, опубликованной в журнале *Business: Theory and Practice* в 2015 году, происхождение моделей процесса связывается с работами Винера:

> The first diagram (Fig. 2) of the process is the “black box” model which has input and output.

**Перевод:** Первой схемой процесса является модель «чёрного ящика», имеющая вход и выход.

[Business: Theory and Practice, 2015, p. 247 — Fig. 2. Process model by the Wiener-Adler](https://btp.press.vgtu.lt/article/14453/download/pdf/#page=5)

Это одна из версий происхождения концептуальной модели процесса. Приведённый в статье рисунок опубликован в 2015 году и не является проверенной оригинальной схемой Винера.

### 2.2. Уильям Эдвардс Деминг — 1950 год: первое представление и публикации

**Production Viewed as a System** — «Производство, рассматриваемое как система». Для датировки необходимо отличать первое публичное представление от первой доступной публикации рисунка.

Деминг сам сообщает в подписи к рисунку:

> This chart was first used in August 1950 at a conference with top management at the Hotel de Yama on Mount Hakone in Japan.

**Перевод:** Эта схема впервые была использована в августе 1950 года на конференции высшего руководства в отеле de Yama на горе Хаконэ в Японии.

[Deming, Out of the Crisis, глава 1 — Chain Reaction: Quality, Productivity, Lower Costs, Capture the Market, p. 3, Fig. 1 — Production viewed as a system](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-).

![Производство рассматриваемое как система](images3/deming.png)

*Рисунок 3 — Реконструкция основных элементов модели Деминга. [Оригинальная модель в редакции Института Деминга — The New Economics, 3rd ed., p. 39](https://deming.org/wp-content/uploads/2020/06/2019DemingGift-ProductionViewedasaSystempdf.pdf).*

#### Где схема появилась в печати?

| Дата | Издание или событие | Что именно установлено |
| --- | --- | --- |
| 1950, июль | Курс JUSE, Elementary Principles of the Statistical Control of Quality | Лекции состоялись; они были изданы. Наличие именно этой схемы в первой редакции не проверено. [Хронология Института Деминга](https://deming.org/timeline/) |
| 1950, август | Конференция в Хаконэ | Первое использование схемы прямо датировано автором. [Out of the Crisis, Fig. 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-) |
| 1950 / 1952 | Elementary Principles of the Statistical Control of Quality: A Series of Lectures, JUSE, Tokyo | Издание лекций библиографически установлено, полное содержание первого выпуска недоступно. [Каталог японских библиотек, издание 1952](https://ci.nii.ac.jp/ncid/BA18542652), [WorldCat](https://search.worldcat.org/fr/title/elementary-principles-of-the-statistical-control-of-quality-a-series-of-lectures/oclc/2518026) |
| **1982** | **Quality, Productivity, and Competitive Position**, MIT Center for Advanced Engineering Study, p. 4 | Наиболее ранняя обнаруженная ссылка именно на опубликованную схему Деминга: вторичный академический источник воспроизводит её с указанием издания и страницы. [Каталог книги 1982](https://books.google.com/books/about/Quality_Productivity_and_Competitive_Pos.html?id=XLXbAAAAMAAJ), [диссертация, Figure 4 — Manufacturing production viewed as a system of interdependent processes, примечание: Deming, 1982, p. 4](https://digital.library.unt.edu/ark:/67531/metadc5571/m2/1/high_res_d/dissertation.pdf#page=35) |
| **1986** | **Out of the Crisis**, MIT, глава 1, p. 3, Fig. 1 | Доступна авторская подпись к рисунку. Это расширенное издание книги, начатой в 1982. [Текст главы 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-), [переиздание MIT Press, 2000](https://mitpress.mit.edu/9780262541152/out-of-the-crisis/) |
| 1993 / 2018 | The New Economics for Industry, Government, Education; 3rd edition, p. 39 | Повторная публикация модели; доступен рисунок издательской версии, предоставленный Институтом Деминга. [Production Viewed as a System](https://deming.org/wp-content/uploads/2020/06/2019DemingGift-ProductionViewedasaSystempdf.pdf) |

Таким образом, **1950 — год первого представления схемы; 1982 — наиболее ранняя обнаруженная библиографически подтверждённая публикация конкретной схемы (по вторичному источнику); 1986 — проверяемое авторское издание с рисунком.** Нельзя без дополнительной проверки называть ни 1950, ни 1982 год абсолютно первой печатной публикацией.

Доступна также переведённая стенограмма выступления Деминга перед японскими предпринимателями 1950 года. Она помогает изучать его идеи того периода, но не доказывает, что в печатной стенограмме была именно августовская схема. [Speech by Dr. Deming to Japanese Business Leaders in 1950, Deming Institute](https://deming.org/speech-by-dr-deming-to-japanese-business-leaders-in-1950/).

#### На каких идеях основана модель?

Предшественник — Уолтер Шухарт (Walter A. Shewhart). В работе *Statistical Method from the Viewpoint of Quality Control* (1939), p. 45, он сопоставляет линейную последовательность Specification → Production → Inspection с повторяющимся циклом, в котором результаты проверки влияют на последующее формирование требований. [Day 9 — The “Old Way” and the “New Way”, воспроизведение рисунка Шухарта, p. 45](https://www.spcpress.com/pdf/12-days/L.%20%20Day%209%2015Feb22.pdf#page=7).

Деминг рассматривает производство как более широкую систему, включающую поставщиков, проверку материалов, изготовление, распределение, потребителей, исследование потребительских требований, проектирование и обратную связь. При этом модель производственной системы и четырёхэтапный цикл улучшения качества — родственные, но разные концепции. [Ron Moen — History of the PDSA Cycle, Deming Institute, Fig. 3](https://deming.org/wp-content/uploads/2020/06/PDSA_History_Ron_Moen.pdf#page=3).

Модель Деминга исторически относится к движению статистического управления качеством и системному управлению организацией, позднее повлиявшему на TQM. Она не была создана внутри Six Sigma или Lean, поскольку эти направления получили соответствующие названия значительно позже. [ASQ — History of TQM](https://asq.org/quality-resources/total-quality-management).

#### Деминг, Toyota и Lean: одна из точек пересечения направлений, а не только TQM

В предыдущей редакции Деминг был показан преимущественно в ветви менеджмента качества. Это было слишком узкое представление. Деминг относится одновременно к развитию статистического управления качеством, системного мышления, непрерывного улучшения, японского TQC и идей, применённых в TPS/Lean. [Deming Institute — Deming and Lean: The Disparities and Similarities](https://deming.org/deming-and-lean-the-disparities-and-similarities/), [Lean Enterprise Institute — Toyota Production System](https://www.lean.org/lexicon-terms/toyota-production-system/).

Однако формулировку «лекции Деминга в 1950 году создали TPS» следует уточнить. У Toyota есть собственные, более ранние корни: jidoka — из разработок автоматических ткацких станков Сакити Тоёды; Just-in-Time — из идей Киитиро Тоёды 1930-х годов; практическое соединение двух принципов в автомобильном производстве осуществлял Тайити Оно. [Toyota — Basic Concept of the Toyota Production System](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html), [LEI — Toyota Production System](https://www.lean.org/lexicon-terms/toyota-production-system/).

![Пересечение Деминга, TQC и TPS](images3/deming_toyota_intersections.png)

*Рисунок — Две исторические линии Toyota и пересечение идей Деминга с TQC и TPS/Lean. Реконструкция по [Toyota — Changes and Innovations (TQM)](https://www.toyota-global.com/company/history_of_toyota/75years/data/company_information/management_and_finances/management/tqm/change.html), [Toyota — Basic Concept of TPS](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) и [Deming Institute — The Birth of Lean](https://deming.org/the-birth-of-lean/).*

| Год | Менеджмент качества в Toyota | Производственная система Toyota |
| --- | --- | --- |
| Начало XX века — 1930-е | — | Jidoka и JIT имеют довоенные корни. [LEI — TPS](https://www.lean.org/lexicon-terms/toyota-production-system/) |
| 1949 — январь 1950 | Исследование SQC началось в 1949, регулярное изучение и контроль обработки деталей — в январе 1950, то есть ещё до летних лекций Деминга. [Toyota — Establishment of quality control system](https://www.toyota-global.com/company/history_of_toyota/75years/text/taking_on_the_automotive_business/chapter2/section7/item6_a.html) | Эксперименты Оно в конце 1940-х — начале 1950-х формируют основу TPS. [Toyota — Basic Concept](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) |
| 1950–1954 | Лекции Деминга в Японии, распространение статистического и системного мышления; в Toyota обучение и передача методов поставщикам в 1953. [CQI — Looking Back, 1950s](https://www.quality.org/system/files/looking_back.pdf#page=5), [Toyota — Establishment of quality control system](https://www.toyota-global.com/company/history_of_toyota/75years/text/taking_on_the_automotive_business/chapter2/section7/item6_a.html) | 1954 — применение пополнения запаса по принципу супермаркета на механических участках. [Toyota — Production System, historical chart](https://www.toyota-global.com/company/history_of_toyota/75years/common/pdf/production_system.pdf#page=1) |
| 1951 | Система предложений работников; официальный архив прямо связывает её с практикой Ford, поэтому не все методы kaizen происходят исключительно от Деминга. [Toyota — Changes and Innovations, 1951](https://www.toyota-global.com/company/history_of_toyota/75years/data/company_information/management_and_finances/management/tqm/change.html) | Улучшение рабочих операций и вовлечение работников — общая область TQC/TPS. [Deming Institute — The Birth of Lean](https://deming.org/the-birth-of-lean/) |
| 1960–1965 | 1961 — TQC по всей Toyota; 1965 — Deming Application Prize. [Toyota — Toyota Awarded the Deming Prize](https://www.toyota-global.com/company/history_of_toyota/75years/text/entering_the_automotive_business/chapter1/section1/item7.html) | 1960 — начало распространения TPS на все заводы; конец 1960-х — на поставщиков. [Toyota — Basic Concept](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) |
| 1977–1978 | Качество, устранение причин дефектов и участие людей входят в практику Toyota. [Toyota — Toyota Awarded the Deming Prize](https://www.toyota-global.com/company/history_of_toyota/75years/text/entering_the_automotive_business/chapter1/section1/item7.html) | Sugimori, Kusunoki, Cho, Uchikawa описывают TPS в статье 1977; Оно издаёт книгу в Японии в мае 1978. [Sugimori et al., 1977, pp. 553–564](https://doi.org/10.1080/00207547708943149), [Ohno — издатель о первом издании](https://www.routledge.com/x/x/p/book/9780915299140) |
| 1988–1990 | Совершенствование системы качества продолжается параллельно Lean. [Toyota — TQM](https://www.toyota-global.com/company/history_of_toyota/75years/data/company_information/management_and_finances/management/tqm/change.html) | 1988 — Krafcik, *Triumph of the Lean Production System*; 1990 — Womack, Jones, Roos, *The Machine That Changed the World*. [Krafcik, 1988](https://www.lean.org/downloads/MITSloan.pdf), [LEI — TPS](https://www.lean.org/lexicon-terms/toyota-production-system/) |

**Прямое объяснение связи качества и процесса в Toyota.** В официальной истории Toyota, раздел *Toyota Awarded the Deming Prize*, приводится высказывание Сёитиро Тоёды о распространении принципа:

> building quality into each process

Перевод: «встраивание качества в каждый процесс». [Toyota — Toyota Awarded the Deming Prize, высказывание Shoichiro Toyoda](https://www.toyota-global.com/company/history_of_toyota/75years/text/entering_the_automotive_business/chapter1/section1/item7.html).

Это подтверждает, что в 1960-х качество уже понималось не только как инспекция результата или формальное существование системы, а как свойство взаимосвязанных производственных действий. В то же время TPS решала задачу организации потока и поставки по потребности. Таким образом, **TQC и TPS — параллельные, взаимодействующие практики одной компании, а не последовательные названия одного учения**. [Toyota — TQC, Deming Prize](https://www.toyota-global.com/company/history_of_toyota/75years/text/entering_the_automotive_business/chapter1/section1/item7.html), [Toyota — Basic Concept of TPS](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html).

Институт Деминга трактует идеи Деминга как глубоко встроенные в управление Toyota, но это ретроспективная интерпретация, не доказательство того, что Деминг изобрёл JIT, kanban или jidoka. [Deming Institute — The Birth of Lean](https://deming.org/the-birth-of-lean/), [Deming Institute — Deming and Lean](https://deming.org/deming-and-lean-the-disparities-and-similarities/).

### 2.3. Людвиг фон Берталанфи — общая теория систем, 1950 год

В 1950 году Людвиг фон Берталанфи (Ludwig von Bertalanffy) опубликовал работу *An Outline of General System Theory* — «Очерк общей теории систем».

Статья заложила теоретические основания системного подхода, в рамках которого системы рассматриваются через их элементы, взаимосвязи и взаимодействие с окружающей средой.

[An Outline of General System Theory, 1950, pp. 134–165](https://doi.org/10.1093/bjps/I.2.134)

Для моделирования бизнес-процессов особенно важна концепция открытой системы, получающей ресурсы из внешней среды, преобразующей их и возвращающей результаты во внешнюю среду. Берталанфи следует рассматривать как автора одного из теоретических оснований модели процесса, но не как установленного автора термина Process Model в бизнесе.

### 2.4. Дэниел Кац и Роберт Кан — 1966 год

В 1966 году Дэниел Кац (Daniel Katz) и Роберт Кан (Robert L. Kahn) опубликовали книгу *The Social Psychology of Organizations* — «Социальная психология организаций».

Авторы применили системный подход непосредственно к организациям и выделили характеристики открытых систем:

- Importation of Energy — получение ресурсов из внешней среды;
- Through-Put — преобразование ресурсов;
- Output — выдача результата во внешнюю среду;
- Systems as Cycles of Events — циклическое повторение деятельности;
- Information Input and Feedback — получение информации и обратная связь.

[Обзор характеристик открытых систем Каца и Кана, 1966](https://files.eric.ed.gov/fulltext/ED242945.pdf#page=50)

![Организация как открытая система](images3/katz_kahn.png)

*Рисунок 4 — Реконструкция модели открытой организации Каца и Кана. [Авторское пояснение Дэниела Каца к книге 1966 года, Citation Classic, 1980](https://garfield.library.upenn.edu/classics1980/A1980JY55100001.pdf).*

Это близкая к современному бизнес-процессу модель, поскольку она описывает не абстрактную физическую систему, а деятельность организации.

### 2.5. Бартоу Ходж — 1970 год

Бартоу Ходж (Bartow Hodge), сотрудник IBM, опубликовал статью *Business Simulation and Modeling* («Имитационное моделирование и моделирование бизнеса») в журнале *Modern Data* в мае 1970 года, начиная со страницы 82.

Ходж непосредственно переносит методы управления техническими процессами на управление предприятием.

> One can visualize a business process as an integral part of a closed information and control system.

**Перевод:** Бизнес-процесс можно представить как неотъемлемую часть замкнутой информационно-управляющей системы.

[Modern Data, May 1970 — Business Simulation and Modeling, Fig. 1](https://archive.decromancer.ca/bitsavers.org/magazines/Modern_Data/Modern_Data_1970_05.pdf#page=84)

![Информационно-управляющая модель Ходжа](images3/hodge.png)

*Рисунок 5 — Обобщённая модель бизнес-процесса как управляемой системы.*

Ходж рассматривает входные ресурсы предприятия, производственное преобразование, выходные продукты, информационные потоки, управляющие воздействия, измерение результатов и обратную связь.

В разделе *Simulation of Management Control Functions* он также рассматривает цели предприятия как задающие воздействия, а результаты деятельности — как измеряемые выходы, на основании которых принимаются корректирующие управленческие решения. [Business Simulation and Modeling — Simulation of Management Control Functions, 1970](https://manuals.plus/m/241a71ad8ea915716c276cea7c6cb6dee621ce5f183d1afc4c9a5b503770904c).

Эта публикация устанавливает прямую связь между кибернетической моделью и моделированием бизнес-процессов.

---

## 3. SADT — Structured Analysis and Design Technique

### 3.1. История создания SADT

SADT — методология структурного анализа и проектирования, первоначально разработанная Дугласом Тейлором Россом (Douglas Taylor Ross) в компании SofTech.

Согласно американскому стандарту FIPS PUB 183, методология была первоначально разработана в **1972 году**:

> The SADT (Structured Analysis and Design Technique) originally developed in 1972 by Douglas T. Ross, of SofTech.

**Перевод:** SADT (методология структурного анализа и проектирования) первоначально была разработана в 1972 году Дугласом Т. Россом из компании SofTech.

[FIPS PUB 183 — Appendix A.1: History](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=47)

| Год | Событие |
| --- | --- |
| 1972 | Первоначальная разработка SADT |
| 1973 | Первое применение Structured Analysis в проекте AFCAM |
| 1977 | Публикация основных научных статей Росса |
| 1981 | Публикация руководства IDEF0 |
| 1985 | Публикация *Applications and Extensions of SADT* |
| 1993 | Стандартизация IDEF0 в FIPS PUB 183 |

[Дуглас Росс — авторская история развития SADT, MIT](https://groups.csail.mit.edu/mac/users/dougross/icpphome/aut2a.htm); [IEEE Computer, Volume 18, April 1985](https://dblp.uni-trier.de/db/journals/computer/computer18.html).

### 3.2. Основные публикации

**Douglas T. Ross, Kenneth E. Schoman — Structured Analysis for Requirements Definition.**

«Структурный анализ для определения требований». IEEE Transactions on Software Engineering, Vol. SE-3, No. 1, pp. 6–15, 1977. [Оригинальная публикация](https://doi.org/10.1109/TSE.1977.229899).

**Douglas T. Ross — Structured Analysis (SA): A Language for Communicating Ideas.**

«Структурный анализ: язык для передачи идей». IEEE Transactions on Software Engineering, Vol. SE-3, No. 1, pp. 16–34, 1977.

В статье Росс непосредственно описывает четыре составляющие функции:

> SA arrows, representing input, output, control, and mechanism, express the relation of each part to the whole.

**Перевод:** Стрелки структурного анализа, представляющие вход, выход, управление и механизм, выражают связь каждой части с целым.

[Structured Analysis (SA): A Language for Communicating Ideas, 1977](https://doi.org/10.1109/TSE.1977.229900)

### 3.3. Метамодель процесса SADT — ICOM

В основе SADT лежит функциональный блок, который представляет преобразование входов в выходы при помощи механизмов и под воздействием управления.

![Функциональный блок SADT ICOM](images3/sadt_icom.png)

*Рисунок 6 — Функциональный блок SADT/IDEF0. [FIPS PUB 183, Appendix A.3.1 — Figure A1: Function Box and Data/Objects Arrows](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=49).*

| Элемент | Обозначение | Содержание |
| --- | --- | --- |
| Input | I | Объекты, подвергающиеся преобразованию |
| Control | C | Правила, условия, ограничения и управляющие воздействия |
| Output | O | Результаты выполнения функции |
| Mechanism | M | Исполнители, оборудование, технологии и другие средства выполнения |
| Function | — | Деятельность, преобразующая входы в выходы |

Сам Росс сформулировал семантику функционального блока следующим образом (строки схемы объединены в предложение):

> Under Control, Input is transformed into Output by the Mechanism.

**Перевод:** Под воздействием управления вход преобразуется в выход при помощи механизма.

[Douglas Ross, MIT — The Structured Analysis Box: Formal Saying](https://groups.csail.mit.edu/mac/users/dougross/icpphome/aut2a.htm)

Это практически полностью соответствует искомой расширенной метамодели процесса.

### 3.4. На основе чего появилась SADT?

Истоки SADT связаны с исследованиями в области автоматизированного производства, структурного анализа систем и функционального моделирования.

Помимо Дугласа Росса, существенный вклад внёс С. Хори (S. Hori), разработавший концепцию моделирования функциональных ячеек — *Cell Modeling Concepts*.

В оригинальном руководстве IDEF0 1981 года указаны:

- D. T. Ross — разработчик первоначальных концепций;
- S. Hori — разработчик концепций моделирования ячеек;
- C. G. Feldmann — основной автор первого справочного руководства SADT;
- D. E. Thornhill — автор первых формализованных учебных материалов SADT.

[Integrated Computer-Aided Manufacturing Architecture, Volume IV — Function Modeling Manual, 1981, список разработчиков; русская редакция, МГТУ им. Н. Э. Баумана](https://e-learning.bmstu.ru/iu6/mod/resource/view.php?id=1670#page=2).

В обзоре Дартмутского колледжа отмечается, что SADT первоначально возникла из исследований Хори в области автоматизированного производства, а окончательный вид получила благодаря Россу и его коллегам. [A Survey of Major Software Design Methodologies — Structured Analysis and Design Technique](https://www.cs.dartmouth.edu/~tjp/cs50/notes/notes17/survey.html).

Структурное сходство SADT с кибернетикой и общей теорией систем само по себе не доказывает прямое заимствование Россом модели у Винера или Берталанфи.

### 3.5. Разграничение SADT, ICOM и IDEF

| Термин | Что это | Дата и источник |
| --- | --- | --- |
| SADT | Методология структурного анализа и проектирования, включая модель функций и данных, дисциплину построения и проверки иерархических моделей | 1972 — разработка; 1977 — научная публикация [Ross, Structured Analysis](https://doi.org/10.1109/TSE.1977.229900); [NIST, Appendix A.1: History](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=47) |
| ICOM | Категории интерфейсов функционального блока: Input, Control, Output, Mechanism. Это структура, а не самостоятельный управленческий метод или семейство стандартов | Четыре типа стрелок описаны в 1977; 1993 — закреплены в IDEF0; 1995 — явная расшифровка ICOM в [DoD Records Management, Reader's Guide to IDEF0 Function Models, p. 55 PDF](https://www.archives.gov/files/era/pdf/rmsc-19951006-dod-rm-function-and-information-models.pdf#page=55) |
| IDEF | Семейство методов определения и моделирования систем, развивавшееся в рамках ICAM и последующих проектов | 1981 — первоначальные IDEF0, IDEF1, IDEF2 [FIPS PUB 183, Introduction and History](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=11) |
| IDEF0 | Метод и формальный язык функционального моделирования с иерархической декомпозицией и интерфейсами ICOM | 1981 — Function Modeling Manual; 1993 — FIPS PUB 183 [описание стандарта](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=5) |
| IDEF1 / IDEF1X | Информационное моделирование / семантическое моделирование данных | 1981 / 1985 [FIPS PUB 183, Introduction and Cross Index](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=11) |
| IDEF2 | Моделирование динамики системы | 1981 — первичное семейство IDEF [Bravoco, Yadav, 1985, Abstract](https://doi.org/10.1016/0166-3615(85)90002-8) |
| IDEF3 | Метод сбора описаний процессов: действия, предшествование, причинность, сценарии и изменения состояний объектов | Исследования 1991–1995; отчёт 1995 [IDEF3 Process Description Capture Method Report, Introduction](https://www.idef.com/wp-content/uploads/2016/02/Idef3_fn.pdf#page=15) |

**ICOM не следует датировать как самостоятельно изобретённую в 1993 году модель.** Четыре семантические категории уже есть у Росса в 1977 году, а сокращение ICOM документально встречается в руководстве DoD 1995 года. Более раннее первое использование сокращения не установлено. [Ross, 1977](https://doi.org/10.1109/TSE.1977.229900), [DoD, Reader's Guide, 1995](https://www.archives.gov/files/era/pdf/rmsc-19951006-dod-rm-function-and-information-models.pdf#page=55).

IDEF0 была разработана на основе SADT в рамках американской программы Integrated Computer-Aided Manufacturing (ICAM). В июне 1981 года опубликовано руководство *Function Modeling Manual (IDEF0)*, на основании которого 21 декабря 1993 года принят федеральный стандарт FIPS PUB 183. [FIPS PUB 183 — Sections 3, 6, 8 and 9](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=5).

Стандарт определяет функциональное моделирование как построение структурного представления функций, деятельности или процессов. На контекстном уровне A-0 устанавливаются границы и интерфейсы; на дочерних уровнях функции декомпозируются. IDEF3, напротив, фиксирует предшествование и сценарии реальных действий, а не просто набор интерфейсов функции. [FIPS 183 — Appendix A.3, Fig. A1](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=49), [IDEF3 Process Description Capture Method](https://www.idef.com/idef3-process-description-capture-method/).

![IDEF0 и IDEF3](images3/idef0_idef3.png)

*Рисунок 7 — Условное сравнение функциональной декомпозиции IDEF0 и описания последовательности в IDEF3; не нормативный образец диаграмм.*

**Была ли SADT отдельным направлением?** Да, в смысле самостоятельной методологии системной инженерии и структурного анализа. Она не является частью Lean, TQM или Six Sigma. Первые применения касались компьютерно-интегрированного производства и анализа сложных систем, а позднее методы стали использоваться для моделирования предприятий и реинжиниринга бизнес-процессов. [Douglas Ross — авторская хронология SADT, MIT](https://groups.csail.mit.edu/mac/users/dougross/icpphome/aut2a.htm), [FIPS 183, §9 Applicability](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=6).

### 3.6. Насколько SADT отвечает понятию Process Model?

**SADT в очень высокой степени соответствует исследуемой концепции метамодели процесса.**

В отличие от простой модели «вход — преобразование — выход», SADT позволяет дополнительно определить, что регулирует преобразование, посредством чего оно выполняется, какие ресурсы используются, какие функции входят в состав процесса и как функции взаимодействуют между собой.

Однако SADT и IDEF0 преимущественно представляют функциональную структуру деятельности, а базовый функциональный блок не определяет точную временную последовательность операций. [NISTIR 5745 — Product Realization Process Modeling: A Study of Requirements, Methods and Research Issues, 1995](https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir5745.pdf).

Поэтому SADT необходимо включить в исследование не просто как предшественника нотаций моделирования, а как одну из фундаментальных концепций устройства бизнес-процесса.

---

## 4. Другие метамодели бизнес-процессов

### 4.1. IPO — Input–Process–Output

![Модель IPO](images3/ipo.png)

*Рисунок 8 — Модель «вход — преобразование — выход».*

Эта модель используется в операционном менеджменте для описания преобразования ресурсов в товары и услуги. В более развитых вариантах выделяется обратная связь, а также различаются преобразуемые ресурсы и средства преобразования. [Open University — Understanding Operations Management, Section 3.1, Figure 1: The Transformation Model](https://www.open.edu/openlearn/mod/oucontent/view.php?id=20293&section=3.1).

### 4.2. SIPOC — границы процесса

SIPOC расширяет базовую модель IPO, добавляя поставщиков и потребителей.

![SIPOC](images3/sipoc.png)

*Рисунок 9 — Структура SIPOC. [ASQ — SIPOC+CM Diagram, Figure 1](https://asq.org/quality-resources/sipoc).*

| Элемент | Значение |
| --- | --- |
| Suppliers | Поставщики |
| Inputs | Входы |
| Process | Процесс |
| Outputs | Выходы |
| Customers | Потребители |

ASQ описывает SIPOC как инструмент сбора сведений обо всех ключевых компонентах процесса; расширение SIPOC+CM добавляет Constraints (ограничения) и Measures (показатели). [ASQ — SIPOC+CM Diagram](https://asq.org/quality-resources/sipoc).

Происхождение SIPOC, в частности гипотеза о Кросби, подробно исследуется в разделе 5. SIPOC применялся в менеджменте качества, а позднее стал инструментом Six Sigma и Lean. В Six Sigma он помогает определить границы проекта, участников, входы и результаты на фазе Define DMAIC. [ASQ — Developing SIPOC Diagrams](https://asq.org/quality-resources/articles/developing-sipoc-diagrams?id=6d0b7d9b494c40efbe3319afaa909d6d).

### 4.3. Модель процесса с ориентацией на ценность — Хаммер и Чампи, 1993 год

Майкл Хаммер (Michael Hammer) и Джеймс Чампи (James Champy) в книге *Reengineering the Corporation* рассматривают бизнес-процесс как деятельность, преобразующую входы в результат, представляющий ценность для потребителя.

> A collection of activities that takes one or more kinds of input and creates an output that is of value to the customer.

**Перевод:** Совокупность действий, которая принимает один или несколько видов входов и создаёт выход, представляющий ценность для потребителя.

[Определение Hammer and Champy, 1993, в исследовании IBM Research RC23986](https://dominoweb.draco.res.ibm.com/reports/rc23986.pdf#page=4)

![Модель Хаммера и Чампи](images3/hammer.png)

*Рисунок 10 — Процесс, ориентированный на ценность.*

Главное отличие от IPO заключается в том, что результат должен обладать ценностью для потребителя.

### 4.4. Модель процесса Томаса Давенпорта — 1993 год

Томас Давенпорт (Thomas H. Davenport) в книге *Process Innovation: Reengineering Work through Information Technology* добавляет к модели процесса временные и пространственные границы, внутреннюю структуру действий и ориентацию на результат.

> A specific ordering of work activities across time and place, with a beginning, an end, and also with clearly identified inputs and outputs.

**Перевод:** Определённое упорядочение рабочих действий во времени и пространстве, имеющее начало, конец, а также чётко определённые входы и выходы.

[Davenport, Process Innovation, 1993, p. 21 — цитируется в исследовании Process Patterns and Models](https://link.springer.com/article/10.1007/s10796-017-9822-7)

![Модель Давенпорта](images3/davenport.png)

*Рисунок 11 — Структура процесса с внутренними действиями и границами. [Раздел A Process Model — Figure 1: A Process Model, p. 13](https://wiredspace.wits.ac.za/server/api/core/bitstreams/0cae6fa2-6982-4df8-9182-bbf05270f96b/content#page=22).*

### 4.5. Метамодель Эрикссона — Пенкера, 2000 год

Ханс-Эрик Эрикссон (Hans-Erik Eriksson) и Магнус Пенкер (Magnus Penker) в книге *Business Modeling with UML: Business Patterns at Work* предлагают расширенную структуру бизнес-процесса.

![Модель Эрикссона Пенкера](images3/eriksson_penker.png)

*Рисунок 12 — Обобщённый паттерн процесса Эрикссона — Пенкера.*

В ней выделяются процесс, входы, выходы, цель, ресурсы, управление и события. В отличие от SADT, данная модель уделяет отдельное внимание цели, которую должен достигать бизнес-процесс.

[Eriksson-Penker Business Modeling Profile — Process Models](https://fitnesse.sparxsystems.org/resources/tutorials/uml/business-process-model.html).

[Figure 3-1 — Generic Process Activity Diagram (From Eriksson and Penker, 2000), p. 28](https://citeseerx.ist.psu.edu/document?doi=41a229050c527604f3f0b544ccf728f84256ac75&repid=rep1&type=pdf#page=42).

### 4.6. Work System Framework — Стивен Альтер

Стивен Альтер (Steven Alter) предлагает рассматривать процессы внутри более широкой рабочей системы организации.

![Work System Framework](images3/work_system.png)

*Рисунок 13 — Реконструкция основных элементов Work System Framework.*

Модель содержит девять элементов: потребители, продукты и услуги, процессы и действия, участники, информация, технологии, внешняя среда, стратегия и инфраструктура.

Особенность этого подхода заключается в описании процесса в контексте организационной, информационной и технологической среды предприятия. [Steven Alter — The Work System Framework, Figure 1, Table 1](https://www.jite.org/documents/Vol11/JITEv11IIP_Articles.pdf#page=4).

### 4.7. ISO: история модели процесса с 1987 по 2015 год

Модель процесса существовала в стандартах ISO задолго до 2015 года. Важно разделять модель жизненного цикла качества, модель отдельного процесса и модель всей системы менеджмента качества (СМК).

#### 1987 — ISO 9004:1987, Quality Loop

Первое семейство стандартов ISO 9000 появилось в 1987 году. Стандарт ISO 9004:1987 *Quality management and quality system elements — Guidelines* содержит раздел 5 *Quality system principles* и рисунок **Figure — Quality loop** («Петля качества»). [Карточка ISO 9004:1987](https://www.iso.org/standard/16540.html), [ISO 9004:1987, §5.1, Figure — Quality loop](https://cdn.standards.iteh.ai/samples/16540/37c14e5befed48bfac6facbbcb9c53ed/ISO-9004-1987.pdf#page=7).

В стандарте петля качества сопоставляется со спиралью качества. Она охватывает маркетинг, проектирование, закупки, планирование процессов, изготовление, проверки и испытания, упаковку, хранение, сбыт, эксплуатацию, обслуживание и утилизацию.

![Петля качества 1987](images3/iso1987_quality_loop.png)

*Рисунок 14 — Укрупнённая реконструкция Quality Loop (не все исходные 11 стадий показаны отдельно).*

Это модель жизненного цикла продукции и функций качества, а не ещё абстрактный блок отдельного процесса.

#### 1994 — ISO 9000-1:1994: прямая публикация Process Model

Стандарт *Quality management and quality assurance standards — Part 1: Guidelines for selection and use* является особенно важным источником. [Карточка ISO 9000-1:1994](https://www.iso.org/standard/16530.html?browse=tc).

В **§4.6 Concept of a process** («Концепция процесса») указано:

> All work is accomplished by a process.

**Перевод:** Вся работа выполняется посредством процесса.

[ISO 9000-1:1994, §4.6, p. 4](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=10).

На **p. 5, Figure 1 — All work is accomplished by a process** прямо присутствует заголовок **Process model**. Под процессом написано:

> A value-adding transformation involving people and other resources.

**Перевод:** Преобразование, добавляющее ценность, с участием людей и других ресурсов.

![ISO 9000-1:1994 Process Model](images3/iso1994.png)

*Рисунок 15 — Реконструкция модели отдельного процесса в ISO 9000-1:1994. [Figure 1 — All work is accomplished by a process](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11).*

Элементы: входы, преобразование с добавлением ценности, выходы, люди и прочие ресурсы, возможности измерять вход, процесс и выход. В том же документе Figure 2 **Supply chain relationship of processes, with product-related and information-related flow** отражает процессы поставщика, субпоставщика и клиента, двустороннее движение требований и обратной связи. В §4.7 *Network of processes in an organization* предприятие описывается как сеть процессов. [ISO 9000-1:1994, p. 5, Figure 2 и §4.7](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11).

Следовательно, **в ISO уже в 1994 году есть прямое употребление термина Process Model и наглядная базовая метамодель процесса**. ISO 9001:1994 при этом оставался стандартом требований, структурированным преимущественно через 20 элементов системы качества; не следует смешивать его с ISO 9000-1:1994. [ISO/TC 176/SC 2/N 544R, Introduction, 2001](https://qualitybestpractices.files.wordpress.com/2008/10/iso_9000_2000_process_544r.pdf#page=2).

#### 2000 — ISO 9000:2000 и ISO 9001:2000: процессный подход становится основой СМК

В ISO 9000:2000, §3.4.1, дано определение:

> Set of interrelated or interacting activities which transforms inputs into outputs.

**Перевод:** Совокупность взаимосвязанных или взаимодействующих действий, преобразующая входы в выходы.

[ISO 9000:2000, §3.4.1 — Process, p. 10](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=16).

В ISO 9001:2000, §0.2 *Process approach*, Figure 1 **Model of a process-based quality management system**, представлена модель уже всей СМК: требования потребителей, ответственность руководства, управление ресурсами, создание продукции, измерение, анализ и улучшение, удовлетворённость потребителей. [ISO 9001:2000, Figure 1](https://cdn.standards.iteh.ai/samples/18393/fe63816e006f42459aa70aa849448615/SIST-EN-ISO-9001-2000.pdf#page=11).

![ISO 9001 2000 и 2008](images3/iso2000_2008.png)

*Рисунок 16 — Обобщённая модель СМК на процессной основе (2000/2008).*

В 2001 году ISO/TC 176 выпустил отдельное руководство N 544R, в котором объясняются процесс, взаимодействие процессов и цикл PDCA. [Guidance on the Process Approach to Quality Management Systems, §1–2, Figure 1 и схема отдельного процесса](https://qualitybestpractices.files.wordpress.com/2008/10/iso_9000_2000_process_544r.pdf#page=3).

#### 2008 — ISO 9001:2008

В ISO 9001:2008, §0.2, Figure 1 сохранена модель **Model of a process-based quality management system**. Она охватывает взаимосвязь требований разделов 4–8, но не предназначена для подробного описания каждого процесса. [ISO 9001:2008, §0.2, Figure 1](https://cdn.standards.iteh.ai/samples/29116/5d51a7e6ac584a3bb9edf2aec4ad63e8/SIST-EN-ISO-9001-2008.pdf#page=12).

ISO также выпустил руководство N 544R3 *Guidance on the Concept and Use of the Process Approach for Management Systems*, развивающее описание входов, выходов, сети процессов и управленческих взаимодействий. [ISO — N 544R3](https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/04_concept_and_use_of_the_process_approach_for_management_systems.pdf).

#### 2015 — ISO 9001:2015: модель отдельного процесса

В §0.3.1, Figure 1 **Schematic representation of the elements of a single process** показаны источники входов, входы, деятельность, выходы, получатели выходов, начало/конец и возможные контрольные точки. [ISO 9001:2015, §0.3.1, Figure 1](https://i2.saiglobal.com/mpc2v/preview/783432844555.pdf?sku=865365_SAIG_NSAI_NSAI_2058210#page=14).

![ISO 9001:2015](images3/iso9001.png)

*Рисунок 17 — Обобщённая схема элементов отдельного процесса ISO 9001:2015.*

Отдельно §0.3.2, Figure 2 **Representation of the structure of this International Standard in the PDCA cycle** отражает систему управления. Не следует смешивать Figure 1 и Figure 2 или приписывать 2015 году первое появление процессной модели.

| Год | Стандарт | Название схемы / пункт | Уровень |
| --- | --- | --- | --- |
| 1987 | ISO 9004 | Quality loop, §5.1 | Жизненный цикл качества |
| 1994 | ISO 9000-1 | Figure 1, Process model, §4.6 | Отдельный процесс |
| 1994 | ISO 9000-1 | Figure 2, Supply chain relationship of processes, §4.6–4.7 | Взаимодействие процессов |
| 2000 | ISO 9000 | §3.4.1 | Определение процесса |
| 2000 | ISO 9001 | Figure 1, Model of a process-based quality management system | СМК |
| 2001 | ISO/TC 176 N 544R | Guidance on the Process Approach | Объяснение отдельного процесса и СМК |
| 2008 | ISO 9001 | Figure 1, Model of a process-based quality management system | СМК |
| 2015 | ISO 9001 | Figure 1, Schematic representation of the elements of a single process | Отдельный процесс |
| 2015 | ISO 9001 | Figure 2, PDCA cycle | СМК |

Источники у соответствующих редакций приведены непосредственно в подразделах выше. **Итог: концептуальная модель отдельного процесса стандартизована как минимум к 1994 году, а в 2000 году процессный подход становится основой структуры ISO 9001.**

### 4.7.1. Когда системный подход стал называться процессным? Два разных перехода

**Краткий ответ: 2000 год — структурный переход стандарта ISO 9001; 2015 год — объединение двух принципов менеджмента качества в ISO 9000. Системное мышление не было отменено.** [ISO 9000:2000, §0.2 и §2.3–2.4](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=5), [ISO 9000:2015, §2.3.4](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12).

Необходимо отличать TQM — управленческую философию — от СМК (QMS), системы управления качеством конкретной организации, и ISO 9000/9001 — фундаментальных понятий/требований к СМК. TQM не является единым стандартом, который можно переименовать одной редакцией ISO. В ISO 9000:2000 §2.12 прямо разграничивались СМК и модели организационного совершенства, несмотря на общую базу принципов. [ASQ — Total Quality Management](https://asq.org/quality-resources/total-quality-management), [ISO 9000:2000, §2.12 — Relationship between quality management systems and excellence models](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=11).

| Период / документ | Как рассматривается организация | Что изменилось |
| --- | --- | --- |
| 1987 — ISO 9001, 9004 | Система обеспечения качества; 20 элементов требований; петля качества охватывает жизненный цикл продукта. | Нормативный акцент на обеспечении соответствия. Не означает отсутствия процессов. [ISO 9001:1987, официальный каталог](https://www.iso.org/standard/16533.html), [ISO 9004:1987, §5.1 — Quality Loop](https://cdn.standards.iteh.ai/samples/16540/37c14e5befed48bfac6facbbcb9c53ed/ISO-9004-1987.pdf#page=7) |
| 1994 — ISO 9000-1 | Отдельный процесс уже представлен как преобразование с добавлением ценности, а система — как цепочка взаимосвязанных процессов. | В руководстве есть рисунок Process model; при этом ISO 9001:1994 сохраняет структуру из 20 элементов. [ISO 9000-1:1994, §4.6, Figure 1; Figure 2](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11), [ISO 9001:1994](https://www.iso.org/standard/16534.html) |
| 1998 — подготовка новой редакции | Комитет предложил цельную модель менеджмента качества с входом, управлением, выходом и измерениями. | В рабочем проекте ISO/TC 176/SC 2/N 399, Figure 1 уже показан Quality Management Process Model; отмечено изменение структуры из 20 элементов. [N 399, Figure 1](https://elsmar.com/pdf_files/wd9001a.pdf#page=2) |
| 2000 — ISO 9000/9001 | СМК как система взаимодействующих процессов. | Два отдельных принципа — процессный и системный. ISO 9001:2000 заменяет прежнюю структуру моделью процессной СМК. [ISO 9000:2000, §0.2, §2.3–2.4](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=5), [ISO 9001:2000](https://www.iso.org/standard/21823.html) |
| 2005–2008 | Сохраняются восемь принципов и модель процессной СМК. | Руководство ISO прямо описывает системное применение процессного подхода. [ISO 9000:2005, §0.2](https://cdn.standards.iteh.ai/samples/42180/94a02eeba1ef489badb340011cc24915/ISO-9000-2005.pdf#page=5), [ISO N 544R3, 2008, §1–4](https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/04_concept_and_use_of_the_process_approach_for_management_systems.pdf) |
| 2015 — ISO 9000/9001 | Взаимосвязанные процессы образуют согласованную систему. | Семь вместо восьми принципов; отдельное название System approach to management исчезает, его содержание входит в Process approach; в ISO 9001 §4.4 остаются требования к СМК и её процессам. [ISO 9000:2015, §2.3.4](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12), [ISO — Process Approach in ISO 9001:2015](https://www.iso.org/files/live/sites/isoorg/files/standards/docs/en/iso_9001_2015_process_appr.pdf) |

#### Сопоставление на уровне точных формулировок

В ISO 9000:2000, Introduction, §0.2(d) *Process approach* говорится об управлении деятельностью и ресурсами как процессом. В §0.2(e) *System approach to management* ключевая формулировка:

> Identifying, understanding and managing interrelated processes as a system

Перевод: «Выявление, понимание и управление взаимосвязанными процессами как системой». [ISO 9000:2000, Introduction, §0.2(e), p. v](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=5).

В ISO 9000:2015, §2.3.4.1 *Process approach — Statement*, речь идёт о деятельности, управляемой как:

> interrelated processes that function as a coherent system

Перевод: «взаимосвязанные процессы, функционирующие как согласованная система». [ISO 9000:2015, §2.3.4.1, p. 6](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12).

В §2.3.4.4 имеется и рекомендация:

> manage processes and their interrelations as a system

Перевод: «управлять процессами и их взаимосвязями как системой». [ISO 9000:2015, §2.3.4.4, p. 6](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12).

![Объединение системного и процессного подходов](images3/iso_principles_merge.png)

*Рисунок — Сопоставление принципов ISO 9000:2000/2005 и 2015, авторская схема по [ISO 9000:2000, §0.2](https://previewnorm.com/iso/ISO%209000-2000%20PDF.pdf#page=5) и [ISO 9000:2015, §2.3.4](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12).*

| ISO 9000:2000/2005 — 8 принципов | ISO 9000:2015 — 7 принципов |
| --- | --- |
| Customer focus | Customer focus |
| Leadership | Leadership |
| Involvement of people | Engagement of people |
| Process approach + System approach to management | **Process approach** (единый принцип с системным содержанием) |
| Continual improvement | Improvement |
| Factual approach to decision making | Evidence-based decision making |
| Mutually beneficial supplier relationships | Relationship management |

[ASQ — ISO 9000, Revisions: 2000 and 2015](https://asq.org/quality-resources/iso-9000).

Имеется и документальное подтверждение перехода **до принятия редакции 2000 года**: рабочий проект N 399, § о структурных изменениях, и рисунок 1. В 2009 году Dick Hortensius в журнале ISO Management Systems, раздел *Conflicting models?*, описал модель 2000 года как объединение PDCA и управления процессами. [N 399, Figure 1 — Quality Management Process Model](https://elsmar.com/pdf_files/wd9001a.pdf#page=2), [Hortensius, 2009, Figure 2 — The process model of ISO 9001](https://annexsite.wordpress.com/wp-content/uploads/2012/03/improving_mss_alignment_ims_5-2009-e-1.pdf#page=3).

**Вывод по гипотезе о переименовании:** отдельное название принципа убрали в 2015 году, но не его системный смысл. Процессный подход не альтернативен системному: он определяет, из каких взаимодействующих видов деятельности представлять управляемую организацию. Идея согласуется с Демингом, но прямое заимствование каждого положения ISO у Деминга не следует утверждать без редакционных материалов комитета. [ISO 9000:2015, §2.3.4](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12).

### 4.8. Обобщённая метамодель бизнес-процесса — 2025 год

В 2025 году Грета Адамо, Кьяра Ди Франческомарино и Кьяра Гидини опубликовали статью *A Business Process Meta-Model: Construction from the Literature and Ontological Clarifications* («Метамодель бизнес-процесса: построение на основе научной литературы и онтологических уточнений»).

Авторы отмечают, что единой согласованной метамодели до сих пор нет:

> A commonly agreed meta-model is still missing.

**Перевод:** Единая согласованная метамодель по-прежнему отсутствует.

[A Business Process Meta-Model, 2025 — Abstract](https://doi.org/10.1017/S0269888925000049)

На основе анализа 67 научных публикаций авторы сформировали метамодель, выделяющую четыре основных аспекта бизнес-процесса:

- поведенческий — действия, события, связи;
- организационный — исполнители, роли, подразделения;
- информационный — данные и объекты;
- целевой — цели и результаты.

![Аспекты метамодели Adamo и соавторов](images3/adamo.png)

*Рисунок 18 — Упрощённое представление четырёх аспектов (не полный формальный граф авторов).*

Оригинальные схемы приведены в разделе 5: **Figure 7 — LB Meta-Model Hierarchical Relations** и **Figure 8 — The LB Meta-Model**. [Раздел 5 — Literature-Based Business Process Meta-Model, рисунки 7 и 8](https://www.cambridge.org/core/journals/knowledge-engineering-review/article/business-process-metamodel-construction-from-the-literature-and-ontological-clarifications/CEF1E656083E50D7FC36C68DFB60D44B).

Исследование подтверждает, что существуют разные концептуальные представления бизнес-процесса, а не только разные нотации его графического отображения.

---

### 4.9. Август-Вильгельм Шеер: от цепочек операций к метамодели процесса и ARIS (1984–1992)

#### 1984 — Vorgangsketten

Scheer, A.-W. *EDV-orientierte Betriebswirtschaftslehre*. Первое издание, Springer, 1984. Глава «Beeinflussung betriebswirtschaftlicher Ansätze durch EDV-Systeme», стр. 9–76. [Первое издание](https://link.springer.com/book/10.1007/978-3-662-02436-2). Карл Курбель ретроспективно относит к стр. 21 и далее этой книги популяризацию процессной перспективы под названием «Vorgangsketten» (цепочки операций). [Kurbel, глава 1, стр. 12](https://api.pageplace.de/preview/DT0400.9783110701203_A42419694/preview-9783110701203_A42419694.pdf#page=24). Сам текст этих страниц первого издания не проверен: нельзя утверждать, что там уже прямо написано Process Model.

В том же 1984 году Шеер в IWi-Heft 44, *Schnittstellen zwischen betriebswirtschaftlicher und technischer Datenverarbeitung in der Fabrik der Zukunft*, раздел A.I «Komponenten von CIM», описывал объединение проектирования, планирования, изготовления и отгрузки интегрированной системой. [Оригинал, стр. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_44.pdf#page=3). Это контекст CIM, не доказательство употребления Process Model.

#### Июль 1988 — англоязычная первичная работа

Scheer, A.-W. *Enterprise wide Data Model (EDM) as a Basis for Integrated Information Systems*, IWi-Heft 56, июль 1988. [Архив IWi](https://www.uni-saarland.de/lehrstuhl/loos/publikationen/iwi-hefte-arbeitsberichte.html).

> This approach concentrates on the operative processes of an enterprise.

Перевод: «Этот подход сосредоточен на операционных процессах предприятия». [Раздел A. Integrated Information Systems, стр. 1](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf#page=3).

Figure 1 — *Integrated information systems: horizontal and vertical data integration*, стр. 2: горизонтальная интеграция через функции и вертикальная от операций к управленческим решениям. [Оригинальный рисунок](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf#page=4). Figure 2 — *Process chain for purchasing*, стр. 3: цепочка закупок, объединяющая планирование, закупки, склад и бухгалтерию информационной системой. [Оригинальный рисунок](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf#page=5).

Также в 1988 году в англоязычной книге *CIM Computer Integrated Manufacturing: Computer Steered Industry*, Springer, изложено соединение областей PPC, CAD и CAM посредством цепочек операций. [Первое издание](https://link.springer.com/book/10.1007/978-3-642-97105-1). Это подтверждение процессного мышления, но не употребления точного словосочетания Process Model. Книга *Enterprise-Wide Data Modelling* (1989) продолжает линию интеграции данных; издатель второго английского издания 1994 года прямо называет первую редакцию 1989 года. [Business Process Engineering, 1994](https://link.springer.com/book/10.1007/978-3-642-79142-0).

#### Март 1990 — самостоятельная обобщённая модель преобразования

Scheer, A.-W. *Modellierung betriebswirtschaftlicher Informationssysteme (Teil 1: Logisches Informationsmodell)*, IWi-Heft 67, март 1990. [Официальная датировка и авторство](https://www.uni-saarland.de/lehrstuhl/loos/publikationen/iwi-hefte-arbeitsberichte.html).

> Ein Vorgang (Funktion) wandelt Input in Output um.

Перевод: «Операция (функция) преобразует вход в выход». [Раздел A.I. Beschreibungsgegenstand, стр. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=3).

![Обобщённая модель операции Шеера 1990](images3/scheer_1990.png)

*Реконструкция на русском: Abb. A.I.01, стр. 3; ниже в оригинале Abb. A.I.02 моделирует только информационное преобразование. [Первичный рисунок](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=4).*

Состав: событие-инициатор и материал на входе; преобразование информации и материалов; новое событие и изменённый материал на выходе; сотрудники, подразделения, средства и ресурсы; состояния среды управляют операцией и изменяются ей. Это не просто диаграмма конкретного процесса, а общая концептуальная схема. В проверенном разделе автор употребляет Vorgang/Funktion, а не английское Process Model. [Раздел A.I, стр. 2–4](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=4).

**Источники идей, установленные по первоисточнику:**

- Шеер прямо соотносит материал, персонал и средства производства с теорией производственных факторов Эриха Гутенберга и вводит информацию о состояниях и инициирующих событиях как дополнительный фактор. [Шеер, стр. 4](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=5). Классическая книга Гутенберга — *Grundlagen der Betriebswirtschaftslehre. Band 1: Die Produktion*, 1951. [Первое издание](https://link.springer.com/book/10.1007/978-3-662-21965-2), [глава Das System der produktiven Faktoren, издание 1968](https://link.springer.com/book/10.1007/978-3-662-28667-8).
- Шеер ссылается на H. Kargl, *Die Spezifizierung fachlicher Anforderungen für DV-Anwendungssysteme*, 1989, стр. 471–477, конкретно стр. 472, в связи с событиями, операциями и состояниями. [Шеер, стр. 2 и библиография, стр. 43](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=44).
- На стр. 37 Шеер прямо рассматривает SADT, а на стр. 38 рисует две её схемы: Aktivitätsbox и Datenbox, включая входные, управляющие, выходные данные и механизм. [Раздел B.I.4.1, стр. 37](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=38), [Abb. B.I.4.05, стр. 38](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=39).
- Библиография на стр. 43 включает Ross, D.T.; Schoman, K.E. *Structured Analysis for Requirements Definition*, IEEE Transactions on Software Engineering, SE-3(1), 1977, 6–15. [Библиография Шеера](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=44), [DOI статьи Росса и Шомана](https://doi.org/10.1109/TSE.1977.229899). Это документально подтверждённое знакомство с SADT, а не просто графическое сходство. Оно не означает, что вся ARIS получена из SADT.

#### 1991 — первое издание ARIS

Scheer, A.-W. *Architektur integrierter Informationssysteme: Grundlagen der Unternehmensmodellierung*. Springer, 1-е изд., 1991. [Первое издание](https://link.springer.com/book/10.1007/978-3-642-97333-8). Четыре ранние перспективы — данные, функции, организация, интегрирующее управление. В докладе августа 1991 авторы ссылаются на книгу, стр. 55–61, при изложении одномерной цепочки, и на стр. 4–24 при введении метамодели. [Heft 80, §2.3.3, сноска 13](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=13), [§4.1, сноска 18](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=29). Полный текст первого книжного издания не проверен напрямую.

#### Август 1991 — явное употребление Prozeßmodell и формальная метамодель

Keller, G.; Kirsch, J.; Nüttgens, M.; Scheer, A.-W. *Informationsmodellierung in der Fertigungssteuerung*, IWi-Heft 80, август 1991. [Оригинал](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf).

§2.3.3 — Das Prozeßmodell, стр. 11–14, где прямо объяснено отличие модели процесса от событийной цепочки: модель добавляет входные и выходные данные функций. §3.4 — Prozeßmodell, стр. 23–26, где модели представляют временную и логическую динамику в отличие от статических моделей данных и функций. [§2.3.3, стр. 11](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=13), [§3.4, стр. 23](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=25).

> Das Prozeßmodell enthält welche Ereignisse welche Funktionen auslösen und welche Ereignisse von welchen Funktionen erzeugt werden.

Перевод: «Модель процесса содержит сведения о том, какие события инициируют какие функции и какие события создаются какими функциями». [§2.3.3, стр. 11](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=13).

![Метамодель Шеера и соавторов 1991](images3/scheer_1991_meta.png)

*Упрощённая реконструкция Fig. 16 — Meta-Modell für die Prozeßmodellierung (метамодель для моделирования процессов), стр. 28; без кардинальностей. [Оригинал Figure 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30).*

Элементы ER-метамодели: функция, событие, информационный объект, модель данных. Отношения: событие инициирует функцию, функция создаёт событие, входной/выходной информационный объект, иерархия функций, соотнесение событий с информационными объектами и объектов с моделью данных. [§4.1, Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30). Дополнительные рисунки: Abb. 8 — Eindimensionales Prozeßmodell, стр. 12; Abb. 9 — Zweidimensionales Prozeßmodell, стр. 14; Abb. 15a–c — Prozeßmodell interaktive Auftragserfassung, стр. 24–26. [Abb. 8](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=14), [Abb. 9](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=16), [Abb. 15a](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=26).

#### Январь 1992 — событийное моделирование бизнес-процессов

Keller, G.; Nüttgens, M.; Scheer, A.-W., *Semantische Prozeßmodellierung auf der Grundlage Ereignisgesteuerter Prozeßketten (EPK)*, IWi-Heft 89. [Оригинал](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft089.pdf). На стр. 15 используется Unternehmensprozeßmodell (модель процесса предприятия); далее — Meta-Prozeßmodell. [Стр. 15–16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft089.pdf#page=17). В 1992 году подход получил более развёрнутое описание, но модель процесса и формальная метамодель опубликованы раньше — как минимум в августе 1991 года.

**Вывод.** 1984 — предыстория цепочек (частично по ретроспективе); 1988 — проверенная англоязычная работа с process chains; март 1990 — обобщённая модель отдельной операции, прямое обращение к Гутенбергу и SADT; август 1991 — явно названное Prozeßmodell и формальная ER-метамодель. Точное раннее английское словосочетание Process Model у Шеера до 1992 пока не подтверждено; немецкий эквивалент подтверждён. Не следует смешивать происхождение самого термина и развитие содержания концепции.

## 5. Филип Баярд Кросби: Process Model, Process Worksheet, Turtle Diagram и SIPOC

### 5.1. Исторический контекст и первичные публикации

Филип Баярд Кросби (Philip Bayard Crosby, 1926–2001) — специалист по менеджменту качества, предложивший управленческий подход к предотвращению дефектов и выполнению требований с первого раза. Его идеи — одно из оснований западного движения всеобщего менеджмента качества (TQM), но не исключительно инструменты Six Sigma или Lean. [Chartered Quality Institute — Looking Back: 1970s, Philip Crosby](https://www.quality.org/system/files/1970s.pdf), [GAO, Quality Management: Scoping Study, 1991, раздел о Crosby](https://www.gao.gov/assets/acg/ops-91-1.pdf#page=56).

| Год | Работа / событие | Значение и степень подтверждения |
| --- | --- | --- |
| 1979 | *Quality Is Free: The Art of Making Quality Certain*, McGraw-Hill | Принципы качества и предотвращения дефектов. Издание подтверждено, но точная страница с рисунком Process Model или названием Turtle Diagram не обнаружена. [Каталог книги и оглавление](https://books.google.com/books?id=0RxtAAAAMAAJ) |
| 1984 | *Quality Without Tears: The Art of Hassle-Free Management*, McGraw-Hill | Развитие принципов управления качеством; не обнаружена подтверждённая страница с искомым рисунком. [Каталог книги](https://books.google.com/books/about/Quality_Without_Tears.html?id=RspzLpzfxe8C) |
| **1985** | **Quality Improvement Through Defect Prevention: The Individual's Role**, Phil Crosby Associates, Inc. | Наиболее ранний найденный библиографический источник, на который ссылается отчёт с явным рисунком Process Model. [Moseley, NASA-CR-180499, p. 36, сноска 1](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36) |
| 1988–1989 | *Quality Work Group Education* (Philip Crosby Associates) | Сохранилась запись о корпоративном учебном материале: год 1988, дата публикации 1 марта 1989, регистрация в 1992. [Запись TX0003292921, производная от реестра US Copyright Office](https://www.uspto.report/copyright/registration/TX0003292921) |
| 1989 | Warren Moseley, *Methodology for Automating Software Systems*, NASA-CR-180499 | Публикация открытого рисунка Process Model, атрибутированного Кросби, со ссылкой на материал 1985. [NASA NTRS, библиографическая запись](https://ntrs.nasa.gov/citations/19900004649) |
| 1990 | *Quality Work Group Education — Participant Workbook* (версия, о которой вспоминает D. Purdy в 2005) | Свидетельство использования Process Model Worksheet в корпоративном обучении, не проверенный оригинал тетради. [Elsmar Cove, сообщение №3 от 29.09.2005](https://elsmar.com/elsmarqualityforum/threads/turtle-charts-anyone-have-a-work-instruction.13568/) |
| 1993 | Reed, Lucke, Moser, Faust, Robson, *Total quality management system: its application in a community hospital research department* | Научная статья с явным названием и рисунком Process Model Worksheet, описывающая внедрение модели Кросби с 1990 года. [Journal of Medical Systems, 17(1), pp. 17–24](https://doi.org/10.1007/BF01000583) |

#### Что действительно формализовано в Quality Is Free (1979 и 1980)

Проверено содержание оригинального фрагмента 1979 года: глава «Five Erroneous Assumptions on Quality», стр. 16–21. Цитаты: «Each individual performs an individual service.» — «Каждый человек выполняет отдельную услугу» (стр. 16); «conformance to requirements» — «соответствие требованиям» (стр. 17); «process certification and product qualification» — «сертификация процесса и квалификация продукции» (стр. 19). [Crosby, 1979, доступный фрагмент первоисточника](https://www.scribd.com/document/1055955814/Crosby-P-B-1979-QUALITY-is-FREE-The-Art-of-Making-Quality-Certain-Part-One-The-Understanding-Five-Erroneous-Assumptions-on-Quality-McGraw-Hi).

Эти формулировки поясняют требования, исполнение и предупреждение дефектов. Но на проверенных страницах нет схемы или названия Process Model. В оглавлении 1979 года имеется Quality Management Maturity Grid (стр. 25), относящаяся к зрелости менеджмента качества, а не к метамодели процесса. [Quality Is Free, 1979, библиографическая запись и оглавление](https://books.google.com/books?id=0RxtAAAAMAAJ). Издание 1980 года существует отдельно; полный текст не был доступен для проверки. [Quality Is Free, 1980](https://books.google.com/books/about/Quality_is_Free.html?id=B-HbAAAAMAAJ). Поэтому атрибуция Process Model именно книге 1979 или 1980 года остаётся непроверенной: более надёжное найденное свидетельство — схема в отчёте Moseley 1989 со ссылкой на пособие 1985 года. [NASA, стр. 36, сноска 1](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).

### 5.2. Process Model — где была опубликована модель Кросби?

Наиболее важный результат поиска — документ NASA, в котором имеется рисунок, прямо названный **PROCESS MODEL**.

**Warren Moseley. Methodology for Automating Software Systems. Task I of the Foundations for Automating Software Systems.** University of Alabama in Huntsville, Report 814, NASA-CR-180499, опубликован 1 января 1989 года по каталогу NASA. [NASA NTRS, Document ID 19900004649, Publication Date](https://ntrs.nasa.gov/citations/19900004649).

На печатной странице 36 автор пишет:

> Crosby describes a process by the following diagram.

**Перевод:** Кросби описывает процесс с помощью следующей схемы.

Ниже находится рисунок **PROCESS MODEL — Internal Actions**. В сноске 1 прямо указана работа Кросби *Quality Improvement Through Defect Prevention: The Individual's Role*, Phil Crosby Associates, Inc., 1985.

![Process Model Кросби](images3/crosby_process_model.png)

*Рисунок 19 — Реконструкция с сохранением семантики элементов. [Moseley, 1989, p. 36 — PROCESS MODEL, сноска 1](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).*

| Элемент на рисунке 1989 года | Перевод | Роль в модели |
| --- | --- | --- |
| Customer Inputs | Входы от клиента | Объекты и информация, поступающие в процесс |
| Internal Actions | Внутренние действия | Деятельность и преобразование |
| Customer Approved Output | Результат, принятый клиентом | Выход, признанный соответствующим ожиданиям |
| Quality Performance Standard | Стандарт качества исполнения | Критерий надлежащего выполнения |
| Procedures / Process Definition | Процедуры / определение процесса | Требования к способу исполнения |
| Equipment / Facilities | Оборудование / инфраструктура | Материальные средства |
| Training / Knowledge | Обучение / знания | Компетенции и подготовка |

[Исходный рисунок на p. 36 NASA-CR-180499](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).

Качество у Кросби связано с соответствием требованиям, профилактикой, нулём дефектов и стоимостью несоответствий. Эти четыре принципа изложены непосредственно перед рисунком в отчёте. [Moseley, 1989, p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).

**Что можно утверждать об авторстве и дате?**

- Установлено, что в 1989 году был опубликован рисунок Process Model, прямо приписанный Кросби.
- Документ связывает источник подхода с корпоративным учебным материалом Кросби 1985 года; библиография другого издания *TQM Engineering Handbook* также содержит ссылку на Philip Crosby Associates (1985), *Quality improvement through defect prevention*. [TQM Engineering Handbook, библиография](https://api.pageplace.de/preview/DT0400.9781482269826_A38306696/preview-9781482269826_A38306696.pdf#page=55).
- Само пособие 1985 года в доступном полном оригинале не найдено. Поэтому нельзя подтвердить номер страницы и точное расположение исходного рисунка в нём, или утверждать, что не было более ранней версии.
- 1979 год относится к книге *Quality Is Free* и основам подхода. Прямых оснований отождествлять дату её выхода с первым появлением конкретного рисунка пока нет.

Таким образом, **1985 — вероятная дата первоисточника, 1989 — проверяемая дата открытой публикации рисунка**, а не 1990 год (номер записи NASA начинается с 1990, но поле Publication Date указывает 1989).

### 5.3. Process Worksheet / Process Model Worksheet — рабочая карта процесса

**Process Model Worksheet** («рабочий лист модели процесса») представляет собой форму для конкретизации модели применительно к определённой работе — с перечислением требований, участников, входов, выходов, условий выполнения и связей.

Научное подтверждение — статья Reed et al., 1993:

> Central to the Crosby model is the process model worksheet.

**Перевод:** Центральное место в модели Кросби занимает рабочий лист модели процесса.

[Reed et al., 1993, p. 18, раздел The Crosby Model, Figure 1](https://www.academia.edu/117308904/Total_quality_management_system_Its_application_in_a_community_hospital_Research_Department); [официальная библиографическая запись, DOI](https://doi.org/10.1007/BF01000583).

В этой статье исследователи сообщают, что в 1990 году больница начала внедрение TQM по методике Philip Crosby Associates. Они использовали рабочий лист (Figure 1), чтобы определить крупные процессы (Figure 2), затем разбить их на подпроцессы и выявить входы и выходы. Это подтверждает применение инструмента вне производства — в исследовательской деятельности медицинского учреждения. [Reed et al., pp. 17–24, Abstract](https://pubmed.ncbi.nlm.nih.gov/8320537/).

Дополнительное свидетельство — D. E. Purdy в 2005 году, который сообщает о наличии тетради *Quality Work Group Education — Participant Workbook* с copyright 1990 и связывает её с обучением по программе Quality Improvement Process. Он описывает Process Model Worksheet как инструмент:

> A tool for identifying and specifying the requirements for a task.

**Перевод:** Инструмент для выявления и установления требований к задаче.

[Elsmar Cove — Turtle Charts, сообщение Douglas E. Purdy №3, 29 сентября 2005](https://elsmar.com/elsmarqualityforum/threads/turtle-charts-anyone-have-a-work-instruction.13568/).

Сохранилась также запись *Quality Work Group Education*, Philip Crosby Associates, с датами 1988 и 1 марта 1989. Она подтверждает существование учебного продукта, но не позволяет проверить лист или установить дату первого введения формы. [Регистрация TX0003292921](https://www.uspto.report/copyright/registration/TX0003292921).

![Process Model Worksheet Кросби](images3/crosby_worksheet.png)

*Рисунок 20 — Реконструкция содержания рабочей формы; использована поздняя копия учебной презентации с отметкой Copyright Philip Crosby Associates II, Inc. [Process Model Worksheet](https://es.scribd.com/presentation/88896908/Presentacion-Mejoramiento-de-Procesos-1). Это не факсимиле тетради 1989/1990 годов.*

| Поле рабочей формы | Что указывается |
| --- | --- |
| Process name / scope | Название, назначение и границы, начальное и конечное действия |
| Inputs | Материалы и информация |
| Suppliers / Requirements | Поставщики каждого входа и требования к нему |
| Outputs | Результаты |
| Customers / Requirements | Получатели результата и их требования |
| Performance standards | Стандарты качества, стоимости и сроков; кто их определяет |
| Procedures | Способ исполнения и требования к процедурам |
| Facilities & equipment | Необходимые средства, поставщики и требования |
| Training & knowledge | Навыки, знания, обучение, кто их обеспечивает |

[Process Model Worksheet, учебная копия с отметкой Philip Crosby Associates II, Inc.](https://es.scribd.com/presentation/88896908/Presentacion-Mejoramiento-de-Procesos-1).

Независимое позднее изложение подхода Кросби дано в книге *Administración de operaciones*, глава 4 *Entendiendo la calidad*, раздел 6 *Metodología de Crosby para solución de problemas de calidad*, **Ilustración 36 — Modelo de proceso**, p. 91. В схеме выделены входы, поставщики, требования, процесс, ответственности, выходы, клиенты, требования, оборудование, инфраструктура и люди. [Ilustración 36 — Modelo de proceso](https://repositorio.uide.edu.ec/bitstream/37000/4146/1/ADMINISTRACION%20DE%20OPERACIONES.pdf#page=91).

Итак, **Process Model — общая структура**, а **Process Model Worksheet — метод получения и фиксации сведений о конкретном процессе**. Отдельное происхождение терминов Process Worksheet и Process Model Worksheet не доказано; первый можно рассматривать как сокращённое название, пока не найден оригинал, различающий их.

### 5.4. Turtle Diagram («Диаграмма черепахи»)

Turtle Diagram — визуальный инструмент описания и аудита процесса. Центральный элемент — процесс, слева и справа — входы и выходы, остальные четыре направления характеризуют средства, людей, методы и измеряемые результаты.

![Turtle Diagram](images3/turtle.png)

*Рисунок 21 — Реконструкция типовой современной Turtle Diagram. [Integrating an ISO 30401-compliant Knowledge Management System, 2025, Figure 4 — How to use Turtle Diagrams](https://pfia2025.u-bourgogne.fr/conferences/apia/Articles/Integrating%20an%20ISO%2030401-compliant%20Knowledge%20Management%20System%20with%20the%20processes%20of%20an%20Integrated%20Management%20System.pdf#page=2).*

| Элемент | Смысл |
| --- | --- |
| Shell (панцирь) | Сам процесс |
| Head (голова) | Входы — что получаем |
| Tail (хвост) | Выходы — что предоставляем |
| With what? | Оборудование, инфраструктура, средства |
| With whom? | Исполнители, квалификация и компетенции |
| How? | Методы, процедуры, инструкции |
| What results? | Показатели результативности, измерения, критерии |

[Integrating an ISO 30401-compliant Knowledge Management System, 2025, Fig. 4](https://pfia2025.u-bourgogne.fr/conferences/apia/Articles/Integrating%20an%20ISO%2030401-compliant%20Knowledge%20Management%20System%20with%20the%20processes%20of%20an%20Integrated%20Management%20System.pdf#page=2).

#### Придумал ли Turtle Diagram именно Кросби?

Существуют разные по силе доказательства версии.

1. В статье 2025 года утверждается:

> Whose components were introduced by Crosby as early as 1979.

**Перевод:** Компоненты которой были введены Кросби ещё в 1979 году.

Авторы ссылаются на *Quality Is Free*, 1979, но не называют страницу или рисунок в книге, а собственный рисунок 4 берут из современного руководства по применению Turtle Diagram. Следовательно, это свидетельство о происхождении **компонентов**, а не доказательство того, что уже в 1979 году Кросби нарисовал именно «черепаху». [Integrating an ISO 30401-compliant Knowledge Management System, 2025, Fig. 4, ссылка 3 — Crosby, 1979](https://pfia2025.u-bourgogne.fr/conferences/apia/Articles/Integrating%20an%20ISO%2030401-compliant%20Knowledge%20Management%20System%20with%20the%20processes%20of%20an%20Integrated%20Management%20System.pdf#page=2).

2. Консультантский источник 2020 года прямо приписывает первое введение Turtle Diagram Кросби:

> The Turtle Diagram was first introduced by Philip Crosby.

**Перевод:** Диаграмма черепахи была впервые введена Филипом Кросби.

Тот же источник связывает её последующее использование с обучением аудиторов автомобильной промышленности на рубеже 2000-х годов при переходе от QS-9000 к ISO/TS 16949. Точная ссылка на оригинальное издание Кросби и страницу не приведена. [Turtle Diagrams — A Misconception, Systems Thinking Works](https://systemsthinking.works/turtle-diagrams/).

3. Более осторожная версия D. Purdy (2005) говорит, что **до распространения названия Turtle** компания Philip Crosby Associates уже применяла Process Model Worksheet. Это объясняет преемственность структуры, но не авторство названия или графической формы. [Elsmar Cove — сообщение №3](https://elsmar.com/elsmarqualityforum/threads/turtle-charts-anyone-have-a-work-instruction.13568/).

4. В журнале *Quality Digest* за июнь 2006 года Turtle Diagram обсуждается как инструмент процессного подхода к ISO/TS 16949, что служит датированным свидетельством распространения названия в практике автомобильного аудита. [Quality Digest, June 2006 — Turtle diagram](https://www.qualitydigest.com/static/magazine/june06/articles/03_article.shtml). Более поздние учебные материалы для аудиторов явно показывают шесть внешних элементов вокруг процесса. [SMMT, Process Audit Preparation “Turtle Diagram”, p. 15 PDF](https://www.smmtqm.co.uk/wp-content/uploads/sites/6/2018/11/IATF-16949-Various-types-of-audits-theory-and-Process-approach-to-auditing-how-to-use-turtle-diagram-for-effective-system-audits-practice.pdf#page=15).

**Вывод:** модель Кросби — хорошо подтверждённый структурный предшественник современного Turtle Diagram. Однако установить первичную публикацию именно под названием Turtle Diagram, исходный рисунок и дату изобретения Кросби не удалось. 1979 — дата, которую предлагают некоторые исследователи для компонентов; рубеж 2000-х — распространение в автомобильных аудитах; 2006 — найденное датированное свидетельство использования названия. Диаграмма является инструментом описания и аудита; ISO не предписывает обязательную форму «черепахи». [IATF 16949 Store — How to use Turtle Diagrams, раздел Is there an ISO requirement to develop Turtle Diagrams?](https://16949store.com/articles/how-to-use-turtle-diagrams/).

### 5.5. Мнение, что SIPOC придумал Кросби: проверка

В интернете встречается утверждение:

> The SIPOC is a simplification of a tool that author and quality guru, Philip Crosby called a Process Model.

**Перевод:** SIPOC является упрощением инструмента, который автор и специалист по качеству Филип Кросби называл моделью процесса.

[Wikipedia, SIPOC, примечание 1](https://en.wikipedia.org/wiki/SIPOC).

Это не первичный источник. В примечании предлагается сопоставить SIPOC с *Xerox Quality Improvement Process*, описанным в David T. Kearns, David A. Nadler, *Prophets in the Dark: How Xerox Reinvented Itself and Beat Back the Japanese*, 1992, Appendix 7, p. 318. Полный текст указанной страницы не проверен: ссылка служит направлением для дальнейшего поиска, а не доказательством авторства Кросби. [Библиографическая ссылка в примечании 1 SIPOC](https://en.wikipedia.org/wiki/SIPOC).

Более существенные свидетельства:

- Рисунок Кросби в NASA-CR-180499 (1989, ссылка на 1985) содержит входы от клиента, внутренние действия, принятый клиентом выход и четыре группы условий выполнения; отдельный блок безусловно не тождествен пятиколоночному SIPOC. [Moseley, p. 36 — Process Model](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).
- Process Model Worksheet содержит пять центральных составляющих — поставщики, входы, процесс, выходы, клиенты — и дополнительные требования. Это сильное структурное сходство. [Учебная копия Process Model Worksheet](https://es.scribd.com/presentation/88896908/Presentacion-Mejoramiento-de-Procesos-1).
- Источник по практике аудита 2020 года описывает Worksheet, наоборот, как расширение традиционного SIPOC. Это ретроспективное утверждение без установления дат первичных публикаций. [Systems Thinking Works — Turtle Diagrams](https://systemsthinking.works/turtle-diagrams/).
- Академическая литература связывает применение SIPOC с Peter Pande, Robert Neuman, Roland Cavanagh, *The Six Sigma Way*, 2000. Существует подтверждение использования названия в учебной литературе начала 2000-х: *Six Sigma and Other Continuous Improvement Tools for the Small Shop* (2002), Figure 4-3, SIPOC example. [Pande et al., 2000, издатель](https://www.mheducation.com/highered/mhp/product/six-sigma-way-how-ge-motorola-other-top-companies-honing-their-performance.html), [Elfiki, 2014, обзор SIPOC со ссылкой на Pande et al., 2000](https://www2.uwstout.edu/content/lib/thesis/2014/2014elfikim.pdf#page=26), [Conner, 2002, Figure 4-3](https://www.scribd.com/document/452719341/Conner-Gary-Six-Sigma-and-other-continuous-improvement-tools-for-the-small-shop-Society-of-Manufacturing-Engineers-2002).

В современной методике Six Sigma SIPOC применяется преимущественно для определения границ процесса, выявления поставщиков, потребителей и требований, а не для полной функциональной декомпозиции. [ASQ — Developing SIPOC Diagrams](https://asq.org/quality-resources/articles/developing-sipoc-diagrams?id=6d0b7d9b494c40efbe3319afaa909d6d).

**Оценка гипотезы:** Кросби обоснованно можно назвать одним из предшественников SIPOC, а его Process Model Worksheet — структурно близким прототипом. Но первичная публикация самого Кросби, содержащая аббревиатуру SIPOC, или документ о прямом заимствовании конкретным автором SIPOC не обнаружены. Следовательно, формулировка «Кросби изобрёл SIPOC» пока не доказана. Не установлено и абсолютное первое употребление аббревиатуры.

### 5.6. Сравнение четырёх моделей

| Критерий | Process Model Кросби | Process Model Worksheet | Turtle Diagram | SIPOC |
| --- | --- | --- | --- | --- |
| Дата | 1985 — источник по ссылке; 1989 — рисунок опубликован | 1988–1990 — материалы обучения; 1993 — статья | 1979 — гипотеза о компонентах; 2000-е — практика аудита | Конец 1980-х — вторичная версия; 2000–2002 — датированная литература |
| Назначение | Показать факторы выполнения процесса с надлежащим качеством | Заполнить подробную рабочую форму | Наглядно описать или проверить процесс | Определить внешние границы процесса |
| Входы / выходы | Да | Да | Да | Да |
| Поставщики / получатели | Клиент обозначен, поставщики отдельно не выделены в найденном рисунке | Да | Обычно не отдельные обязательные блоки | Да, отдельные блоки |
| Исполнители, знания, оборудование | Да, обучение и знания, оборудование | Да | Да, «кто» и «с чем» | Не выделены в самостоятельные базовые блоки |
| Управление и процедуры | Стандарты исполнения и процедуры | Подробные требования и владельцы требований | Методы и показатели | Только если расширить модель |
| Источник | [Moseley, 1989, p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36) | [Reed et al., 1993, Fig. 1](https://doi.org/10.1007/BF01000583) | [Integrating an ISO 30401-compliant Knowledge Management System, 2025, Fig. 4](https://pfia2025.u-bourgogne.fr/conferences/apia/Articles/Integrating%20an%20ISO%2030401-compliant%20Knowledge%20Management%20System%20with%20the%20processes%20of%20an%20Integrated%20Management%20System.pdf#page=2) | [ASQ — SIPOC+CM Diagram](https://asq.org/quality-resources/sipoc) |

### 5.7. Сопоставление модели Кросби с SADT/ICOM

| ICOM | Ближайшие элементы у Кросби | Различие |
| --- | --- | --- |
| Input | Customer Inputs | У Кросби явно указан клиент как источник входов в найденной схеме |
| Function | Internal Actions | И там, и там — внутреннее преобразование |
| Output | Customer Approved Output | Кросби подчёркивает принятие результата клиентом |
| Control | Quality Performance Standard; Procedures / Process Definition | Кросби разделяет способ выполнения и критерии надлежащего исполнения |
| Mechanism | Equipment / Facilities; Training / Knowledge | Кросби отдельно выделяет средства и знания/обучение |
| Декомпозиция | В рабочем листе можно фиксировать подпроцессы | IDEF0 формально задаёт иерархию и правила согласования интерфейсов |

[Семантика ICOM у Росса, 1977](https://doi.org/10.1109/TSE.1977.229900), [Moseley, 1989, p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36), [FIPS 183, Figure A1](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=49), [Reed et al., 1993, The Crosby Model](https://www.academia.edu/117308904/Total_quality_management_system_Its_application_in_a_community_hospital_Research_Department).

Сравнение позволяет установить смысловое соответствие, но не доказывает прямого влияния SADT на Кросби или наоборот.

---

## 6. Хронология концепций и направлений

### 6.1. Что относится к какому направлению?

Нельзя строить историю так, будто все рассматриваемые модели последовательно вышли из одного метода. Одновременно развивались несколько областей.

![Хронология концепций](images3/concept_timeline.png)

*Рисунок 22 — Тематические линии развития, стрелки обозначают последовательность дат, а не доказанное прямое заимствование.*

| Направление | Главная задача | Характерные концепции и инструменты | Источник |
| --- | --- | --- | --- |
| SQC / SPC — статистическое управление качеством | Понимание изменчивости процессов, управление качеством | Контрольные карты Шухарта, циклы обучения и улучшения | [ASQ — History of TQM](https://asq.org/quality-resources/total-quality-management) |
| TQC — Total Quality Control | Управление качеством во всех функциях предприятия | Фейгенбаум, интеграция работы подразделений | [ASQ — A. V. Feigenbaum](https://asq.org/about-asq/honorary-members/feigenbaum) |
| TQM — Total Quality Management | Вовлечение всей организации в удовлетворение потребителя и улучшение качества | Деминг, Джуран, Кросби, Process Model, Worksheet; пересечение с TPS/Lean, позднее SIPOC | [ASQ — What is TQM?](https://asq.org/quality-resources/total-quality-management), [Reed et al., 1993](https://doi.org/10.1007/BF01000583) |
| TPS — Toyota Production System | Поток, устранение потерь, качество в процессе | Just-in-Time, jidoka, kaizen | [Toyota — Basic Concept of the Toyota Production System](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) |
| Lean | Создание ценности с уменьшением потерь и времени потока | TPS, Value Stream Mapping; SIPOC может применяться дополнительно | [Krafcik, 1988 — Triumph of the Lean Production System](https://www.lean.org/downloads/MITSloan.pdf), [Rother & Shook — Learning to See](https://www.lean.org/store/book/learning-to-see/) |
| Six Sigma | Уменьшение дефектов и вариации с помощью данных и проектов | DMAIC, CTQ, SIPOC на Define, измерение и контроль | [Motorola — Six Sigma](https://web.ist.utl.pt/ist11038/acad/gesQ/text/MotorolaSixSigma.pdf), [ASQ — Developing SIPOC Diagrams](https://asq.org/quality-resources/articles/developing-sipoc-diagrams?id=6d0b7d9b494c40efbe3319afaa909d6d) |
| Lean Six Sigma | Сочетание устранения потерь, ускорения потока и снижения вариации | Lean + Six Sigma, SIPOC как общий инструмент | [ASQ — Lean Six Sigma's Evolution, 2008](https://asq.org/quality-progress/articles/lean-six-sigmas-evolution?id=2cb056b05a4e4539811f701fe9848fd2) |
| SADT / IDEF | Формализованное описание, анализ и проектирование систем | SADT, ICOM, IDEF0, IDEF1, IDEF2, IDEF3 | [Ross — MIT](https://groups.csail.mit.edu/mac/users/dougross/icpphome/aut2a.htm), [FIPS 183](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) |
| ISO 9000 / ISO 9001 | Стандартизация принципов качества и требований к СМК | Quality Loop, Process Model 1994, СМК 2000/2008, отдельный процесс 2015 | [ISO 9000-1:1994, Figure 1](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11), [ISO N 544R, 2001](https://qualitybestpractices.files.wordpress.com/2008/10/iso_9000_2000_process_544r.pdf#page=2) |
| CIM / ARIS | Интеграция производства и информационных систем, архитектура предприятия | Цепочки процессов, функции, данные, события, формальная метамодель | [Scheer, 1990](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf), [Heft 80, 1991](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf) |
| BPR / BPM | Реинжиниринг, описание и улучшение деятельности предприятия | Business Process Modeling, модели ценности, цели, процессные модели | [Dhar, 1991](https://archive.nyu.edu/handle/2451/14399), [Adamo et al., 2025](https://doi.org/10.1017/S0269888925000049) |

**Различие уровней:** TQM, Lean, Six Sigma и Lean Six Sigma — управленческие подходы; SADT — методология анализа и проектирования; IDEF — семейство методов моделирования; ICOM — семантическая структура блока; ISO 9000 — семейство стандартов; SIPOC и Turtle Diagram — инструменты описания. Поэтому их нельзя считать равноправными альтернативными метамоделями.

#### Документированные пересечения направлений

| Пересечение | Свидетельство / границы вывода |
| --- | --- |
| Производственная экономика → CIM/ARIS | Шеер связывает факторы производства с Гутенбергом. [Heft 67, стр. 4](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=5) |
| SADT → экономическая информатика / ARIS | Шеер показывает блоки SADT и цитирует Ross–Schoman 1977. [Heft 67, стр. 37–38, 43](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=38) |
| SQC / Деминг ↔ японское TQC и TPS | Toyota параллельно развивала свою систему и училась статистическому менеджменту качества; Деминг не единственный источник TPS. [Toyota — TQM](https://www.toyota-global.com/company/history_of_toyota/75years/data/company_information/management_and_finances/management/tqm/change.html), [Toyota — TPS](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) |
| TPS → Lean | Lean описывает и обобщает практики TPS. [Krafcik, 1988](https://www.lean.org/downloads/MITSloan.pdf) |
| Lean + Six Sigma | Интеграция потока и снижения вариации. [ASQ, 2008](https://asq.org/quality-progress/articles/lean-six-sigmas-evolution?id=2cb056b05a4e4539811f701fe9848fd2) |
| Системный подход + процессный подход → ISO 9000:2015 | Объединение принципов, а не устранение системы. [ISO 9000:2015, §2.3.4](https://law.resource.org/pub/us/cfr/ibr/inc/iso/iso.9000.2015.pdf#page=12) |
| ER-моделирование → ARIS | В метамодели 1991 явно выбрана ER-модель. [Heft 80, §4.1, Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30) |

Нет доказательства единой цепочки TQM → SADT → ARIS → ISO: линии частично независимы, с пересечениями и общими понятиями.

### 6.2. Хронология по годам

| Год / период | Автор / организация | Событие | Направление и источник |
| --- | --- | --- | --- |
| 1920-е–1931 | Walter Shewhart | Развитие статистического контроля качества; *Economic Control of Quality of Manufactured Product* | SPC/SQC [ASQ — Guru Guide](https://asq.org/quality-progress/articles/guru-guide?id=851d6f00e23044a58006d04e0df2df33) |
| 1939 | Walter Shewhart | Specification → Production → Inspection как повторяющийся цикл | SPC, предыстория PDSA [Shewhart, p. 45, репродукция](https://www.spcpress.com/pdf/12-days/L.%20%20Day%209%2015Feb22.pdf#page=7) |
| 1948–1950 | Norbert Wiener, Ludwig von Bertalanffy | Кибернетика и общая теория систем | Теоретические предпосылки [An Outline of General System Theory](https://doi.org/10.1093/bjps/I.2.134), [Process model by Wiener-Adler, 2015](https://btp.press.vgtu.lt/article/14453/download/pdf/#page=5) |
| 1950 | W. Edwards Deming | Production Viewed as a System, первое применение | Менеджмент качества [Out of the Crisis, Fig. 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-) |
| 1951 / 1961 | Armand Feigenbaum | Книга 1951 под названием Quality Control: Principles, Practice, and Administration; издание 1961 под названием Total Quality Control | TQC, предшественник TQM [ASQ, биография](https://asq.org/about-asq/honorary-members/feigenbaum), [ASQ — Total Quality, Total Commitment](https://asq.org/quality-progress/articles/total-quality-total-commitment?id=8952feb09f5a447bb58ac0865e030b9a) |
| Послевоенный период | Toyota, Taiichi Ohno | Развитие TPS на основании JIT и jidoka; корни принципов возникли раньше | TPS, позднее Lean [Toyota, история TPS](https://www.toyota-global.com/company/history_of_toyota/75years/data/automotive_business/production/system/change.html) |
| 1966 | Katz и Kahn | Модель открытой организации | Системный подход [Katz, 1980 о книге 1966](https://garfield.library.upenn.edu/classics1980/A1980JY55100001.pdf) |
| 1967 | S. Williams | Business Process Modeling Improves Administrative Control | Системная инженерия и BPM [The Complete Business Process Handbook](https://www.bpmhandbook.com/volume-1/table-of-content/phase-4-what-is-business-process-management/) |
| 1970 | Bartow Hodge | Применение замкнутой информационно-управляющей модели к бизнесу | Системная инженерия / управление [Modern Data, Fig. 1](https://archive.decromancer.ca/bitsavers.org/magazines/Modern_Data/Modern_Data_1970_05.pdf#page=84) |
| 1972–1973 | Douglas Ross, SofTech, Boeing | SADT, применение в AFCAM | Структурный анализ, самостоятельная методология [MIT — Ross](https://groups.csail.mit.edu/mac/users/dougross/icpphome/aut2a.htm), [FIPS 183 — History](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=47) |
| 1977 | Douglas Ross | Публикация четырёх семантических категорий SA (впоследствии ICOM) | SADT [Ross, 1977](https://doi.org/10.1109/TSE.1977.229900) |
| 1978 | IBM | Generic Process Model | Business Systems Planning [IBM, p. 32](https://bitsavers.org/pdf/ibm/generalInfo/GE20-0527-2_Information_Systems_Planning_Guide_Oct78.pdf#page=39) |
| 1979 | Philip Crosby | Quality Is Free; развитие профилактического менеджмента качества | Предыстория TQM [Книга Crosby](https://books.google.com/books?id=0RxtAAAAMAAJ) |
| 1981 | ICAM / SofTech | Первые руководства IDEF0, IDEF1, IDEF2 | IDEF [FIPS 183, §3 и §6](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=5) |
| 1982 | Deming | Quality, Productivity, and Competitive Position, p. 4 — схема по вторичному источнику | Менеджмент качества [Figure 4, ссылка на Deming 1982](https://digital.library.unt.edu/ark:/67531/metadc5571/m2/1/high_res_d/dissertation.pdf#page=35) |
| 1984 | A.-W. Scheer | Цепочки операций Vorgangsketten (ретроспективное свидетельство); интегрированная фабрика CIM | Экономическая информатика [Kurbel, стр. 12](https://api.pageplace.de/preview/DT0400.9783110701203_A42419694/preview-9783110701203_A42419694.pdf#page=24), [IWi-Heft 44, стр. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_44.pdf#page=3) |
| 1984–1985 | Crosby | Quality Without Tears и обучающий материал Quality Improvement Through Defect Prevention | Менеджмент качества [1984, книга](https://books.google.com/books/about/Quality_Without_Tears.html?id=RspzLpzfxe8C), [1985, ссылка в Moseley](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36) |
| 1986 | Deming | Out of the Crisis, Fig. 1 | Менеджмент качества [Глава 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-) |
| 1986–1987 | Bill Smith, Motorola | Введение концепции Six Sigma в 1986 и развёртывание первоначальной системы в 1987 | Six Sigma [Motorola](https://web.ist.utl.pt/ist11038/acad/gesQ/text/MotorolaSixSigma.pdf), [ASQ — Lean Six Sigma's Evolution](https://asq.org/quality-progress/articles/lean-six-sigmas-evolution?id=2cb056b05a4e4539811f701fe9848fd2) |
| 1987 | ISO | Первое семейство ISO 9000; Quality Loop в ISO 9004 | Стандарты качества [ISO 9004:1987, Figure](https://cdn.standards.iteh.ai/samples/16540/37c14e5befed48bfac6facbbcb9c53ed/ISO-9004-1987.pdf#page=7) |
| Июль 1988 | Scheer | Process chains, интегрирование данных и цепочка закупок | CIM / информационные системы [Heft 56, Fig. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf#page=5) |
| 1988 | John Krafcik | Triumph of the Lean Production System — опубликован термин lean production | Lean [MIT Sloan Management Review, Fall 1988](https://www.lean.org/downloads/MITSloan.pdf) |
| 1988–1990 | Philip Crosby Associates | Quality Work Group Education, применение Worksheet | TQM [Запись 1988/1989](https://www.uspto.report/copyright/registration/TX0003292921), [Purdy, 2005, о Workbook 1990](https://elsmar.com/elsmarqualityforum/threads/turtle-charts-anyone-have-a-work-instruction.13568/) |
| 1989 | Warren Moseley | Опубликована схема Process Model Кросби со ссылкой на пособие 1985 | TQM в программной инженерии [NASA, публикация 1989](https://ntrs.nasa.gov/citations/19900004649), [p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36) |
| Март 1990 | Scheer | Расширенная модель преобразования и прямое рассмотрение SADT | Экономическая информатика [Heft 67, Abb. A.I.01](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=4), [Abb. B.I.4.05](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=39) |
| 1990 | Womack, Jones, Roos | The Machine That Changed the World — распространение Lean | Lean [LEI — TPS](https://www.lean.org/lexicon-terms/toyota-production-system/) |
| 1991 | Scheer | Первое издание ARIS | Архитектура предприятия [Springer](https://link.springer.com/book/10.1007/978-3-642-97333-8) |
| Август 1991 | Keller, Kirsch, Nüttgens, Scheer | Prozeßmodell и Meta-Modell für die Prozeßmodellierung | ARIS / моделирование процессов [Heft 80, Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30) |
| 1991 | Vasant Dhar | A Value-Chain Based Process Model for Supporting Business Process Reengineering | BPR [NYU, 1991](https://archive.nyu.edu/handle/2451/14399) |
| Январь 1992 | Keller, Nüttgens, Scheer | Unternehmensprozeßmodell и формализация EPK | ARIS [Heft 89, стр. 15–16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft089.pdf#page=17) |
| 1993 | Reed et al. | Научная публикация о Process Model Worksheet Кросби | TQM [Journal of Medical Systems](https://doi.org/10.1007/BF01000583) |
| 1993 | Hammer, Champy; Davenport | Процесс, ориентированный на ценность; границы и последовательность действий | BPR [Hammer & Champy, цитата в IBM Research](https://dominoweb.draco.res.ibm.com/reports/rc23986.pdf#page=4), [Davenport, 1993, p. 21, цитата](https://link.springer.com/article/10.1007/s10796-017-9822-7) |
| 1993 | NIST | IDEF0 стандартизован как FIPS PUB 183 | Системная инженерия [FIPS 183, 1993](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) |
| 1994 | ISO | Отдельный Process Model, Figure 1; связи процессов Figure 2 | ISO [ISO 9000-1:1994, §4.6–4.7](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11) |
| 1995 | IDEF / DoD | Отчёт IDEF3; явное сокращение ICOM в Reader's Guide | Системная инженерия [IDEF3, 1995](https://www.idef.com/wp-content/uploads/2016/02/Idef3_fn.pdf), [ICOM, 1995](https://www.archives.gov/files/era/pdf/rmsc-19951006-dod-rm-function-and-information-models.pdf#page=55) |
| Конец 1990-х | Rother, Shook | Learning to See — распространение карт потоков создания ценности VSM, награда в 1999 | Lean [LEI — Learning to See](https://www.lean.org/store/book/learning-to-see/) |
| 2000–2002 | Pande et al., Conner | SIPOC в учебной литературе Six Sigma | Six Sigma [Pande et al., 2000](https://www.mheducation.com/highered/mhp/product/six-sigma-way-how-ge-motorola-other-top-companies-honing-their-performance.html), [Conner, 2002, Fig. 4-3](https://www.scribd.com/document/452719341/Conner-Gary-Six-Sigma-and-other-continuous-improvement-tools-for-the-small-shop-Society-of-Manufacturing-Engineers-2002) |
| 2000 | ISO; Eriksson и Penker | Процессная СМК; паттерны бизнес-моделирования | ISO и BPM [ISO 9001:2000, Figure 1](https://cdn.standards.iteh.ai/samples/18393/fe63816e006f42459aa70aa849448615/SIST-EN-ISO-9001-2000.pdf#page=11), [Generic Process Activity Diagram](https://citeseerx.ist.psu.edu/document?doi=41a229050c527604f3f0b544ccf728f84256ac75&repid=rep1&type=pdf#page=42) |
| 2000-е | Автомобильные аудиторы | Распространение Turtle Diagram при процессном аудите; к 2006 название опубликовано | ISO/TS 16949 [Quality Digest, June 2006](https://www.qualitydigest.com/static/magazine/june06/articles/03_article.shtml) |
| 2000-е | Предприятия и специалисты по качеству | Интеграция Lean и Six Sigma | Lean Six Sigma [ASQ — Lean Six Sigma's Evolution, 2008](https://asq.org/quality-progress/articles/lean-six-sigmas-evolution?id=2cb056b05a4e4539811f701fe9848fd2) |
| 2008 | ISO | Сохранение модели СМК | ISO [ISO 9001:2008, Fig. 1](https://cdn.standards.iteh.ai/samples/29116/5d51a7e6ac584a3bb9edf2aec4ad63e8/SIST-EN-ISO-9001-2008.pdf#page=12) |
| 2015 | ISO | Schematic representation of the elements of a single process | ISO [ISO 9001:2015, Fig. 1](https://i2.saiglobal.com/mpc2v/preview/783432844555.pdf?sku=865365_SAIG_NSAI_NSAI_2058210#page=14) |
| 2025 | Adamo et al. | Обобщение элементов и отношений метамоделей из 67 научных работ | BPM [A business process meta-model, Fig. 7–8](https://doi.org/10.1017/S0269888925000049) |

---

## 7. Сравнение метамоделей бизнес-процессов: год, элементы, назначение, источник

В таблице сопоставлены не графические обозначения, а концептуальные элементы. Даты относятся к первой подтверждённой публикации, свидетельству использования или заявленной исторической дате, что явно оговорено в каждой строке. Методологии SADT, IDEF и семантический блок ICOM выделены отдельно; не все строки являются самостоятельными формальными метамоделями в строгом смысле.

| Модель / концепция | Год | Основные элементы | Отличие / направление | Источник |
| --- | --- | --- | --- | --- |
| Цикл Шухарта | 1939 | Требования, производство, проверка, обратная связь | SPC; модель улучшения, а не структура отдельного бизнес-процесса | [Statistical Method from the Viewpoint of Quality Control, p. 45, воспроизведение](https://www.spcpress.com/pdf/12-days/L.%20%20Day%209%2015Feb22.pdf#page=7) |
| Кибернетическая модель преобразования | 1948 — кибернетика; 2015 — найденный рисунок Wiener-Adler | Вход, преобразование, выход, обратная связь | Теоретическая предпосылка бизнес-модели | [Wiener-Adler, 2015, Fig. 2](https://btp.press.vgtu.lt/article/14453/download/pdf/#page=5) |
| Деминг | 1950 — показ; 1982 — ссылка на публикацию; 1986 — оригинальный рисунок в книге | Поставщики, ресурсы, производство, потребители, исследования и обратная связь | Модель производственной системы, пересечение SQC, TQC/TQM и TPS/Lean | [Out of the Crisis, Fig. 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-the-crisis---mit-press--2011-) |
| Кац и Кан | 1966 | Среда, вход, преобразование, выход, обратная связь | Открытая организация | [The Social Psychology of Organizations — авторская ретроспектива](https://garfield.library.upenn.edu/classics1980/A1980JY55100001.pdf) |
| Ходж | 1970 | Ресурсы, действия, результат, цель, контроль, обратная связь | Кибернетический подход к бизнесу | [Modern Data, May 1970, Fig. 1](https://archive.decromancer.ca/bitsavers.org/magazines/Modern_Data/Modern_Data_1970_05.pdf#page=84) |
| SADT | 1972 — разработка; 1977 — публикация | Функции, данные, отношения, иерархия; четыре вида стрелок | Методология структурного анализа | [Ross, 1977](https://doi.org/10.1109/TSE.1977.229900), [FIPS 183, A.1](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=47) |
| ICOM | 1977 — категории; 1993 — формализация; 1995 — найденная расшифровка сокращения | Input, Control, Output, Mechanism + функциональный блок | Семантический каркас функции | [Ross, 1977](https://doi.org/10.1109/TSE.1977.229900), [DoD Reader's Guide](https://www.archives.gov/files/era/pdf/rmsc-19951006-dod-rm-function-and-information-models.pdf#page=55) |
| IBM BSP | 1978 | Требования, обеспечение, спрос, управление, администрирование | Обобщённая модель процессов бизнеса | [Generic Process Model, p. 32](https://bitsavers.org/pdf/ibm/generalInfo/GE20-0527-2_Information_Systems_Planning_Guide_Oct78.pdf#page=39) |
| IDEF0 | 1981; 1993 — FIPS | Функциональный блок, ICOM, иерархия, контекст, интерфейсы | Формальный язык функционального моделирования | [FIPS 183, §3, Appendix A.3.1, Fig. A1](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=49) |
| IDEF (семейство) | 1981 — первоначальная версия | Функции, информация, динамика; позднее дополнительные аспекты | Семейство методов, не одна метамодель | [Bravoco & Yadav, 1985](https://doi.org/10.1016/0166-3615(85)90002-8) |
| Кросби Process Model | 1985 — ссылка; 1989 — опубликованный рисунок | Вход клиента, внутренние действия, принятый клиентом выход, стандарты, процедуры, оборудование, обучение | Качество и предупреждение дефектов | [Moseley, 1989, p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36) |
| ISO Quality Loop | 1987 | Маркетинг, проектирование, изготовление, поставка, эксплуатация, сервис, утилизация | Цикл качества продукции | [ISO 9004:1987, Figure — Quality loop](https://cdn.standards.iteh.ai/samples/16540/37c14e5befed48bfac6facbbcb9c53ed/ISO-9004-1987.pdf#page=7) |
| Кросби Worksheet | 1988–1990 — учебные материалы; 1993 — статья | Поставщики, входы, требования, действия и границы, выходы, клиенты, стандарты, средства, знания | Рабочая форма TQM | [Reed et al., 1993, Fig. 1](https://doi.org/10.1007/BF01000583) |
| Шеер | 1990 | Событие, материал, преобразование информации и материалов, новое событие и материал, управление, исполнители, подразделения, ресурсы | Обобщённая модель отдельной операции | [Abb. A.I.01](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=4) |
| Keller, Kirsch, Nüttgens, Scheer | 1991 | Функция, событие, информационный объект, модель данных, входы/выходы, связи | Формальная ER-метамодель | [Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30) |
| Хаммер и Чампи | 1993 | Вход, действия, выход, ценность | BPR, ценность для клиента | [IBM Research, цитата из Hammer & Champy, 1993](https://dominoweb.draco.res.ibm.com/reports/rc23986.pdf#page=4) |
| Давенпорт | 1993 | Вход, порядок действий, начало, конец, выход | BPR, пространственно-временная структура | [Davenport, p. 21, цитата](https://link.springer.com/article/10.1007/s10796-017-9822-7) |
| ISO 9000-1 Process Model | 1994 | Вход, добавляющее ценность преобразование, людские и иные ресурсы, выход, измерения | Стандартная модель отдельного процесса | [§4.6, Figure 1](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11) |
| IDEF3 | 1995 — отчёт | Действия, предшествование, сценарии, состояния объектов | Описание поведения и порядка | [IDEF3 Process Description Capture Method](https://www.idef.com/wp-content/uploads/2016/02/Idef3_fn.pdf) |
| SIPOC | 2000–2002 — датированная литература; более раннее происхождение спорно | Поставщик, вход, процесс, выход, клиент | TQM / Six Sigma / Lean, границы | [Pande et al., 2000, цит. Elfiki, 2014](https://www2.uwstout.edu/content/lib/thesis/2014/2014elfikim.pdf#page=26), [Conner, 2002, Fig. 4-3](https://www.scribd.com/document/452719341/Conner-Gary-Six-Sigma-and-other-continuous-improvement-tools-for-the-small-shop-Society-of-Manufacturing-Engineers-2002) |
| Turtle Diagram | 1979 — гипотеза о компонентах; 2006 — свидетельство названия | Вход, процесс, выход, люди, средства, методы, показатели | Процессное описание и аудит | [Integrating an ISO 30401-compliant Knowledge Management System, 2025, Fig. 4](https://pfia2025.u-bourgogne.fr/conferences/apia/Articles/Integrating%20an%20ISO%2030401-compliant%20Knowledge%20Management%20System%20with%20the%20processes%20of%20an%20Integrated%20Management%20System.pdf#page=2), [Quality Digest, 2006](https://www.qualitydigest.com/static/magazine/june06/articles/03_article.shtml) |
| ISO 9001 | 2000; 2008 | Требования, создание продукции, ресурсы, руководство, измерение, удовлетворённость | СМК как сеть процессов | [ISO 9001:2000, Fig. 1](https://cdn.standards.iteh.ai/samples/18393/fe63816e006f42459aa70aa849448615/SIST-EN-ISO-9001-2000.pdf#page=11), [ISO 9001:2008, Fig. 1](https://cdn.standards.iteh.ai/samples/29116/5d51a7e6ac584a3bb9edf2aec4ad63e8/SIST-EN-ISO-9001-2008.pdf#page=12) |
| Eriksson–Penker | 2000 | Цель, входы, выходы, средства, управление, события | Расширенный паттерн BPM | [Generic Process Activity Diagram, Figure 3-1](https://citeseerx.ist.psu.edu/document?doi=41a229050c527604f3f0b544ccf728f84256ac75&repid=rep1&type=pdf#page=42) |
| IPO | Первая дата не установлена; проверяемые модели преобразования описаны как минимум в ISO 1994 | Вход, преобразование, выход | Самая простая абстракция | [Open University, §3.1, Fig. 1](https://www.open.edu/openlearn/mod/oucontent/view.php?id=20293&section=3.1), [ISO 9000-1:1994, Fig. 1](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11) |
| Work System Framework | 2006 — издание, 2013 — развитие теории | Потребители, продукты, процессы, участники, информация, технологии, среда, стратегия, инфраструктура | Рабочая система организации | [Alter, Figure 1, Table 1](https://www.jite.org/documents/Vol11/JITEv11IIP_Articles.pdf#page=4) |
| ISO 9001:2015 | 2015 | Источники входов, входы, деятельность, выходы, получатели, контроль | Отдельный процесс в СМК | [§0.3.1, Figure 1](https://i2.saiglobal.com/mpc2v/preview/783432844555.pdf?sku=865365_SAIG_NSAI_NSAI_2058210#page=14) |
| Adamo et al. | 2025 | Действия, события, данные, ресурсы, роли, цели, отношения | Формальная многоперспективная метамодель | [A business process meta-model, Fig. 7–8](https://doi.org/10.1017/S0269888925000049) |

### 7.1. Обобщение структуры бизнес-процесса

![Обобщённая метамодель](images3/general_metamodel.png)

*Рисунок 23 — Авторский синтез моделей IPO, SADT/ICOM, Кросби, SIPOC, Деминга и ISO.*

Базовая часть — вход, преобразование, выход. Расширения: управление и средства выполнения (ICOM), внешние поставщики и потребители (SIPOC), требования, стандарты и знания (Кросби), ценность для клиента (Хаммер и Чампи), границы и внутренние действия (Давенпорт), измерение и обратная связь (Деминг, ISO). Источники: [ICOM, Figure A1](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf#page=49), [Crosby, Process Model в Moseley, p. 36](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36), [ASQ — SIPOC](https://asq.org/quality-resources/sipoc), [ISO 9000-1:1994, Fig. 1](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11), [ISO 9001:2015, Fig. 1](https://i2.saiglobal.com/mpc2v/preview/783432844555.pdf?sku=865365_SAIG_NSAI_NSAI_2058210#page=14).

Это авторская концептуальная реконструкция, а не доказанная общепринятая формальная метамодель. Научный обзор 2025 года подчёркивает отсутствие единого согласованного метамоделя бизнес-процессов. [Adamo et al., 2025, Abstract и §5](https://doi.org/10.1017/S0269888925000049).

## 8. Итоговый вывод и проверяемые ограничения

1. **Деминг:** 1950 — первое представление, 1982 — наиболее ранняя обнаруженная ссылка на печатную схему; 1986 — доступный авторский рисунок с подписью. Первую публикацию схемы именно в 1950 году доказать не удалось. [Deming, Out of the Crisis, ch. 1, Fig. 1](https://studylib.net/doc/27619640/deming--w.-edwards---out-of-crisis---mit-press--2011-), [UNT, Fig. 4, источник Deming 1982, p. 4](https://digital.library.unt.edu/ark:/67531/metadc5571/m2/1/high_res_d/dissertation.pdf#page=35).
2. **ISO:** модель отдельного процесса с прямым названием Process model существовала как минимум в ISO 9000-1:1994, а Quality Loop — в ISO 9004:1987. В 2000 году процессный подход становится основой структуры ISO 9001. Модель отдельного процесса 2015 года — дальнейшее развитие. [ISO 9000-1:1994, §4.6, Fig. 1](https://cdn.standards.iteh.ai/samples/16530/6907be09491f4bbca5ef8f4ecbba02d9/ISO-9000-1-1994.pdf#page=11).
3. **Кросби:** найден конкретный рисунок Process Model в NASA-CR-180499, опубликованном в 1989 году, со ссылкой на учебный материал 1985 года. Оригинал пособия 1985 года не проверен. [Moseley, 1989, p. 36, сноска 1](https://ntrs.nasa.gov/api/citations/19900004649/downloads/19900004649.pdf#page=36).
4. **Worksheet:** подтверждено внедрение в 1990 и наличие Figure 1 в статье 1993 года. Корпоративный учебный продукт имеет библиографические даты 1988–1989; точный состав и первое издание рабочего листа требуют дальнейшей проверки. [Reed et al., 1993, Fig. 1](https://doi.org/10.1007/BF01000583).
5. **SIPOC и Turtle Diagram:** можно обоснованно говорить о структурной преемственности идей Кросби, но авторство названий, первое употребление SIPOC и первое появление именно рисунка черепахи не доказаны. [Сообщение Purdy, 2005](https://elsmar.com/elsmarqualityforum/threads/turtle-charts-anyone-have-a-work-instruction.13568/), [ASQ — SIPOC](https://asq.org/quality-resources/sipoc).
6. **SADT, ICOM, IDEF:** SADT — отдельная методология системной инженерии; ICOM — её семантическая структура функции, закреплённая в IDEF0; IDEF — семейство методов. Это не ветви Six Sigma, Lean или TQM. [Ross, 1977 — SADT](https://doi.org/10.1109/TSE.1977.229900), [FIPS 183 — IDEF0](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf).
7. **Process Model как термин:** в 1967 подтверждена библиографическая ссылка на Business Process Modeling, в 1978 — непосредственно Generic Process Model в IBM. Абсолютное первенство пока не установлено. [IBM BSP, 1978, Chapter 6, Generic Process Model](https://bitsavers.org/pdf/ibm/generalInfo/GE20-0527-2_Information_Systems_Planning_Guide_Oct78.pdf#page=39).

8. **Шеер:** март 1990 — ранняя концептуальная схема, август 1991 — явно названное Prozeßmodell и рисунок формальной метамодели. [Heft 67, Abb. A.I.01](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf#page=4), [Heft 80, Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf#page=30).

Все реконструкции изображений в документе локальны, источники оригинальных рисунков или их доступных воспроизведений указаны рядом. Прямые цитаты в переводе не заменяют ссылки на первоисточник.
