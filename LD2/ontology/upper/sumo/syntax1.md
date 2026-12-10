## syntax
link
- https://github.com/ontologyportal/sumo/blob/master/Merge.kif
- https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/Intentional.md

## 1
Синтаксис онтологии SUMO: (=> A B)

Запись **(=> A B)** действительно встречается в контексте SUMO (Suggested Upper Merged Ontology), но важно сразу уточнить: это не собственный синтаксис самой онтологии, а особенность записи **аксиом** (утверждений о знаниях), которые в SUMO описывают связи между понятиями. [```1```](https://ryk-kypc2.narod.ru/ontotez.pdf)[```3```](https://repo.ssau.ru/jspui/bitstream/123456789/57212/1/978-5-7883-1758-8)

Разберу, что она значит. В логике и формальных языках стрелка `=>` обозначает **импликацию** (если ..., то ...). То есть `(=> A B)` читается как «если A, то B». В контексте SUMO это значит: для любого утверждения A, если A истинно, то B тоже должно быть истинно. Иными словами, A является **подклассом** (или субиндексом) B — то есть всякий раз, когда встречается A, с необходимостью следует и B.

Например, если в онтологии есть понятие `Человек` и `Профессия`, то аксиомой может служить `(=> Человек Profession) => Person`. Это значит: «Любой человек является личностью» (или, в более вольном переводе: «Если нечто — человек, то оно обладает профессией»).

## Как это работает на практике

Такие аксиомы позволяют строить логический вывод в системах, которые работают с SUMO. Механизмы автоматического доказательства теорем могут, опираясь на такие правила, выводить новые истинные утверждения и тем самым расширять или проверять знания в предметной области. [```1```](https://ryk-kypc2.narod.ru/ontotez.pdf)[```3```](https://repo.ssau.ru/jspui/bitstream/123456789/57212/1/978-5-7883-1758-8)

## Важное уточнение

При этом сама онтология SUMO чаще всего описывается не в префиксной логике с `=>`, а в более современных и удобных формализмах — например, в дескриптивной логике (OWL) или в рамках проекта SUO-KIF (специальный вариант Knowledge Interchange Format, адаптированный под SUMO). Запись `(=> A B)` — это скорее иллюстрация идеи, заложенной в аксиоматике, а не основной синтаксис самого проекта. [```3```](https://repo.ssau.ru/jspui/bitstream/123456789/57212/1/978-5-7883-1758-8)[```5```](https://ru.ruwiki.ru/wiki/%D0%9E%D0%BD%D1%82%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F_%28%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0%29)

Если вы работаете с SUMO и вам нужно выразить более сложные зависимости (например, эквивалентность или транзитивность), в рамках OWL или других стандартов есть свои конструкции — с `owl:equivalentClass`, `owl:transitive` и т.п.

## 1.1

Вы правы, и тут я в прошлом ответе напортачила: `(=> A B)` — это действительно синтаксис **SUO-KIF**, диалекта языка KIF, на котором и записан SUMO. Отдельного «синтаксиса SUMO» нет: SUMO — это содержимое (термины и аксиомы), а SUO-KIF — язык, на котором оно записано. Расхождение, которое я нарисовала между «синтаксисом SUMO» и «KIF», было искусственным. [```2```](https://publications.lib.chalmers.se/records/fulltext/116606.pdf)[```7```](https://www.academia.edu/61840904/Adimen_SUMO)

Теперь по конструкциям. SUO-KIF — это LISP-подобный язык исчисления предикатов первого порядка (плюс некоторые высшие порядки), где всё записывается в виде префиксных s-выражений.

## Термы и атомарные высказывания

Термы — константы (`Person`, `Human`), переменные (с обязательным префиксом `?`: `?X`, `?EVENT`) и выражения функций. Базовые утверждения — атомарные формулы вида `(предикат аргументы)`:

```lisp
(subclass Person Animal)              ; класс Person — подкласс Animal
(instance The82ndAirborne MilitaryUnit) ; конкретная вещь — экземпляр класса
(parent ?CHILD ?PARENT)               ; отношение parent между двумя объектами
```

По соглашению предикаты и отношения пишутся со строчной буквы, классы и константы — с заглавной. [```6```](http://ontolog.cim3.net/file/resource/reference/SIGMA-kee/suo-kif.pdf)

## Логические связки

В сам язык входят только операторы первого порядка: `and`, `or`, `not`, `=>` (импликация), `<=>` (эквивалентность), `forall`, `exists`, `equal`. [```3```](https://ceur-ws.org/Vol-257/07_Pease.pdf)

```lisp
(and (instance ?F Farmer) (instance ?T Tractor))   ; конъюнкция
(not (equal ?ITEM1 ?ITEM2))                        ; отрицание
(or (located ?X ?Y) (time ?X ?Y))                  ; дизъюнкция
```

Импликация `(=> a b)` логически эквивалентна `(or (not a) b)` — это одна и та же формула в нормальной форме. [```4```](https://github.com/ontologyportal/sumo/issues/391)

## Кванторы

```lisp
; «Все фермеры любят тракторы»
(forall (?F ?T)
  (=> (and (instance ?F Farmer) (instance ?T Tractor))
      (likes ?F ?T)))

; «Некоторый фермер любит некоторый трактор»
(exists (?F ?T)
  (and (instance ?F Farmer) (instance ?T Tractor)
       (likes ?F ?T)))
```

При этом явный `forall` необязателен: свободные переменные в формуле по умолчанию считаются универсально квантифицированными, так что то же утверждение можно записать короче, без внешнего `forall`. [```4```](https://github.com/ontologyportal/sumo/issues/391)[```6```](http://ontolog.cim3.net/file/resource/reference/SIGMA-kee/suo-kif.pdf)

## Метаданные отношений: `instance`, `subclass`, `domain`, `range`, `documentation`

SUMO сам описывает свои отношения через специальные мета-отношения — типы и арности задаются фактами:

```lisp
(instance instance BinaryPredicate)   ; instance — бинарное отношение
(domain instance 1 Entity)            ; 1-й аргумент instance — любой Entity
(domain instance 2 SetOrClass)        ; 2-й аргумент — класс
(instance subclass TransitiveRelation) ; subclass транзитивно
(documentation subclass EnglishLanguage
  "A relation stating that one class is more specific than another.")
```

Из таких метаданных выводятся свойства: например, аксиома «если `?REL` — `TransitiveRelation`, то из `(?REL ?A ?B)` и `(?REL ?B ?C)` следует `(?REL ?A ?C)`» работает для любого транзитивного отношения. [```9```](https://github.com/ontologyportal/sumo/issues/216)[```3```](https://ceur-ws.org/Vol-257/07_Pease.pdf)

## Типичные аксиомы SUMO

```lisp
; Наследование экземпляров через подклассы
(=> (and (subclass ?X ?Y) (instance ?Z ?X))
    (instance ?Z ?Y))

; Транзитивность subclass
(=> (and (subclass ?B ?A) (subclass ?C ?B))
    (subclass ?C ?A))

; Взаимоопределение двух понятий через <=>
(<=> (instance ?ABS Abstract)
     (not (exists (?POINT)
            (or (located ?ABS ?POINT) (time ?ABS ?POINT)))))
```

[```7```](https://www.academia.edu/61840904/Adimen_SUMO)

## Переменные в позиции предиката и функции

В SUO-KIF переменная может стоять на месте предиката — это даёт конструкции высших порядков:

```lisp
; обратные отношения: из inverse ?REL1 ?REL2 следует, что они зеркальны
(=> (inverse ?REL1 ?REL2)
    (forall (?INST1 ?INST2)
      (<=> (?REL1 ?INST1 ?INST2) (?REL2 ?INST2 ?INST1))))
```

[```3```](https://ceur-ws.org/Vol-257/07_Pease.pdf)

Функции применяются к термам и возвращают терм:

```lisp
(instance ?MURDER Murder)
(instance (WhenFn ?MURDER) TimeInterval)  ; WhenFn даёт интервал события
(equal (ListOrderFn ?LIST ?NUMBER) ?ITEM) ; доступ к элементу списка
```

[```5```](https://inariksit.github.io/cclaw-zettelkasten/sumo.html)[```7```](https://www.academia.edu/61840904/Adimen_SUMO)

## Документация

Каждый термин сопровождается человеческим описанием:

```lisp
(documentation Camera EnglishLanguage
  "A &%Device which is capable of &%Photographing.")
```

Символ `&%` — ссылка на термин из онтологии внутри текста описания. [```8```](https://www.researchgate.net/publication/216797292_Integrating_SUMO_and_OMDoc)

Итого: «словарь» SUMO — это термины и отношения вроде `subclass`, `instance`, `part`, `agent`, а вся «грамматика» — это SUO-KIF: `=>`, `<=>`, `forall`, `exists` и s-выражения. Если хотите, могу разобрать конкретный файл из дистрибутива SUMO (например, Merge.kif) — показать, как устроена реальная секция от начала до конца.



