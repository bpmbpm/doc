# Intentional
https://github.com/ontologyportal/sumo/blob/master/Merge.kif строка 111 63
## 1 

```
(subclass IntentionalProcess Process)

(documentation IntentionalProcess EnglishWrittenLanguage "A &%Process that has a specific
purpose for the &%AutonomousAgent who performs it.")

(=>
  (and
    (instance ?PROC IntentionalProcess)
    (agent ?PROC ?AGENT))
  (exists (?PURP)
    (hasPurposeForAgent ?PROC ?AGENT ?PURP)))

(=>
  (instance ?PROC IntentionalProcess)
  (exists (?AGENT)
    (and
      (instance ?AGENT CognitiveAgent)
      (agent ?PROC ?AGENT))))

(=>
  (and
    (instance ?PROC IntentionalProcess)
    (agent ?PROC ?HUMAN)
    (instance ?HUMAN Animal))
  (holdsDuring
    (WhenFn ?PROC)
    (attribute ?HUMAN Awake)))

(subclass IntentionalPsychologicalProcess IntentionalProcess)
(subclass IntentionalPsychologicalProcess ContentBearingProcess)
(subclass IntentionalPsychologicalProcess PsychologicalProcess)

(documentation IntentionalPsychologicalProcess EnglishWrittenLanguage "An &%IntentionalProcess
is a process that can be realized entirely within the mind or brain of an &%Organism.
Thus,for example, &%Reasoning is a subclass of &%IntentionalPsychologicalProcess,
because one can reason simply by exercising one's mind/brain.  On the other
hand, &%RecreationOrExercise is not a subclass of &%IntentionalPsychologicalProcess,
because many instances of &%RecreationOrExercise necessarily have &%subProcesses
of &%BodyMotion.")

(subclass RecreationOrExercise IntentionalProcess)

```

Эти утверждения — из базового файла SUMO (`Merge.kif`); они описывают класс `IntentionalProcess` и его ближайших «родственников».

## 1. Иерархия: чем является класс

```
(subclass IntentionalProcess Process)
```

**Перевод:** «IntentionalProcess — подкласс Process».

Утверждение говорит, что всякий намеренный процесс — это процесс. В SUMO `Process` — это то, что происходит во времени, имеет начало и конец, может иметь подпроцессы (противопоставляется `Object` — сущностям, «существующим в пространстве»). Добавляя `IntentionalProcess` как подкласс, онтология утверждает: среди процессов есть особая разновидность — осознанные, целенаправленные действия.

## 2. Документация

```
(documentation IntentionalProcess EnglishWrittenLanguage "A &%Process that has a specific
purpose for the &%AutonomousAgent who performs it.")
```

**Перевод:** «Процесс, который имеет конкретную цель для автономного агента, выполняющего его».

Ключевые слова здесь:
- **`AutonomousAgent`** — класс SUMO для сущностей, способных «сама по себе» ставить цели и действовать (люди, животные, организации; в принципе — и программы).
- **`&%`** — маркер ссылки на термин онтологии, а не обычное слово.

То есть смысл класса задаётся не физикой процесса, а наличием *цели* у того, кто его совершает. Один и тот же телесный процесс может быть намеренным или нет — зависит от того, есть ли у агента цель.

## 3. Аксиома о цели (hasPurposeForAgent)

```
(=>
  (and
    (instance ?PROC IntentionalProcess)
    (agent ?PROC ?AGENT))
  (exists (?PURP)
    (hasPurposeForAgent ?PROC ?AGENT ?PURP)))
```

**Перевод:** «Если `?PROC` — намеренный процесс и его агентом является `?AGENT`, то существует такая цель `?PURP`, что процесс имеет эту цель для агента».

Синтаксис SUMO: `(=> A B)` — импликация «если A, то B», `(and ...)` — конъюнкция, `(exists (?X) ...)` — квантор существования «существует такой ?X, что...».

Что даёт эта аксиома: она **формализует слово «специфическая цель»** из документации. Не просто «у процесса есть агент», а «у любого намеренного процесса, для которого указан агент, гарантированно найдётся цель, привязанная именно к этому агенту». Небольшая оговорка: в актуальном `Merge.kif` порядок аргументов отношения другой — `(hasPurposeForAgent ?PROC ?PURP ?AGENT)`, то есть второй аргумент — сама цель (формула), третий — агент. В вашем фрагменте цель и агент переставлены; логика та же, но с каноническим порядком формула согласуется с декларацией отношения в SUMO.

Кстати, заметьте деталь: аксиома срабатывает **только если агент уже указан** (`agent ?PROC ?AGENT` в посылке). Наличие же самого агента гарантируется следующей аксиомой.

## 4. Аксиома о том, что у процесса всегда есть агент-когнитивец

```
(=>
  (instance ?PROC IntentionalProcess)
  (exists (?AGENT)
    (and
      (instance ?AGENT CognitiveAgent)
      (agent ?PROC ?AGENT))))
```

**Перевод:** «Если `?PROC` — намеренный процесс, то существует такой агент `?AGENT`, что `?AGENT` — когнитивный агент и именно он является агентом процесса».

Это, пожалуй, самая содержательная аксиома блока: она делает агента **обязательным**, а не факультативным. Любое намеренное событие в SUMO не может быть «бессубъектным»: у него всегда есть кто-то из класса `CognitiveAgent` — сущности с восприятием, памятью, языком и способностью рассуждать (люди, животные; организации — спорный случай, о нём ниже).

Отсюда следствие: падение камня или рост дерева *не могут* быть намеренными процессами — им нечем «играть роль агента». И наоборот, намеренным не может быть процесс, у которого субъектом выступает неживой объект.

## 5. Аксиома о бодрствовании

```
(=>
  (and
    (instance ?PROC IntentionalProcess)
    (agent ?PROC ?HUMAN)
    (instance ?HUMAN Animal))
  (holdsDuring
    (WhenFn ?PROC)
    (attribute ?HUMAN Awake)))
```

**Перевод:** «Если `?PROC` — намеренный процесс, его агентом является `?HUMAN` и `?HUMAN` — животное, то на всём промежутке времени, когда происходит процесс, человек обладает атрибутом „бодрствует“».

Разбор механики:
- **`(WhenFn ?PROC)`** — встроенная функция времени: возвращает интервал существования процесса.
- **`(holdsDuring T F)`** — формула `F` истинна на всём интервале `T`. Здесь это `Awake` на всём интервале процесса.

Смысл: агент не может совершать намеренное действие во сне. Логическая сила в том, что интервал берётся **целиком** — бодрствование должно держаться с начала до конца процесса. Поэтому сон — не `IntentionalProcess`, а ходьба во сне не попала бы сюда. Ограничение `instance ?HUMAN Animal` нужно, чтобы аксиома не растянулась на агентов, для которых «бодрствование» — неопределённое понятие (например, на программы или организации).

## 6. IntentionalPsychologicalProcess и его наследование

```
(subclass IntentionalPsychologicalProcess IntentionalProcess)
(subclass IntentionalPsychologicalProcess ContentBearingProcess)
(subclass IntentionalPsychologicalProcess PsychologicalProcess)
```

**Перевод:** «IntentionalPsychologicalProcess — подкласс IntentionalProcess, подкласс ContentBearingProcess и подкласс PsychologicalProcess».

Класс определяется через **тройное наследование**, и каждая ветка несёт свой смысл:
- через `IntentionalProcess` — у процесса есть цель;
- через `ContentBearingProcess` — процесс несёт содержание (информацию, смысл, «о чём-то»);
- через `PsychologicalProcess` — он психический, т. е. происходит на уровне психики/мозга.

Пример класса с тремя родителями сразу — типичный приём SUMO: многомерная классификация вместо единственного «правильного» родителя.

## 7. Документация IntentionalPsychologicalProcess

```
(documentation IntentionalPsychologicalProcess EnglishWrittenLanguage "An &%IntentionalProcess
is a process that can be realized entirely within the mind or brain of an &%Organism.
Thus,for example, &%Reasoning is a subclass of &%IntentionalPsychologicalProcess,
because one can reason simply by exercising one's mind/brain.  On the other
hand, &%RecreationOrExercise is not a subclass of &%IntentionalPsychologicalProcess,
because many instances of &%RecreationOrExercise necessarily have &%subProcesses
of &%BodyMotion.")
```

**Перевод:** «Процесс, который может целиком реализовываться в уме или мозге организма. Так, например, Reasoning — подкласс IntentionalPsychologicalProcess, потому что рассуждать можно, просто работая своим умом/мозгом. С другой стороны, RecreationOrExercise — не подкласс IntentionalPsychologicalProcess, потому что многие примеры RecreationOrExercise обязательно имеют подпроцессы типа BodyMotion».

Здесь задан **критерий границы** между психическим и непсихическим намеренным действием:
- *Размышление* (`Reasoning`) проходит целиком «в голове» — телесного движения не требуется, поэтому оно психическое.
- *Отдых/физкультура* (`RecreationOrExercise`) в типичных случаях обязательно содержит подпроцессы движения тела (`BodyMotion`), т. е. не может быть реализовано одним лишь мозгом — значит, в психические процессы не попадает.

Заодно это пример рабочей методологии SUMO: граница между классами проводится не интуицией, а через проверяемое условие — наличие обязательных подпроцессов определённого типа.

## 8. RecreationOrExercise

```
(subclass RecreationOrExercise IntentionalProcess)
```

**Перевод:** «RecreationOrExercise — подкласс IntentionalProcess».

Замыкает пример из предыдущего пункта: физическая активность — намеренный процесс (у спортсмена есть цель — тренироваться, отдыхать), но не психический, потому что не обходится без телодвижений. Вместе с пунктом 7 эта строка выстраивает картину:

- `IntentionalProcess` — общий родитель для всех целенаправленных действий;
- `IntentionalPsychologicalProcess` — «умственные» из них;
- `RecreationOrExercise` — «телесные» из них; оба класса наследуют обязательность агента и цели, но различаются по тому, требует ли процесс тела.

## Общая картина

Вместе эти утверждения дают формальное определение «осознанного действия» в SUMO: **процесс, у которого обязательно есть когнитивный агент (аксиома 4), обязательно есть цель этого агента (аксиома 3), и во время совершения которого агент-человек бодрствует (аксиома 5)**. Дальше от этого класса расходятся ветки — умственные процессы, физическая активность, а также известные вам `Requesting` и другие социальные действия.

Если хотите, могу показать, как из этих аксиом логически выводятся следствия — например, почему не существует «намеренного процесса без агента» или что happens, если агентом назначить не-когнитивную сущность.

