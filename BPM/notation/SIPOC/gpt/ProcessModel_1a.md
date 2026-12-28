## 1
perplexity 

Найди, кто впервые использовал термин "Process Model" в каких публикациях, приведи цитаты с переводом. На основе каких источников появился термин. Если есть разные мнения, то приведи все. Все пояснения сопровождай ссылками, включая название главы или название рисунка (схемы).

вставь ссылки в текст в формате [текст](URL).
КОГДА Я ПИШУ «по ссылкам []()», ЭТО ЗНАЧИТ:

Я даю тебе ссылки в формате Markdown: [название](URL).

Ты должен использовать эти ссылки как источники и вставлять их В ТЕКСТ, а не только отдельным списком в конце.

Каждая ссылка должна стоять сразу после тезиса, который она подтверждает.

Формат ссылки в тексте строго такой: [краткое название](полный URL).

Ссылки должны быть обычным Markdown, а не HTML и не в блоке кода.

---

Достоверно установить, кто **первым** употребил термин "process model", мне не удалось. Источники, которые я нашёл, этого не фиксируют, а точной первой публикации в них нет. Ниже то, что в них подтверждается, и версии происхождения термина.

## Что подтверждают источники

**Версия 1: Ройс (1970), предтеча «моделей жизненного цикла».** Сомервилль пишет: «The initial life-cycle model [Royce 1970] is now termed the waterfall model» («Первоначальная модель жизненного цикла [Royce 1970] теперь называется каскадной моделью»), см. [Sommerville, Software Process Models](https://dl.acm.org/doi/pdf/10.1145/234313.234420?download=true). Он же связывает появление понятия жизненного цикла, или процесса, со сбоями крупных проектов 1960-х: «The failure of several high-profile software projects in the 1960s led to the notion of a software life-cycle or process» («Провал ряда громких проектов 1960-х привёл к понятию жизненного цикла, или процесса, ПО») ([там же](https://dl.acm.org/doi/pdf/10.1145/234313.234420?download=true)).

Сам Ройс слова «waterfall» не использовал. Название закрепилось из-за способа изображения процесса, то есть схемы (Fig. 2) в работе ([IJIEM, Fig. 2](https://www.ijiemjournal.uns.ac.rs/images/journal/volume1/ijiem_vol1_no4_4.pdf)). Скаккки подтверждает, что Ройс «originated the formulation of the software life cycle using the now familiar "waterfall" chart, displayed in Figure 1» («предложил формулировку жизненного цикла ПО в виде ставшей привычной каскадной схемы, Figure 1»), см. [Scacchi, Process Models in Software Engineering](https://ics.uci.edu/~wscacchi/Papers/SE-Encyc/Process-Models-SE-Encyc.pdf).

**Версия 2: Бом (1986–1988), спиральная модель.** Бом, по этой версии, впервые предложил спиральную модель в 1985–1986 годах, а статья вышла в 1988 году ([Boehm, A spiral model of software development and enhancement, IEEE Computer 21(5), 61–72](https://dl.acm.org/doi/pdf/10.1145/234313.234420?download=true)). Это была реакция на неэффективность каскадного «software development process model» ([NAP.edu, глава 5](https://www.nationalacademies.org/read/12823/chapter/5)). В статье Бом различает process model и сам софт ([LinkedIn-пересказ](https://www.linkedin.com/pulse/developing-sdlc-process-your-organization-andrew-wint)). Это вторичный источник, поэтому саму статью стоит проверить.

**Версия 3: Остервейл (1987), «процесс как программа».** Это не первое употребление термина, но поворотный момент. Статья «Software Processes are Software Too» (ICSE 9, Монтерей, 1987) предложила рассматривать процессы как программы ([Osterweil, Understanding process…, раздел 4](http://dl.acm.org/doi/pdf/10.1145/940071.940073?download=true)). Её называют «major milestone in process modelling» («важной вехой в моделировании процессов») ([Springer, гл. 23](https://link.springer.com/content/pdf/10.1007/978-0-387-34848-3_23.pdf)).

## Разные трактовки термина

Скаккки разделяет два понятия. Модели жизненного цикла линейны. Модели процесса, наоборот, часто «represent a networked sequence of activities, objects, transformations, and events» («представляют сетевую последовательность действий, объектов, преобразований и событий») ([Scacchi, раздел «What is a software process model?»](https://ics.uci.edu/~wscacchi/Papers/SE-Encyc/Process-Models-SE-Encyc.pdf)).

В японской школе термин использовали в названии работы Suzuki и Katayama «Meta-Operations in the Process Model HFSP…» ([Osterweil, ссылка ](http://dl.acm.org/doi/pdf/10.1145/940071.940073?download=true)).

Лихтер относит появление process models к 1970-м, когда задачи стали слишком сложны для одного программиста ([Lichter, раздел 2](https://swc.rwth-aachen.de/docs/2012_Lichter_JDCTA_SPI_Agile.pdf)).

Пока по первоисточникам надёжно прослеживается цепочка Royce 1970 → Boehm 1986–88 → Osterweil 1987. Чтобы найти самое раннее употребление, нужен поиск по архивам ACM и IEEE 1960–70-х годов. Могу продолжить поиск в этом направлении.



