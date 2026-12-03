## 1
Скорее всего, дело в том, что значения полей живут только в памяти браузера (в DOM-свойствах `value`), а в разметке их нет. Поэтому и «Сохранить как» в браузере, и кнопка, которая просто сохраняет исходный HTML-файл, отдают страницу без введённых данных.

Решение — перед сохранением «запечь» введённые значения в сам HTML: пройтись по полям и прописать их состояние в атрибуты. Вот готовая функция:

```html
<script>
function saveHtmlWithValues() {
  const clone = document.documentElement.cloneNode(true);

  // Текстовые поля и textarea
  clone.querySelectorAll('input, textarea').forEach(el => {
    if (el.type === 'checkbox' || el.type === 'radio') {
      if (el.checked) el.setAttribute('checked', '');
      else el.removeAttribute('checked');
    } else {
      el.setAttribute('value', el.value);
    }
  });

  // Выпадающие списки (справочники)
  clone.querySelectorAll('select').forEach(sel => {
    sel.querySelectorAll('option').forEach(o => o.removeAttribute('selected'));
    const opt = sel.options[sel.selectedIndex];
    if (opt) opt.setAttribute('selected', '');
  });

  const html = '<!DOCTYPE html>\n' + clone.outerHTML;
  const blob = new Blob([html], { type: 'text/html' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'страница-с-данными.html';
  a.click();
  URL.revokeObjectURL(a.href);
}
</script>

<button onclick="saveHtmlWithValues()">Сохранить с данными</button>
```

Как это работает:

- **inputs и textarea** — значение записывается в атрибут `value`, галочки и переключатели — через `checked`.
- **select** — атрибут `selected` переносится на выбранный вариант, поэтому при повторном открытии файла справочник откроется на нужном значении.
- Файл скачивается целиком, со всеми введёнными данными, и открывается как обычный HTML.

Пара нюансов:

1. **`Ctrl+S` в браузере так не умеет** — он сохраняет исходную разметку, поэтому пользоваться нужно именно этой кнопкой.
2. Если в полях только справочники-`select`, а текстовых полей нет, скрипт всё равно сработает — лишние шаги просто ничего не найдут.
3. Если страница открывается по `file://`, скачивание файла тоже работает без ограничений.

Если кнопка «Сохранить» у вас уже есть и что-то делает другое (например, шлёт данные на сервер), покажите её код — подскажу, как встроить сохранение в неё.
