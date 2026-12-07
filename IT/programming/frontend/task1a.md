## 1
Рассмотри три варианта: LISP, RDF(OWL), свой. Сравни их (включая зависимости).  
Составь архитектуру решения в mermaid.  
Не понял как будет вестись обработка treeview. Хотелось бы чтобы работа с ним также велась через LISP или RDF(OWL, SPARQL), а не новый синтаксис.

## Сравнение трёх вариантов

| Критерий | LISP (LIPS) | RDF/OWL | Свой DSL |
|---|---|---|---|
| Природа | исполняемый язык: команды + данные в одном синтаксисе | только данные + запросы; сам ничего не исполняет | данные + контракт, исполняет каркас |
| Зависимости | LIPS, один файл ~100 КБ, без сборки | N3.js (парсер, лёгкий) или quadstore + comunica (SPARQL, средний вес) | ноль |
| Поведение (что делает кнопка) | да: полноценный код | нет: RDF описывает факты, но не действия | нет: только имена действий |
| Запросы к данным | рекурсию пишете вручную | SPARQL из коробки, включая обход графов | нет |
| Валидация | в момент `eval` (или свой валидатор форм) | SHACL — дополнительная зависимость; сам OWL-вывод для конфига UI не нужен | JSON Schema |
| Генерация LLM | Scheme генерирует надёжно: тысячи примеров в обучающих данных | Turtle и SPARQL генерирует надёжно | хуже всего: своего формата в обучающих данных нет |
| Риски | tree-walking интерпретатор: тяжёлые циклы медленны — их оставляем в JS | многословие, если пихать в RDF интерфейс целиком | вам придётся поддерживать парсер, схему и документацию |

Коротко по каждому:

- **LISP** — естественный кандидат на роль языка команд и конфигурации. Homоиконность (данные выглядят как код) означает: конфиг окон и вызовы команд — один и тот же синтаксис, LLM генерирует его уверенно, вы читаете его без всяких словарей.
- **RDF/OWL** — RDF в этой задаче полезен, OWL — нет. OWL про классы и логический вывод (подклассы, эквивалентность, обратные свойства), а у окон и кнопок нет наследуемой семантики. RDF же прекрасно ложится на модель процессов — см. ниже. Для валидации RDF берите SHACL, не OWL.
- **Свой DSL** проигрывает по всем пунктам, кроме нуля зависимостей. Раз вы читаете LISP и RDF, вводить третью нотацию — чистый минус.

**Вердикт: гибрид, где каждый слой описан своим языком по природе его данных.** Конфигурация интерфейса и команды — s-выражения LISP. Модель процессов (дерево, объекты, связи, атрибуты) — RDF, запросы — SPARQL. Каркас — JS, заморожен, новых синтаксисов не появляется.

## Архитектура

```mermaid
flowchart TB
    subgraph Backend["Backend (Node.js)"]
        BIZ["Бизнес-логика"]
        STORE["RDF-хранилище (quadstore)<br>модель процессов: триплы"]
        LLM["LLM-агент:<br>генерация LAYOUT и ACTIONS"]
        BIZ <--> STORE
        LLM --> BIZ
    end

    subgraph Browser["Браузер (один HTML-файл)"]
        CH["WebSocket-канал<br>s-выражения туда, JSON обратно"]
        LIPSX["LIPS-интерпретатор<br>в скоупе: ui-*, proc-*, sparql-*"]
        CORE["Каркас mini-ui — заморожен<br>LAYOUT-конфиг, сборка DOM, события"]
        DSGN["Режим дизайнера<br>бейджи id, экспорт конфига"]
    end

    BIZ -- "s-выражения: ui-set, proc-create..." --> CH
    CH --> LIPSX --> CORE
    LIPSX -- "SPARQL-запрос" --> CH
    CH -- "строки результата" --> LIPSX
    DSGN -- "конфиг интерфейса для LLM" --> CH
    CORE --> DSGN
```

Потоки, которые стоит увидеть в схеме:

- **Командный поток:** backend отправляет s-выражение → WebSocket → LIPS исполняет зарегистрированную функцию → каркас меняет DOM. Обратный поток (пользователь что-то сделал) идёт той же трубой: ACTIONS вызывает `ws-send` с s-выражением.
- **Поток данных:** запросы к модели процессов идут в SPARQL. Хранилище лежит на backend (Node.js + quadstore) — тогда в браузере зависимости ограничиваются самим LIPS, и quadstore в браузере не нужен. Если понадобится офлайн — подключите quadstore поверх IndexedDB в браузере, архитектура не изменится, поменяется только адресат запроса.
- **Поток LLM:** дизайнер экспортирует текущий конфиг → вы возвращаете его модели как контекст → LLM выдаёт дополнение к LAYOUT и новые ACTIONS.

## Обработка treeview: два способа, без нового синтаксиса

Ключевой принцип прежний: каркас рендерит дерево из данных, а данные живут в LISP или RDF. Покажу оба.

### Способ 1: дерево целиком в LISP

Дерево — это вложенные списки, то есть родная структура Lisp. Отдельный синтаксис не нужен вообще:

```scheme
; начальное состояние — просто вложенный список
(tree-set "win-tree" "procTree"
  '("Бизнес-процессы"
     ("Продажи"
       ("Оформление заказа")
       ("Отгрузка"))
     ("Снабжение")))

; мутации — обычные вызовы, каркас перерисует:
(tree-add    "win-tree" "procTree" "Продажи" '("Склад"))
(tree-remove "win-tree" "procTree" "Отгрузка")
(tree-select "win-tree" "procTree" "Оформление заказа")
```

На стороне JS функции `tree-add` и т.д. рекурсивно ищут узел по пути/имени, мутируют список и вызывают рендер — это внутренности каркаса, вам их трогать не нужно.

### Способ 2: дерево в RDF (рекомендую)

Дерево процессов — это не «виджет», это часть модели. Тот же граф обслуживает и холст, и панель атрибутов:

```turtle
@prefix ex:  <http://example.org/proc#> .
@prefix rdfs:<http://www.w3.org/2000/01/rdf-schema#> .

ex:p1     a ex:Group   ; rdfs:label "Продажи" .
ex:p1-1   a ex:Process ; rdfs:label "Оформление заказа" ;
          ex:childOf ex:p1 .
ex:p1-2   a ex:Process ; rdfs:label "Отгрузка" ;
          ex:childOf ex:p1 .
```

Чтение — один общий SPARQL-запрос (каркас собирает из строк вложенность сам):

```sparql
PREFIX ex:   <http://example.org/proc#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?id ?label ?parent WHERE {
  ?id rdfs:label ?label .
  OPTIONAL { ?id ex:childOf ?parent }
}
```

Для «взять поддерево целиком» работает путь по свойствам (`+` = один и более шагов):

```sparql
SELECT ?desc WHERE {
  ?root rdfs:label "Продажи" .
  ?desc ex:childOf+ ?root .
}
```

А из LISP вызываются не «команды дерева», а **семантические глаголы модели** — они пишут триплы и перерисовывают зависимые виды:

```scheme
(proc-create "p1-3" "Склад" "p1")    ; создать узел модели: parent = p1
(proc-remove "p1-2")
(proc-select "p1-1")                 ; выделить и показать на холсте
```

Каждый такой глагол внутри — это одна строка JS: записать трипл (напрямую в хранилище, если quadstore в браузере, или через WebSocket на backend) и вызвать `UI.treeRender('win-tree', 'procTree')`, который выполнит SELECT и перерисует строки.

Что это даёт по сравнению со способом 1: **одно хранилище на всё**. Клик по узлу дерева открывает схему этого процесса, выделение объекта на холсте заполняет панель атрибутов — и всё это читает один и тот же граф. В способе 1 дерево и холст жили бы в разных структурах и их пришлось бы синхронизировать.

## Итоговая раскладка

- Команды и конфигурация окон: s-выражения LISP (LIPS).
- Модель процессов, включая дерево: RDF (Turtle), запросы SPARQL; хранилище на backend, quadstore.
- Поведение кнопок: ACTIONS — реестр LISP-функций, генерируемых LLM.
- Каркас: JS, без изменений, новых синтаксисов не порождает.
- Зависимости: LIPS + N3/quadstore (backend), всё остальное — опциональные адаптеры полей.

Первым шагом сделаю минимальный сквозной прототип: LIPS-мост, один SPARQL-запрос из LISP и treeview, перерисовывающийся после `(proc-create ...)`. Это ядро, на котором сразу видно, всё ли устраивает по отклику и читаемости. Делать?

## 1.1 LISP vs LIPS
- https://lips.js.org/ 

Тут нет противоречия — вы правы, что язык называется LISP, а я не ошибся, когда написал LIPS: это имя конкретной библиотеки, а не ваша опечатка.

Поясню разницу, потому что она действительно сбивает с толку:

- **LISP** — семейство языков программирования (Scheme, Common Lisp, Clojure и т.д.). Синтаксис s-выражений, который вы хотите использовать.
- **LIPS** — конкретный проект: интерпретатор языка Scheme (диалект LISP) на JavaScript. Название расшифровывается как *LISP Interpreter for JavaScript*. Выполняется прямо в браузере, подключается одной строкой `<script>`, умеет вызывать ваши JS-функции. Репозиторий — [github.com/jcubic/lips](https://github.com/jcubic/lips).

То есть когда backend присылает строку:

```scheme
(ui-set "win-attrs" "objName" "Проверка заказа")
```

— это именно **LISP-код** (Scheme), а **LIPS** — та штука в браузере, которая его исполняет. Пара «язык / интерпретатор», как «LISP / runtime».

Так что архитектура из прошлого ответа остаётся той же самой, просто расставлю термины точно:

| Что | Как называется |
|---|---|
| Язык команд и конфигурации (s-выражения) | LISP (конкретно — Scheme) |
| Библиотека, исполняющая его в браузере | LIPS |
| Где работает | в браузере, один `<script>`, без сборки |

Всё остальное — мост `interp.exec(...)`, регистрация функций `ui-set`/`proc-create`, s-выражения для конфига окон, RDF/SPARQL для модели — описано верно и не меняется.

Если хотите, чтобы в диалогах с вами не путаться, можем договориться писать просто «LISP» и «интерпретатор». Предлагаю двигаться к прототипу: LISP-мост + treeview, который перерисовывается после `(proc-create ...)`. Погнали?

## 2

Погнали. Прежде чем писать прототип, проверю актуальный API LIPS и N3, чтобы код в примере был рабочим, а не «по памяти».
API проверил по документации — LIPS подключается одной строкой с CDN, а всё, что передано в объекте конструктору `Interpreter`, попадает в глобальный скоуп Scheme. N3 подключается вторым `<script>` и даёт глобальный объект `N3`. Теперь прототип.

## Что собираем

Один HTML-файл, без сборки. Внутри — три библиотечных слоя (LIPS, N3) и ваш каркас. В прототипе роль backend играет REPL-окно: вводите s-выражение — оно исполняется. Позже этот же код будет вызываться не руками, а через WebSocket из Node.js.

```mermaid
flowchart TB
    subgraph HTML["Один HTML-файл в браузере"]
        REPL["LISP REPL<br>(в прототипе играет роль backend)"]
        LIPS["LIPS-интерпретатор<br>глобалы: proc-create, proc-remove, proc-select"]
        VERBS["Глаголы модели (JS)<br>пишут триплы"]
        STORE["N3 Store<br>RDF-хранилище в памяти"]
        QUERY["Запрос: сбор дерева из графа<br>(SELECT ... через store.match)"]
        TREE["Treeview (DOM)"]
    end
    REPL -- "s-выражение" --> LIPS
    LIPS --> VERBS --> STORE
    VERBS --> QUERY --> TREE
    TREE -- "клик по узлу: (proc-select ...)" --> LIPS
```

## Глоссарий для чайников

- **s-выражение** — запись `(имя аргумент1 аргумент2)`: первый элемент — действие, дальше — данные. `(proc-create "p1-3" "Склад" "p1")` читается как «создай процесс с id p1-3 и именем Склад внутри p1».
- **Интерпретатор** — программа, которая читает текст s-выражений и исполняет его. LIPS — именно такой, он же умеет вызывать ваши JS-функции.
- **Трипл** — «субъект — предикат — объект»: `«Склад» входит-в «Продажи»`. Всё состояние хранится набором таких троек, порядок не важен.
- **Онтология** — словарь: какие классы существуют и какие предикаты (типы связей) их соединяют. Сначала объявляем словарь, потом пишем данные только его словами.
- **RDFS** — минимальный набор для онтологий: классы (`rdfs:Class`), наследование (`rdfs:subClassOf`), свойства (`rdfs:Property`), домены и диапазоны. **OWL** на этом этапе не нужен — он даёт логический вывод (подклассы эквивалентны, свойства обратны), а у нас пока ничего выводить не требуется. Валидацию данных позже добавим через SHACL, тоже не через OWL.

## Онтология

Таксономия классов:

```mermaid
classDiagram
    class Node["proc:Node (Узел)"] {
        rdfs:label
    }
    class Group["proc:Group (Группа)"]
    class Process["proc:Process (Процесс)"]
    class Function["proc:Function (Функция)"]
    class Event["proc:Event (Событие)"]
    class Attr["proc:Attribute (Атрибут)"]
    Node <|-- Group
    Node <|-- Process
    Process <|-- Function
    Process <|-- Event
    Node --> Node : proc:childOf
    Process --> Attr : proc:hasAttr
```

Список предикатов:

| Предикат | Домен → Диапазон | Смысл |
|---|---|---|
| `rdf:type` | ? → класс | к какому классу относится узел |
| `rdfs:label` | Node → строка | читаемое имя |
| `proc:childOf` | Node → Node | иерархия дерева |
| `proc:hasAttr` | Process → Attribute | атрибуты (панель «карточка объекта», следующий шаг) |
| `proc:next` | Function → Event | EPC-переход «функция ведёт к событию» (холст) |

В Turtle это выглядит так (схема и начальные данные идут в прототип отдельными блоками):

```turtle
# ---- СХЕМА ----
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix proc: <http://example.org/proc#> .

proc:Node    a rdfs:Class ; rdfs:label "Узел" .
proc:Group   rdfs:subClassOf proc:Node ; rdfs:label "Группа процессов" .
proc:Process rdfs:subClassOf proc:Node ; rdfs:label "Процесс" .
proc:Function rdfs:subClassOf proc:Process ; rdfs:label "Функция" .
proc:Event   rdfs:subClassOf proc:Process ; rdfs:label "Событие" .

proc:childOf a rdf:Property ;
    rdfs:label "входит в" ;
    rdfs:domain proc:Node ; rdfs:range proc:Node .
proc:hasAttr a rdf:Property ; rdfs:domain proc:Process .

# ---- ДАННЫЕ ----
proc:p1    a proc:Group ; rdfs:label "Продажи" .
proc:p1-1  a proc:Process ; rdfs:label "Оформление заказа" ; proc:childOf proc:p1 .
proc:p1-2  a proc:Process ; rdfs:label "Отгрузка" ; proc:childOf proc:p1 .
proc:p2    a proc:Group ; rdfs:label "Снабжение" .
```

## Прототип: полный файл

Сохраните как `prototype.html`, откройте двойным кликом (нужен интернет для CDN-скриптов):

```html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<title>Прототип: LISP-мост + treeview</title>
<script src="https://cdn.jsdelivr.net/npm/lips@beta/dist/lips.min.js"></script>
<script src="https://unpkg.com/n3/browser/n3.min.js"></script>
<style>
  body { font-family: sans-serif; background:#e8ecf1; margin:0; }
  .win { position:absolute; background:#fff; border:1px solid #9aa5b1; border-radius:8px;
         box-shadow:0 6px 18px rgba(0,0,0,.18); }
  .win-head { padding:6px 10px; background:#dde3ea; border-bottom:1px solid #9aa5b1;
              border-radius:8px 8px 0 0; font-size:13px; font-weight:600; }
  .win-body { padding:10px; }
  .tree { min-width:220px; min-height:180px; font-size:13px; }
  .tree-row { padding:2px 4px; cursor:pointer; border-radius:4px; white-space:nowrap; }
  .tree-row:hover { background:#eef4ff; }
  .tree-row.sel { background:#cfe3ff; }
  .caret { display:inline-block; width:14px; color:#667; }
  .btn { padding:5px 10px; margin-top:8px; cursor:pointer; }
  .repl-out { height:110px; overflow:auto; font-family:monospace; font-size:12px;
              background:#f4f6f8; border-radius:4px; padding:6px; }
  .repl-in { width:100%; box-sizing:border-box; font-family:monospace; font-size:12px;
             padding:5px; margin-top:6px; }
</style>
</head>
<body>

<div class="win" style="left:20px; top:20px; width:280px;">
  <div class="win-head">Дерево процессов</div>
  <div class="win-body">
    <div class="tree" id="procTree"></div>
    <button class="btn" data-action="tree-add">+ процесс</button>
    <button class="btn" data-action="tree-remove">− удалить</button>
  </div>
</div>

<div class="win" style="left:330px; top:20px; width:360px;">
  <div class="win-head">LISP REPL (эмуляция backend)</div>
  <div class="win-body">
    <div class="repl-out" id="replOut"></div>
    <input class="repl-in" id="replIn"
           placeholder='(proc-create "p1-3" "Склад" "p1")'>
  </div>
</div>

<script>
// ============ 1. КОНСТАНТЫ ОНТОЛОГИИ ============
const RDF   = 'http://www.w3.org/1999/02/22-rdf-syntax-ns#';
const RDFS  = 'http://www.w3.org/2000/01/rdf-schema#';
const PROC  = 'http://example.org/proc#';
const nn    = N3.DataFactory.namedNode;
const lit   = N3.DataFactory.literal;
const local = uri => uri.slice(PROC.length);   // «http://...#p1-1» -> «p1-1»

const store = new N3.Store();

// ============ 2. СХЕМА И НАЧАЛЬНЫЕ ДАННЫЕ ============
const SCHEMA = `
@prefix rdfs: <${RDFS}> .
@prefix rdf:  <${RDF}> .
@prefix proc: <${PROC}> .

proc:Node    a rdfs:Class ; rdfs:label "Узел" .
proc:Group   rdfs:subClassOf proc:Node ; rdfs:label "Группа процессов" .
proc:Process rdfs:subClassOf proc:Node ; rdfs:label "Процесс" .

proc:childOf a rdf:Property ;
    rdfs:label "входит в" ;
    rdfs:domain proc:Node ; rdfs:range proc:Node .
`;

const DATA = `
@prefix proc: <${PROC}> .
@prefix rdfs: <${RDFS}> .

proc:p1    a proc:Group ; rdfs:label "Продажи" .
proc:p1-1  a proc:Process ; rdfs:label "Оформление заказа" ; proc:childOf proc:p1 .
proc:p1-2  a proc:Process ; rdfs:label "Отгрузка" ; proc:childOf proc:p1 .
proc:p2    a proc:Group ; rdfs:label "Снабжение" .
`;

// N3-парсер асинхронный: добавили трипл — ждем конца потока, потом рендерим
let pending = 2;
function load(ttl) {
  new N3.Parser().parse(ttl, (err, quad) => {
    if (err) return console.error('Ошибка Turtle:', err);
    if (quad) store.addQuad(quad);
    else if (--pending === 0) renderTree();
  });
}

// ============ 3. ГЛАГОЛЫ МОДЕЛИ ============
// Каждый глагол: записать триплы -> перерисовать дерево.
// Из LISP наружу торчат только имена этих функций.
let selected = null;                 // URI выбранного узла
const openSet = new Set();           // какие узлы раскрыты (переживает перерисовку)

function procCreate(id, label, parentId) {
  const s = nn(PROC + id);
  store.addQuad(s, nn(RDF + 'type'),  nn(PROC + 'Process'));
  store.addQuad(s, nn(RDFS + 'label'), lit(label));
  if (parentId) {
    store.addQuad(s, nn(PROC + 'childOf'), nn(PROC + parentId));
    openSet.add(PROC + parentId);
  }
  renderTree();
  return 'created: ' + id;
}

function procRemove(id) {
  store.removeMatches(nn(PROC + id), null, null);
  // дети удаляемого узла остаются без родителя -> убираем и их
  for (const q of store.match(null, nn(PROC + 'childOf'), nn(PROC + id)))
    store.removeMatches(q.subject, null, null);
  if (selected === PROC + id) selected = null;
  renderTree();
  return 'removed: ' + id;
}

function procSelect(id) {
  selected = PROC + id;
  renderTree();
  return 'selected: ' + id;
}

// ============ 4. ЗАПРОС: СОБРАТЬ ДЕРЕВО ИЗ ГРАФА ============
// Ровно это в SPARQL выглядело бы как:
//   SELECT ?id ?label ?type ?parent WHERE {
//     ?id rdfs:label ?label ; rdf:type ?type .
//     OPTIONAL { ?id proc:childOf ?parent }
//   }
// На клиенте N3 не тащит полноценный SPARQL-движок — тот же смысл
// выражается тремя match(): это и есть наш «движок запроса».
function queryTree() {
  const nodes = {};
  for (const q of store.match(null, nn(RDFS + 'label'), null))
    if (q.subject.value.startsWith(PROC))
      nodes[q.subject.value] = { id: q.subject.value,
                                 label: q.object.value, parent: null };
  for (const q of store.match(null, nn(RDF + 'type'), null))
    if (nodes[q.subject.value])
      nodes[q.subject.value].cls = local(q.object.value);
  for (const q of store.match(null, nn(PROC + 'childOf'), null))
    if (nodes[q.subject.value])
      nodes[q.subject.value].parent = q.object.value;
  return nodes;
}

function renderTree() {
  const nodes = queryTree();
  const box = document.getElementById('procTree');
  box.innerHTML = '';

  function draw(uri, depth) {
    const n = nodes[uri];
    const kids = Object.values(nodes).filter(x => x.parent === uri);
    const row = document.createElement('div');
    row.className = 'tree-row' + (uri === selected ? ' sel' : '');
    row.style.paddingLeft = depth * 16 + 'px';

    const caret = document.createElement('span');
    caret.className = 'caret';
    caret.textContent = kids.length ? (openSet.has(uri) ? '▾' : '▸') : '·';
    caret.onclick = e => { e.stopPropagation();
      openSet.has(uri) ? openSet.delete(uri) : openSet.add(uri);
      renderTree(); };
    row.appendChild(caret);

    const name = document.createElement('span');
    name.textContent = n.label;
    // клик по узлу тоже идет через LISP: демонстрация полного круга
    name.onclick = () => evalLisp(`(proc-select "${local(uri)}")`);
    row.appendChild(name);
    box.appendChild(row);

    if (openSet.has(uri))
      kids.sort((a, b) => a.label < b.label ? -1 : 1)
          .forEach(k => draw(k.id, depth + 1));
  }
  Object.values(nodes).filter(n => !n.parent).forEach(n => draw(n.id, 0));
}

// ============ 5. LISP-МОСТ ============
// Всё, что лежит в объекте, переданном Interpreter,
// попадает в глобальный скоуп LISP (документация LIPS).
const API = {
  'proc-create':  procCreate,
  'proc-remove':  procRemove,
  'proc-select':  procSelect,
};

const interp = new lips.Interpreter('ui', API);

function evalLisp(code) {
  return interp.exec(code)
    .catch(err => replPrint('ОШИБКА: ' + err.message));
}

// ============ 6. КНОПКИ (делегирование, как раньше) ============
const ACTIONS = {
  'tree-add': () => {
    if (!selected) return replPrint('Сначала выберите узел кликом');
    const name = prompt('Имя нового процесса:');
    if (name) evalLisp(`(proc-create "p${Date.now()}" "${name}" "${local(selected)}")`);
  },
  'tree-remove': () => {
    if (!selected) return replPrint('Сначала выберите узел');
    evalLisp(`(proc-remove "${local(selected)}")`);
  },
};
document.addEventListener('click', e => {
  const el = e.target.closest('[data-action]');
  if (el && ACTIONS[el.dataset.action]) ACTIONS[el.dataset.action](el);
});

// ============ 7. REPL ============
function replPrint(text) {
  const out = document.getElementById('replOut');
  out.textContent += text + '\n';
  out.scrollTop = out.scrollHeight;
}
document.getElementById('replIn').addEventListener('keydown', e => {
  const input = e.target;
  if (e.key !== 'Enter' || !input.value.trim()) return;
  replPrint('> ' + input.value);
  evalLisp(input.value).then(vals => {
    if (vals && vals.length) replPrint(vals.map(String).join(' '));
  });
  input.value = '';
});

// ============ СТАРТ ============
load(SCHEMA);
load(DATA);
replPrint('Онтология и данные загружены. Введите s-выражение и нажмите Enter.');
</script>
</body>
</html>
```

## Как обрабатывается treeview — по шагам

Дерево — это **вид поверх графа**. У него нет собственного хранилища; оно существует ровно в одном экземпляре — RDF-хранилище. Любая мутация = триплы + перерисовка из запроса.

```mermaid
sequenceDiagram
    participant U as Пользователь/REPL
    participant L as LIPS-интерпретатор
    participant G as RDF-хранилище (N3)
    participant T as Treeview

    U->>L: (proc-create "p1-3" "Склад" "p1")
    L->>G: addQuad ×3 (type, label, childOf)
    L->>T: renderTree()
    T->>G: match: ?id rdfs:label ?label; ?id a ?type; ?id childOf ?parent
    G-->>T: триплы узлов и связей
    T->>T: отрисовка строк (roots -> дети по childOf)
    U->>T: клик по узлу
    T->>L: (proc-select "p1-1")
    L-->>T: перерисовка с подсветкой
```

Пройдите руками по прототипу — это и есть ответы на все ваши вопросы:

- **Создание:** в REPL введите `(proc-create "p1-3" "Склад" "p1")` → узел появится. Никакого «синтаксиса дерева» нет — только RDF-предикат `childOf`.
- **Удаление:** `(proc-remove "p1-2")` → строки, ссылающиеся на удаляемый узел, уходят тоже (дети без родителя).
- **Кнопки:** «+ процесс» регистрирует имя родителя из выделения и отправляет в интерпретатор готовое s-выражение — кнопки тоже работают через LISP, DOM они не трогают.
- **Клик по узлу:** сам treeview отправляет `(proc-select ...)` через тот же мост — круг «UI → LISP → данные → UI» замкнулся.

## Что важно знать о деталях

- **Bootstrap LIPS опущен.** Половина LIPS написана на самом Scheme и подгружается отдельным файлом std-библиотеки; для наших вызовов достаточно ядра (define, вызовы, строки). Понадобится — добавится атрибутом `bootstrap` в тег скрипта. [```lips.js.org```](https://lips.js.org/docs/intro)[```github.com```](https://github.com/jcubic/lips)
- **Почему `match()`, а не настоящий SPARQL.** N3 в браузере умеет хранить и искать по шаблону, но не исполняет SPARQL-текст. Смысл запроса тот же (см. комментарий в коде). Полноценный SPARQL появится на backend-этапе: quadstore на Node.js + comunica — тогда `(tree-refresh)` в LISP будет отправлять текст SELECT на сервер и получать строки. Формат общения не изменится: LISP — команды, SPARQL — запросы, JSON — ответы.
- **Функции, переданные в `Interpreter`, — единственный шлюз.** Сгенерированный LLM LISP-код физически не может дотянуться до DOM иначе как через зарегистрированные глаголы — это и есть ваш контур безопасности. [```lips.js.org```](https://lips.js.org/docs/intro)
- Упрощения прототипа, о которых честно: имена с кавычками внутри сломают генерацию s-выражения (в реальном коде — экранирование), и промпт `prompt()` заменится на окно атрибутов.

Проверьте на своей машине связку LIPS+N3: что REPL принимает команды, дерево перерисовывается, клик по узлу подсвечивает. Дальше по списку: панель атрибутов (`proc:hasAttr` уже в онтологии — она будет читать триплы того же хранилища) или WebSocket-канал с Node.js backend вместо REPL. С чего начнём?
