## SUMO: IntentionalProcess vs NonintentionalProcess
https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1.md#error-nonintentional  
NonintentionalProcess - нет такого в
- в основном https://github.com/ontologyportal/sumo/blob/master/Merge.kif
- в https://github.com/ontologyportal/sumo/blob/master/engineering.kif

### 1
В SUMO есть класс NonintentionalProcess?

Короткий ответ: **нет, класса `NonintentionalProcess` в SUMO нет** — я проверила исходники (`Merge.kif`), такого термина там не объявлено. Роль «не-намеренных» процессов играет класс **`NaturalProcess`**.

В `Merge.kif` это выглядит так:

```
(subclass NaturalProcess Process)
(documentation NaturalProcess
  "A &%Process that occurs irrespective of the intentions of
   &%Humans or &%Animals.")
(subclass BiologicalProcess NaturalProcess)
```

То есть `NaturalProcess` — подкласс `Process`, определённый как процесс, который происходит независимо от намерений людей и животных. В актуальной версии онтологии этот класс жив и активно используется: например, `MechanicalProcess`, `ElectricalProcess` и `Resonance` определены как подклассы `NaturalProcess`. [```34```](https://ontologyportal.com/SUMOhistory/SUMO1.16.txt)[```6```](https://github.com/ontologyportal/sumo/blob/master/engineering.kif)

Пара нюансов:

- Исторически в старых версиях SUMO намеренные процессы назывались `IntentionallyCausedProcess`, а пары с ним не существовало — там тоже работала связка с `NaturalProcess`. [```34```](https://ontologyportal.com/SUMOhistory/SUMO1.16.txt)
- SUMO вообще не любит «негативные» классы вида «не-X»: их роль обычно отдаётся позитивно определённому классу-комплементу. Если вам нужен именно полный остаток «Process минус IntentionalProcess», его выражают не новым классом, а аксиомой отрицания над `IntentionalProcess` — либо, как принято в SUMO, используют `NaturalProcess`.

Так что если встретили где-то `NonintentionalProcess` — это, скорее всего, имя из чужого расширения поверх SUMO, а не из базовой онтологии. Хотите, посмотрю, как это место оформлено в конкретном документе или коде, который вы читаете?
