## 1
Учение Уильяма Эдвардса Деминга лежит в основе бережливого производства (Lean) — именно его лекции в послевоенной Японии вдохновили инженеров Toyota на создание своей производственной системы (TPS), из которой позже вырос Lean.
Однако ты его показал как TQM. Может быть нужно скорректировать "Три направления и пересечения" и явно показать пересечения. Покажи, когда стандарты TQM \ СМК перестали основываться на системном подходе (организация как система) и те же принципы переименовали в процессный подход. 
Может быть направлений было не три и более? И были явные пересечения? Сделай более подробную хронологию. 

Покажи ранние работы процессора Шеера (АРИС) - может быть там уже использовались Process Model?

Также неясно, как в Quality Is Free: The Art of Making Quality Certain, McGraw-Hill была формализована Process Model. Приведи цитаты и перевод из 1979 или 1980 издания.

Также сделай .md и images3

---

Нашёл первичные работы Августа-Вильгельма Шеера (August-Wilhelm Scheer), опубликованные **до января 1992 года**. Причём работа 1990 года особенно интересна для исследования именно метамоделей бизнес-процессов, а не нотаций их представления.

## **1. Март 1990 года — модель процесса Шеера**

**Автор:** August-Wilhelm Scheer (без соавторов).

**Публикация:** *Modellierung betriebswirtschaftlicher Informationssysteme (Teil 1: Logisches Informationsmodell)* — «Моделирование информационных систем предприятия. Часть 1. Логическая информационная модель».

Институт экономической информатики Саарского университета, IWi-Heft № 67, март 1990 года. [Оригинал публикации](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com), [официальный архив университета](https://www.uni-saarland.de/lehrstuhl/loos/publikationen/iwi-hefte-arbeitsberichte.html?utm_source=chatgpt.com).

### **Определение процесса**

Раздел A.I. *Beschreibungsgegenstand* — «Предмет описания», стр. 2.

**Цитата:**

> Ein Vorgang (Funktion) wandelt Input in Output um.

**Перевод:**

> Операция (функция) преобразует вход в выход.

[Шеер, 1990, раздел A.I., стр. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=3).

### **Обобщённая модель процесса**

На странице 3 представлены две принципиальные схемы:

- **Abb. A.I.01** — преобразование материалов и информации.
- **Abb. A.I.02** — преобразование информации.

*Реконструкция схемы с переводом на русский язык.* [Оригинальный рисунок Abb. A.I.01, стр. 3](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=4).

| Элемент модели Шеера        | Значение                                     |
| --------------------------- | -------------------------------------------- |
| Ereignis                    | Инициирующее событие                         |
| Material                    | Входной материал                             |
| Vorgang                     | Операция, процесс                            |
| Informationsumwandlung      | Преобразование информации                    |
| Materialumwandlung          | Преобразование материалов                    |
| Umweltzustände              | Состояния внешней среды, управляющие условия |
| Mitarbeiter                 | Сотрудники                                   |
| Organisationseinheit        | Организационная единица                      |
| Betriebsmittel / Ressourcen | Средства производства, ресурсы               |
| Neues Ereignis              | Новое событие                                |
| Verändertes Material        | Преобразованный материал                     |

[Шеер, 1990, рисунки A.I.01 и A.I.02, стр. 3–4](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=4).

Фактически это уже расширенная метамодель **Input — Transformation — Output**, в которой дополнительно присутствуют ресурсы, управление, исполнители, организационная структура и события.

### **На каких источниках Шеер основывался?**

Особенно важно, что на странице 4 Шеер прямо ссылается на **теорию производственных факторов Эриха Гутенберга (Erich Gutenberg)**.

Материалы, сотрудники и средства производства соотносятся у него с производственными факторами Гутенберга. Дополнительно Шеер вводит информацию о состояниях среды и событиях, инициирующих операции. [Шеер, 1990, стр. 4](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=5).

Это позволяет установить документально подтверждённую связь между экономической теорией производства и формированием модели процесса Шеера.

### **Связь Шеера с SADT — документально подтверждена**

В той же публикации за март 1990 года Шеер непосредственно рассматривает SADT.

На странице 38, в рисунке **Abb. B.I.4.05 — SADT**, представлены:

- Aktivitätsbox — блок активности;
- Datenbox — блок данных;
- Eingabedaten — входные данные;
- Ausgabedaten — выходные данные;
- Steuerungsdaten — управляющие данные;
- Mechanismus — механизм выполнения.

[Шеер, 1990, оригинальная схема SADT, стр. 38](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=39).

Более того, в библиографии Шеер указывает конкретную работу:

**Douglas T. Ross, Kenneth E. Schoman.** *Structured Analysis for Requirements Definition*. IEEE Transactions on Software Engineering, 1977, pp. 6–15. [Оригинальная публикация](https://doi.org/10.1109/TSE.1977.229899?utm_source=chatgpt.com), [библиография Шеера, стр. 43](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_Nr._67.pdf?utm_source=chatgpt.com#page=44).

Таким образом, можно документально установить пересечение направлений SADT и ARIS, хотя сводить всё происхождение ARIS исключительно к SADT было бы неправильно.

## **2. Август 1991 года — Process Model и формальная метамодель процесса**

**Авторы:** G. Keller, J. Kirsch, M. Nüttgens, A.-W. Scheer.

**Публикация:** *Informationsmodellierung in der Fertigungssteuerung* — «Информационное моделирование в управлении производством», IWi-Heft № 80, август 1991 года. [Полный оригинал публикации](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com).

Здесь уже непосредственно используется немецкий термин **Prozeßmodell — Process Model**.

### **Определение Process Model**

Раздел 2.3.3 — *Das Prozeßmodell*, стр. 11.

**Цитата:**

> Das Prozeßmodell enthält welche Ereignisse welche Funktionen auslösen und welche Ereignisse von welchen Funktionen erzeugt werden.

**Перевод:**

> Модель процесса содержит сведения о том, какие события инициируют какие функции и какие события создаются какими функциями.

[Оригинал, раздел 2.3.3, стр. 11](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=13).

### **Оригинальные схемы публикации**

| Рисунок      | Название                                   | Источник                                                                                                                                               |
| ------------ | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Abb. 8       | Одномерная модель процесса                 | [Стр. 12](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=14)    |
| Abb. 9       | Двумерная модель процесса                  | [Стр. 14](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=16)    |
| Abb. 15a–15c | Модель процесса регистрации заказа         | [Стр. 24–26](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=26) |
| **Abb. 16**  | **Метамодель для моделирования процессов** | [Стр. 28](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=30)    |

Рисунок 16 представляет особую ценность для нашего исследования, поскольку это уже **формальная ER-метамодель**, определяющая сущности и отношения, из которых строятся модели процессов.

В неё входят функции, события, информационные объекты, входы, выходы, иерархия функций и модели данных. [Раздел 4.1 — Meta-Modell, Abb. 16](https://www.bwl.uni-hamburg.de/harcis/01-zentrum/01-team/chair/markus-nuettgens/publikationen/heft080.pdf?utm_source=chatgpt.com#page=30).

## **3. Ещё более ранние работы Шеера — 1984–1989 годы**

| Год           | Публикация                                                                                                                                                                                                                       | Значение для исследования                                                     |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **1984**      | [EDV-orientierte Betriebswirtschaftslehre](https://link.springer.com/book/10.1007/978-3-662-02436-2?utm_source=chatgpt.com)                                                                                                      | Цепочки операций — Vorgangsketten                                             |
| **1984**      | [Schnittstellen zwischen betriebswirtschaftlicher und technischer Datenverarbeitung in der Fabrik der Zukunft](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_44.pdf?utm_source=chatgpt.com) | Интеграция проектирования, планирования и производства                        |
| **1988**      | [CIM Computer Integrated Manufacturing](https://link.springer.com/book/10.1007/978-3-642-97105-1?utm_source=chatgpt.com)                                                                                                         | Интеграция различных областей деятельности предприятия через цепочки операций |
| **Июль 1988** | [Enterprise wide Data Model as a Basis for Integrated Information Systems](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf?utm_source=chatgpt.com)                                     | Англоязычное описание цепочек процессов предприятия                           |
| **1989**      | [Enterprise-Wide Data Modelling — сведения о первом издании](https://link.springer.com/book/10.1007/978-3-642-79142-0?utm_source=chatgpt.com)                                                                                    | Интегрированная информационная модель предприятия                             |
| **1991**      | [Architektur integrierter Informationssysteme](https://link.springer.com/book/10.1007/978-3-642-97333-8?utm_source=chatgpt.com)                                                                                                  | Первое издание книги, посвящённой архитектуре ARIS                            |

### **1984 год — Vorgangsketten**

Профессор Карл Курбель указывает, что Шеер популяризировал процессный взгляд на предприятие в Германии ещё в 1984 году, первоначально используя название *Vorgangsketten* — «цепочки операций».

Курбель ссылается непосредственно на страницы 21 и далее книги Шеера 1984 года. [Kurbel, глава 1, стр. 12](https://api.pageplace.de/preview/DT0400.9783110701203_A42419694/preview-9783110701203_A42419694.pdf?utm_source=chatgpt.com#page=24).

Однако проверить эти страницы первого издания Шеера напрямую пока не удалось.

### **Июль 1988 года — англоязычная работа Шеера**

В работе *Enterprise wide Data Model (EDM) as a Basis for Integrated Information Systems* Шеер уже рассматривает операционные процессы предприятия.

**Цитата:**

> This approach concentrates on the operative processes of an enterprise.

**Перевод:**

> Этот подход сосредоточен на операционных процессах предприятия.

[Шеер, 1988, раздел A — Integrated Information Systems, стр. 1](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf?utm_source=chatgpt.com#page=3).

В этой же работе представлены:

- **Figure 1 — Integrated information systems: horizontal and vertical data integration.** [Рисунок, стр. 2](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf?utm_source=chatgpt.com#page=4).
- **Figure 2 — Process chain for purchasing.** Цепочка процесса закупок, объединяющая несколько подразделений предприятия. [Рисунок, стр. 3](https://www.uni-saarland.de/fileadmin/upload/lehrstuhl/loos/ALT/IWi-Hefte/IWi_Heft_56.pdf?utm_source=chatgpt.com#page=5).

## **4. Уточнённая хронология развития моделей Шеера**

| Год         | Этап                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------- |
| 1984        | Vorgangsketten — цепочки операций                                                            |
| 1988        | Process chains — цепочки процессов предприятия                                               |
| 1990        | Обобщённая модель процесса: входы, преобразование, выходы, управление, исполнители и ресурсы |
| 1990        | Прямое рассмотрение SADT и обращение к теории Гутенберга                                     |
| 1991        | Архитектура ARIS                                                                             |
| Август 1991 | Prozeßmodell — модель процесса                                                               |
| Август 1991 | Meta-Modell für die Prozeßmodellierung — формальная метамодель                               |
| Январь 1992 | Дальнейшая формализация событийного моделирования EPK                                        |

**Главный вывод:** историю модели процесса Шеера следует отсчитывать как минимум с 1990 года, а историю его процессного подхода — с 1984 года. Прямое употребление немецкого эквивалента термина Process Model и публикация формальной метамодели доказаны для августа 1991 года. Употребление именно английского словосочетания *Process Model* у Шеера до 1992 года пока не подтверждено.

## **5. Обновлённый Markdown-файл**

Обновил также предыдущую редакцию исследования:

- ранние работы Шеера;
- связь ARIS с SADT и теорией Гутенберга;
- пересечения Деминга, TQM, TPS и Lean;
- переход от системного к процессному подходу в ISO;
- проверку публикации Кросби 1979 года;
- хронологию и сравнительную таблицу метамоделей.

Полный текст издания Кросби 1980 года пока не проверен, поэтому не стал приписывать ему неподтверждённые цитаты или схемы.


