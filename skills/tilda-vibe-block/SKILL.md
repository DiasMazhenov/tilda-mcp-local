---
name: tilda-vibe-block
description: Используй при создании или редактировании кастомного вайб-блока Tilda с вкладками «Контент» и «Стиль», зарегистрированного через Tilda.BlockManager.
---

## Когда вызывать

Вызывай этот скилл, если пользователь просит:

- написать вайб-блок / vibe block / кастомный блок Тильды;
- добавить блоку настройки контента или стилей (как у нативных блоков);
- переделать обычный HTML во встраиваемый блок Тильды;
- объяснить, как устроена регистрация блока в Тильде.

Не вызывай, если задача — обычная верстка страницы вне Тильды или работа с фидами/каталогом (для них есть свои скиллы).

---

## Цель

Сгенерировать один JS-модуль, который:
1. Регистрирует блок в редакторе Тильды через `Tilda.BlockManager.register(block)`.
2. Описывает поля контента (что редактирует пользователь).
3. Описывает поля стиля (как блок выглядит).
4. Содержит чистую функцию `render(content, style)`, возвращающую HTML.
5. При желании — `afterRender` для интерактивности.

---

## Структура модуля

Весь код — в IIFE. Никаких глобальных переменных, никаких внешних библиотек.

Шаблон:

```
;(function () {
  // утилиты (экранирование, классы)
  // функция render(content, style) -> HTML-строка
  // объект block со всеми полями
  // регистрация или экспорт
})();
```

Регистрация внизу, с защитой от отсутствия API:

```
if (typeof Tilda !== 'undefined' && Tilda.BlockManager) {
  Tilda.BlockManager.register(block);
} else if (typeof module !== 'undefined' && module.exports) {
  module.exports = block;
}
```

---

## Объект `block`

Обязательные поля верхнего уровня:

- `id` — уникальный kebab-case латиницей. Используется Тильдой для идентификации.
- `name` — короткое имя на языке сайта, видно в списке блоков редактора.
- `description` — одно предложение о назначении блока.
- `category` — одна из: `cover`, `text`, `media`, `form`, `commerce`, `other`.
- `preview` — компактный SVG 240×160, отражающий идею блока. Без `<script>`, без внешних ресурсов.
- `content` — массив полей контента.
- `style` — массив полей стиля.
- `render(content, style)` — функция, возвращающая HTML-строку.
- `afterRender(root, content, style)` — опционально, для интерактивности.

Превью-пример:

```
preview: '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 160"><rect width="240" height="160" rx="12" fill="#F3F4F6"/><rect x="24" y="32" width="120" height="12" rx="4" fill="#111827"/><rect x="24" y="56" width="80" height="8" rx="3" fill="#9CA3AF"/><rect x="24" y="92" width="192" height="48" rx="8" fill="#E5E7EB"/></svg>'
```

---

## Схема `content`

Массив объектов. Каждый описывает одно поле ввода. Правила:

- `key` — camelCase латиницей; по нему потом читаешь значение в `render`.
- `label` — короткая подпись на языке сайта; её видит пользователь в редакторе.
- Всегда задавай `default`, иначе в редакторе поле undefined и рендер может сломаться.

Поддерживаемые типы и их параметры:

### `text` — однострочный текст
Поля: `key`, `label`, `default`.
Пример: `{ type: 'text', key: 'title', label: 'Заголовок', default: '' }`

### `textarea` — многострочный текст
То же, что `text`, но позволяет переносы строк.
Пример: `{ type: 'textarea', key: 'subtitle', label: 'Подзаголовок', default: '' }`

### `richtext` — WYSIWYG
HTML-редактор с базовым форматированием.
Пример: `{ type: 'richtext', key: 'body', label: 'Текст', default: '' }`

### `image` — загрузчик картинки
Возвращает URL загруженного изображения.
Пример: `{ type: 'image', key: 'cover', label: 'Обложка', default: '' }`

### `link` — кнопка-ссылка
Объект `{ url, text, target }`. `target` обычно `_self` или `_blank`.
Пример:
```
{
  type: 'link',
  key: 'cta',
  label: 'Кнопка',
  default: { url: '', text: 'Подробнее', target: '_self' }
}
```

### `list` — массив однотипных элементов
Параметры:
- `schema` — массив полей одного элемента (по тем же правилам, что `content`).
- `default` — `[]` или начальный массив.
- `itemTitle` — как Тильда покажет каждый элемент в редакторе.

Пример:
```
{
  type: 'list',
  key: 'features',
  label: 'Преимущества',
  itemTitle: 'Преимущество',
  default: [],
  schema: [
    { type: 'text', key: 'title', label: 'Заголовок' },
    { type: 'textarea', key: 'text', label: 'Описание' }
  ]
}
```

В `render` поле `list` приходит как массив объектов, итерируешь `forEach`/`map`.

### `select` — выпадающий список
Параметры:
- `options` — массив `{ value, label }`.
- `default` — одно из значений `options`.

Пример:
```
{
  type: 'select',
  key: 'layout',
  label: 'Макет',
  options: [
    { value: 'grid', label: 'Сетка' },
    { value: 'list', label: 'Список' }
  ],
  default: 'grid'
}
```

### `checkbox` — переключатель
`default` — `true` или `false`.

### `color` — цвет
`default` — HEX/RGB. В редакторе показывается палитра с системными переменными.

---

## Схема `style`

Та же механика, но значения управляют внешним видом.

### `color`
Для фона, текста, акцентов, границ.
Пример: `{ type: 'color', key: 'bg', label: 'Фон', default: '#FFFFFF' }`

### `range` — числовой диапазон
Параметры: `min`, `max`, `step`, `unit`, `default`.
Пример:
```
{
  type: 'range',
  key: 'paddingY',
  label: 'Отступ сверху/снизу',
  min: 0, max: 200, step: 4,
  unit: 'px',
  default: 80
}
```

### `select` — вариант оформления
Скругления, тени, макеты. `options` с понятными `label`.

### `checkbox` — переключатель стиля
Тени, рамки, дополнительные декорации.

### `typography` — настройки шрифта
`default` — `{ size, weight, lineHeight, letterSpacing }`.

Типичные ключи в `style`:
- `bg`, `textColor`, `accentColor`, `borderColor` — цвета.
- `paddingY`, `paddingX` — отступы секции.
- `radius` — скругление.
- `shadow` — тень.
- `layout` — вариант макета.
- `heading` / `body` — типографика.

---

## Функция `render`

Чистая функция. Вход — текущие значения контента и стиля. Выход — HTML-строка.

Правила:

- Все пользовательские строки экранируй. Удобная утилита:
```
const esc = (s) => String(s ?? '').replace(/[<>&"']/g, (c) => ({
  '<':'&lt;','>':'&gt;','&':'&amp;','"':'&quot;',"'":'&#39;'
}[c]));
```
- Не вставляй `<script>` внутрь возвращаемого HTML — это сломает безопасность редактора.
- Корневой элемент — один `<section>` с уникальным классом.
- Для текстовых элементов задавай `font-family: var(--t-headline-font)` для заголовков и `var(--t-text-font)` для основного текста — иначе будет шрифт браузера по умолчанию.
- Для `link`-полей используй `content.cta.url` / `.text` / `.target`.
- Для `list`-полей итерируй и собирай дочерний HTML.
- Все значения из `style` подставляй через CSS-переменные или инлайн-стили.

Минимальный пример:

```
render: function (content, style) {
  const title = esc(content.title);
  const bg    = style.bg || '#FFFFFF';
  const color = style.color || '#111827';
  const py    = Number(style.paddingY ?? 80);
  return `
    <section class="vb-${block.id}__root" style="background:${bg};color:${color};padding:${py}px 24px;">
      <h2 style="font-family:var(--t-headline-font);margin:0;">${title}</h2>
    </section>
  `;
}
```

### `afterRender` (опционально)

Если блок интерактивный (аккордеон, табы, hover-эффекты через JS), регистрируй обработчики здесь. Этот колбэк вызывается и в редакторе (для превью), и на опубликованной странице.

```
afterRender: function (root, content, style) {
  root.querySelectorAll('.toggle').forEach((el) => {
    el.addEventListener('click', () => el.classList.toggle('is-open'));
  });
}
```

Важно: всё, что привязываешь в `afterRender`, должно работать и в превью редактора.

---

## Чек-лист перед сдачей блока

1. `id` уникален, не совпадает с существующими блоками Тильды.
2. `preview` — валидный SVG без внешних ресурсов.
3. У каждого поля есть `default`.
4. `render` возвращает корректный HTML при пустых входах (все `default` отрабатывают).
5. `render` детерминирован: одинаковые входы → одинаковый выход.
6. Все пользовательские строки экранированы.
7. Нет внешних `<script>`, шрифтов, абсолютных URL картинок (кроме переданных пользователем).
8. У заголовков и текста задан `font-family` через переменные `--t-headline-font` / `--t-text-font`.
9. Если есть `list` — итерация и проверка на пустой массив.
10. Если есть `afterRender` — обработчики не падают при многократном вызове (повторное открытие блока в редакторе).

---

## Минимальный полный шаблон

```
;(function () {
  const esc = (s) => String(s ?? '').replace(/[<>&"']/g, (c) => ({
    '<':'&lt;','>':'&gt;','&':'&amp;','"':'&quot;',"'":'&#39;'
  }[c]));

  function render(content, style) {
    const title    = esc(content.title);
    const subtitle = esc(content.subtitle);
    const bg       = style.bg || '#FFFFFF';
    const color    = style.color || '#111827';
    const py       = Number(style.paddingY ?? 80);
    return `
      <section class="vb-my-block__root" style="background:${bg};color:${color};padding:${py}px 24px;">
        <h2 style="font-family:var(--t-headline-font);margin:0 0 12px;">${title}</h2>
        <p  style="font-family:var(--t-text-font);margin:0;">${subtitle}</p>
      </section>
    `;
  }

  const block = {
    id: 'my-block',
    name: 'Мой блок',
    description: 'Заголовок и подзаголовок с настройкой фона и отступов',
    category: 'cover',
    preview: '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 160"><rect width="240" height="160" rx="12" fill="#F3F4F6"/><rect x="24" y="40" width="140" height="14" rx="3" fill="#111827"/><rect x="24" y="64" width="180" height="8" rx="2" fill="#9CA3AF"/></svg>',
    content: [
      { type: 'text',     key: 'title',    label: 'Заголовок',    default: 'Заголовок' },
      { type: 'textarea', key: 'subtitle', label: 'Подзаголовок', default: 'Краткое описание под заголовком' }
    ],
    style: [
      { type: 'color', key: 'bg',    label: 'Фон',   default: '#FFFFFF' },
      { type: 'color', key: 'color', label: 'Текст', default: '#111827' },
      { type: 'range', key: 'paddingY', label: 'Отступ сверху/снизу', min: 0, max: 200, step: 4, unit: 'px', default: 80 }
    ],
    render: render
  };

  if (typeof Tilda !== 'undefined' && Tilda.BlockManager) {
    Tilda.BlockManager.register(block);
  } else if (typeof module !== 'undefined' && module.exports) {
    module.exports = block;
  }
})();
```

---

## Расширения

### Список с иконкой и ссылкой

В `content`:
```
{
  type: 'list',
  key: 'items',
  label: 'Услуги',
  itemTitle: 'Услуга',
  default: [],
  schema: [
    { type: 'text', key: 'title', label: 'Название' },
    { type: 'textarea', key: 'desc', label: 'Описание' },
    { type: 'image', key: 'icon', label: 'Иконка' },
    { type: 'link',  key: 'link', label: 'Ссылка', default: { url: '', text: 'Подробнее', target: '_self' } }
  ]
}
```

В `render`:
```
const items = (content.items || []).map((it) => `
  <a class="vb-${block.id}__card" href="${esc(it.link?.url || '#')}" target="${esc(it.link?.target || '_self')}">
    ${it.icon ? `<img src="${esc(it.icon)}" alt="" />` : ''}
    <h3>${esc(it.title)}</h3>
    <p>${esc(it.desc)}</p>
  </a>
`).join('');
```

### Реакция на `select` стиля

В `style`:
```
{
  type: 'select',
  key: 'layout',
  label: 'Макет',
  options: [
    { value: 'grid', label: 'Сетка 3 колонки' },
    { value: 'list', label: 'Список' }
  ],
  default: 'grid'
}
```

В `render`:
```
const layoutClass = style.layout === 'list' ? 'is-list' : 'is-grid';
return `<section class="vb-${block.id}__root ${layoutClass}">...</section>`;
```

### Hover-эффекты через CSS

Внутри `render` добавь `<style>` секции с `:hover`-правилами, если они зависят только от статичных токенов стилей. Если нужно реагировать на значения из `style` (например, на цвет акцента), инлайн `style="--accent:${accent}"` и используй `var(--accent)` в CSS.

---

## Типичные ошибки

- `default: undefined` или его отсутствие — поле undefined, рендер падает. Всегда задавай.
- `key` с пробелами или кириллицей — потом не достанешь значение.
- `preview` с `<image href="...">` на внешний ресурс — не отобразится в офлайн-превью.
- Возврат DOM-узла вместо строки — `render` обязан вернуть строку.
- Прямая подстановка пользовательского текста без `esc` — XSS в превью редактора.
- `font-family` не задан — текст рендерится шрифтом браузера.
- `afterRender` без проверки `?.` — падает на повторных рендерах.
- Два блока с одинаковым `id` — конфликт регистрации, один не зарегистрируется.

---

## Формат ответа агента

Когда вызывают этот скилл:

1. Если пользователь описывает идею блока — задай минимальные уточнения (категория, язык лейблов, нужен ли `afterRender`).
2. Сгенерируй полный модуль по шаблону выше.
3. Покажи полный модуль в одном блоке кода, чтобы его можно было скопировать.
4. В финальном сообщении кратко перечисли: какие поля контента, какие поля стиля, есть ли интерактив, и что пользователь увидит в редакторе.

Если пользователь просит отредактировать существующий блок — сначала изучи действующий модуль и сделай точечные правки: обнови нужные поля `content`/`style` и логику `render`, сохранив остальной код.