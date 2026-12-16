процессно-ориентированные онтологии
## onto
- youtube [Онтология процессов vs. Онтология объектов](https://www.youtube.com/watch?v=Wsfk3BDbZNg) Процессуальные онтологии [TG] - https://bit.ly/3gEkgUR Андрей Лиман

## wiki
-  https://en.wikipedia.org/wiki/Object-oriented_ontology
-  https://en.wikipedia.org/wiki/Process_ontology

## also
- https://github.com/bpmbpm/doc/tree/main/LD2/BPM 
- https://github.com/bpmbpm/doc/tree/main/BPM/notation/VAD3onto
  - https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md

## 1
Эти формулировки относятся к онтологическому моделированию систем (скорее всего, это пересказ или модификация определений из Object-Process Methodology — OPM, стандарт ISO 19450, автор Дов Дори). [1] (https://en.wikipedia.org/wiki/Object_Process_Methodology), [2] (https://www.opmstudio.net/learn)
В OPM и смежных методологиях онтологического инжиниринга мир описывается через три базовые сущности, и именно так они разводятся по отношению ко времени: [1](https://en.wikipedia.org/wiki/Object_Process_Methodology), [2](https://www.opmstudio.net/learn)
1. Object (Объект): "anything that lasts for a time, but is not a Process" — сущность, которая существует (длится) во времени (например, Заказ, Автомобиль, Сервер). Оговорка «но не процесс» нужна, чтобы отделить статические носители от самих действий, которые тоже имеют длительность. [1](https://cscerqueira.com.br/wp-content/uploads/2025/05/2025AS761-02-OPM-Introduction.pdf), [2] (https://conceptualmodeling.org/er2003/slides/ER2003PT1Dori.pdf), [3] (https://study.com/academy/lesson/what-is-object-process-methodology.html), [4](https://beckassets.blob.core.windows.net/product/readingsample/245930/9783540654711_excerpt_001.pdf)
2. Process (Процесс): "anything that lasts for a time, but is not an Object" (или трансформатор объектов) — сущность, которая происходит во времени и меняет состояние объектов (создаёт, изменяет или уничтожает их), но сама при этом не является материальным или информационным объектом. [1](https://study.com/academy/lesson/what-is-object-process-methodology.html), [2] (https://cscerqueira.com.br/wp-content/uploads/2025/05/2025AS761-02-OPM-Introduction.pdf), [3](https://beckassets.blob.core.windows.net/product/readingsample/245930/9783540654711_excerpt_001.pdf)
3. State (Состояние): ситуация или условие, в котором объект находится в течение некоторого времени. [1](https://beckassets.blob.core.windows.net/product/readingsample/245930/9783540654711_excerpt_001.pdf), [2](https://study.com/academy/lesson/what-is-object-process-methodology.html)
Похожее разделение по критерию «длительности во времени» встречается также в формальных онтологиях верхнего уровня:
• BFO (Basic Formal Ontology): делит сущности на Continuants (то, что сохраняет идентичность во времени — объекты) и Occurrents (то, что разворачивается во времени — процессы).
• DOLCE: использует термины Endurants и Perdurants с тем же смыслом. [1](https://arxiv.org/pdf/2510.18040)

