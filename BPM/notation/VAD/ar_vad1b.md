## 1

## 1. Что означает `Product/Service(153) (OT_PERF)` как `material types`

В ARIS `Product/Service` — это **объектный тип-контейнер**, который может представлять не только конечный товар или услугу, но и **различные категории товаров (goods)**, включая материальные ресурсы. В ARIS 10 Method Manual сказано:

> “The term product/service refers to the supply of either services or goods. Goods can be consumable products, **material types**, operating resource types, technical operating supply types, or packaging material types.”  
> **Перевод:** «Термин product/service относится к предоставлению либо услуг, либо товаров. Товары могут быть расходуемыми продуктами, **материальными типами**, типами операционных ресурсов, техническими типами операционного снабжения или типами упаковочных материалов».

Отсюда:

- **`material type`** — это не отдельный объектный тип в таблице VAD, а **категория товара**, которую можно моделировать через `Product/Service(153) (OT_PERF)`.
- «Доски» как материал/сырьё могут быть представлены `Product/Service(153) (OT_PERF)` именно потому, что этот тип покрывает material types.
- Семантика «сырьё» задаётся **контекстом подключения** к функции (например, связью `is used by` / `uses(441) (CT_IS_USED_BY)` или `is input for` / `has as input(49) (CT_IS_INP_FOR)`), а не самим типом объекта.

---

## 2. Какие ещё есть типы товаров кроме `material types`

Согласно ARIS Method Manual, внутри `Product/Service` различаются следующие категории товаров:

| Категория (EN) | Перевод | Смысл |
|---|---|---|
| **Consumable products** | Расходуемые продукты | Потребляемые продукты |
| **Material types** | Материальные типы | Материалы/сырьё |
| **Operating resource types** | Типы операционных ресурсов | Ресурсы для выполнения операций |
| **Technical operating supply types** | Технические типы операционного снабжения | Технические вспомогательные материалы |
| **Packaging material types** | Типы упаковочных материалов | Упаковка |

Общая классификация: **services or goods**; внутри goods — перечисленные пять категорий. Это не отдельные объектные типы VAD, а **семантические категории**, которые выражаются через `Product/Service`.

---

## 3. Связь между `types` и `Technical term(58) (OT_TECH_TRM)`

Это **разные уровни модели**:

- **`Product/Service` и его категории (`material type` и др.)** — уровень **физических/бизнес-сущностей**: что именно производится, потребляется, передаётся.
- **`Technical term(58) (OT_TECH_TRM)`** — уровень **семантической стандартизации терминов**: как единообразно называть элементы модели. Это не физический объект и не «material type».

В таблице VAD `Technical term(58)` имеет с функцией только связь `is input for` / `has as input(49) (CT_IS_INP_FOR)`; у него нет богатого набора связей `is used by`, `produces`, `is consumed by`, как у `Product/Service`. Поэтому `Technical term` **не заменяет** `Product/Service` для материальных потоков; он используется для согласования терминологии.

---

## 4. Примеры использования `Product/Service` для материальных/промежуточных объектов в VAD

В обсуждениях ARIS Community `Product/Service` рекомендуется для описания того, что функция **производит** или **изменяет**:

- Для отображения выхода процесса предлагается использовать `Product/Service`.
- Для промежуточных состояний ценности используется символ **Object state** внутри `Product/Service`, чтобы не путать промежуточный объект с конечным продуктом.

То есть практика подтверждает: `Product/Service` подходит для материальных объектов и их состояний в VAD/EPC, а `Cluster/Data model` чаще применяется для информационных/данных-потоков.

---

## 5. Проверка ссылок

Вы правы: я не должен был утверждать, что конкретные ссылки ARIS Community «рабочие», не проверив их. **Снимаю это утверждение.** Я не могу в реальном времени гарантировать доступность конкретных страниц ARIS Community; ранее указанные ссылки на «Modeling interfaces» и «Data Flow» могли быть неточными или устаревшими.

Надёжные официальные ссылки:

```markdown
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS Community (корневая страница для поиска)](https://ariscommunity.com/)
```

Для ARIS Community лучше искать по фразам: `Product/Service material type VAD`, `Object state Product/Service`, `Technical term VAD`.

---

## 6. Итог

`Product/Service(153) (OT_PERF)` как `material types` означает: этот объектный тип может представлять материальные товары/ресурсы наряду с услугами и другими категориями goods. Для «Досок» и «Табуретки» это корректный выбор в VAD и EPC (material flow). `Technical term` — не физический тип, а средство стандартизации терминов; `Cluster/Data model` — чаще для данных/информации, а не для материалов.

