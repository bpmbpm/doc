## SUMO: IntentionalProcess vs NonintentionalProcess
https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1.md#error-nonintentional  
NonintentionalProcess - нет такого в
- в основном https://github.com/ontologyportal/sumo/blob/master/Merge.kif
- в https://github.com/ontologyportal/sumo/blob/master/engineering.kif

Если более точно: https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md#14   
NonintentionalProcess заменили на NaturalProcess, но ИИ обучался на разных, включая старые, спецификациях SUMO \ Merge.kif и поэтому у в его (голове) ответах "каша".   
Вместо NonintentionalProcess ввели NaturalProcess, но AI об этом еще не знает, точнее вообще всё "Non" поубивали и переделали на "позитив" согласно принципу:  
«не выступать против, а выступать только за» (позитивная повестка / конструктивный нейтралитет), например, приписывают Матери Терезе: «Я никогда не пойду на митинг против войны, но если вы устроите митинг за мир, позовите меня». Хотя в данном случае природный vs артефактный (рукотворный) - это правильный выбор (заменить NonintentionalProcess на NaturalProcess), но это не всегда оправдано (иногда лучше отрицанием вводить ясность). Также см.: https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md#13-intentional_vs_nonintentionalmd

### NonintentionalProcess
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

Так что если встретили где-то `NonintentionalProcess` — это, скорее всего, имя из чужого расширения поверх SUMO, а не из базовой онтологии. 

##  IntentionalProcess
**IntentionalProcess** — это класс в верхней онтологии SUMO (Standard Upper Merged Ontology), который обозначает процессы, имеющие конкретную цель для агента, их выполняющего. Проще говоря, это действия, которые кто-то совершает осознанно и целенаправленно. [```1```](https://pmc.ncbi.nlm.nih.gov/articles/PMC8715566/)[```3```](https://www.researchgate.net/publication/357410654_Ontological_modeling_of_the_International_Classification_of_Functioning_Disabilities_and_Health_ICF_ActivitiesParticipation_and_Environmental_Factors_components)


[![Теоретические основы онтологического инжиниринга. Классификация онтологий - презентация, доклад, проект скачать](https://avatars.mds.yandex.net/i?id=45664d2e9361aa49904983326e23e1ea_l-5234804-images-thumbs&n=13)](https://mypresentation.ru/presentation/teoreticheskie-osnovy-ontologicheskogo-inzhiniringa-klassifikaciya-ontologij)

## Как устроен этот класс

**IntentionalProcess** является подклассом класса **Process**. Это означает, что все намеренные процессы в онтологии наследуются от более общей категории процессов. [```6```](https://link.springer.com/content/pdf/10.1007/978-3-540-24683-1_14.pdf?error=cookies_not_supported&code=daaefcc0-60dd-4d0f-a629-295ad7ac23cb)[```8```](https://ise.me.tut.ac.jp/members-e/rbp/pubs/ontological-approach-to-represent-hazop.pdf)

## Ключевые связи

Для моделирования намеренных процессов в SUMO используются несколько важных отношений:

*   **`agent`** — связывает процесс с агентом, который его инициирует и определяет ход (это отношение более общее, оно не акцентирует внимание на наличии навыков).
*   **`hasSkill`** — более специфичное отношение, которое выражает способность агента выполнять процесс, причём эта способность поддаётся измеримой оценке. В некоторых моделях (например, при работе с ICF) это отношение предпочитали использовать вместо `agent`, но в нейтральных контекстах выбирали `agent`.
*   **`destination`** — указывает на цель или результат процесса. В моделях, где нужно явно выразить намерение, это свойство связывает процесс с жизненной ситуацией (LifeSituation), показывая, что целью действия является участие в жизни общества.

 [```1```](https://pmc.ncbi.nlm.nih.gov/articles/PMC8715566/)[```3```](https://www.researchgate.net/publication/357410654_Ontological_modeling_of_the_International_Classification_of_Functioning_Disabilities_and_Health_ICF_ActivitiesParticipation_and_Environmental_Factors_components)

## Примеры использования

В онтологиях, построенных на базе SUMO, от `IntentionalProcess` могут наследоваться конкретные процессы. Например:
*   **LifeEvent** — жизненный эпизод, который рассматривается как намеренный процесс.
*   **Requesting** (запрос) — процесс выражения желания, чтобы какое-то будущее действие было выполнено.
*   **BirthCertificateApplicationProcess** (процесс подачи заявления на свидетельство о рождении).

 [```6```](https://link.springer.com/content/pdf/10.1007/978-3-540-24683-1_14.pdf?error=cookies_not_supported&code=daaefcc0-60dd-4d0f-a629-295ad7ac23cb)[```11```](https://www.researchgate.net/publication/220996913_Simple_life-events_ontology_in_SUMO-KIF)

Таким образом, `IntentionalProcess` служит для формального моделирования ситуаций, где есть явная связь между действием, агентом и его целью.

## link
Основная папка по SUMO https://github.com/bpmbpm/doc/blob/main/LD2/ontology/upper/sumo/link1.md
