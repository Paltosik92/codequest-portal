---
title: "Распродажа"
description: "Практическая работа №12 по созданию игрового магазина PixelPort. Распродажа."
slug: "mediahub/lab-12"
courseId: "mediahub"
number: 12
order: 120
status: "published"
demo: false
---

![Таймер распродажи тикает, игры отмечаются сердечком и появляются в библиотеке](/materials/mediahub/assets/screenshots/lab12-sale.gif)

> **Сегодня ты сделаешь:** живой таймер до Зимней распродажи, который тикает каждую секунду и сам меняет надпись, когда распродажа начнётся и закончится. Ещё на витрине появится «Игра дня» (каждый день новая), а на странице библиотеки — настоящее «Желаемое» из сохранённых сердечек.

## Тикет PIX-012

![Аня и Гоша вешают гирлянды на вывеску магазина, над ними парят светящиеся часы](/materials/mediahub/assets/tickets/pix-012.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Через неделю стартует Зимняя распродажа, а у нас на главной написано «уже близко» — и всё. Маркетинг хочет большой таймер: дни, часы, минуты, секунды, чтобы покупатели видели, сколько ждать. Когда распродажа начнётся, пусть таймер считает, сколько до её конца. И ещё две идеи: «Игра дня», которая меняется каждый день, и нормальная страница «Желаемое». Сейчас там две игры, которые никто не выбирал.

**Критерии приёмки**

- [ ] До начала и во время акции таймер обновляется каждую секунду. У каждого значения минимум две цифры.
- [ ] До 20.12.2026 00:00 по Москве видна подпись «До старта распродажи», затем «До конца распродажи».
- [ ] С 10.01.2027 23:59:59 по Москве видна подпись «Распродажа завершена». Таймер скрыт и остановлен. Переходы между фазами можно показать в шаге 4 и опыте 3.
- [ ] Под баннером есть блок «Игра дня». В один и тот же день после F5 игра остаётся прежней. При открытии витрины на следующий день выбирается другая игра.
- [ ] В библиотеке «Желаемое» показывает игры с горящим сердечком; снятое сердечко сразу убирает игру.
- [ ] Пустое желаемое — подсказка и ссылка в каталог.

## Что понадобится

Новых изображений и программ не понадобится. Открой `index.html` через Live Server по тому же адресу, что и в №11. Запусти `npm run watch`, если он ещё не работает. При ручной сборке выполняй `npm run build` после правок в TypeScript.

**Подготовь данные.** Отметь сердечком две игры в каталоге и нажми F5. Убедись, что отметки сохранились. Открой `library.html` и сравни раздел «Желаемое» со своим выбором. Там пока статический список из №02. В шаге 6 мы заменим его карточками из сохранённого множества `wishlist`.

**О датах акции.** В тикете заданы конкретные даты. Если занятие проходит после 10 января 2027 года, при обычном запуске ты увидишь «Распродажа завершена». В шаге 4 запустим таймер за пять секунд до старта акции. Менять часы компьютера не понадобится.

## Шаг 1. Дата и время в JavaScript

Открой **DevTools → Console** на витрине. Выполняй выражения по одному. Сначала узнай, какую дату видит браузер, затем сравни два заранее заданных момента. Результат второй части будет одинаковым в любой день занятия.

```js
const now = new Date();
now;                       // текущие дата и время
now.getFullYear();         // год по часам компьютера
now.getMonth();            // номер месяца от 0 до 11
now.getDate();             // число месяца
now.getTime();             // миллисекунды с начала 1970 года по UTC

const start = new Date("2026-12-20T00:00:00+03:00");
const fiveSecondsBefore = new Date("2026-12-19T23:59:55+03:00");
start.getTime() - fiveSecondsBefore.getTime(); // 5000
fiveSecondsBefore < start; // true
now < start;               // зависит от даты занятия
```

Для работы с `Date` запомни три особенности.

- **`getMonth()` возвращает 0–11.** Январь — 0, декабрь — 11. Это самая частая ошибка с датами в JavaScript.
- **Внутри дата — одно число:** миллисекунды с полуночи 1 января 1970 года по UTC. `getTime()` возвращает это число. Разница двух дат — тоже миллисекунды.
- **`+03:00` в строке** — часовой пояс Москвы. Без него строка вида `"2026-12-20T00:00:00"` будет прочитана в поясе компьютера. У покупателя во Владивостоке распродажа началась бы на 7 часов раньше, чем у нас.

Теперь запусти часы в консоли. Выполни **только первую команду** и подожди несколько секунд.

```js
const id = setInterval(() => console.log(new Date().toLocaleTimeString()), 1000);
```

Когда увидишь несколько отметок времени, останови вывод отдельной командой в той же вкладке.

```js
clearInterval(id);         // остановить
```

`setInterval` возвращает идентификатор интервала. Передай его в `clearInterval`, чтобы остановить именно эти часы. Если выполнить обе команды подряд, браузер отменит первый вызов ещё до того, как пройдёт секунда.

## Шаг 2. Логика распродажи

### Как выбрать дату, до которой считать

До старта покупатель ждёт открытия распродажи, во время акции ему важен её конец. Реши, что должен показать таймер ровно в полночь 20 декабря. Сравни свой ответ с таблицей.

| Время по Москве | Фаза | Что осталось |
| --- | --- | --- |
| 19.12.2026, 23:59:55 | `before` | 5 секунд до начала |
| 20.12.2026, 00:00:00 | `running` | Время до конца акции |
| 10.01.2027, 23:59:58 | `running` | 1 секунда до конца |
| 10.01.2027, 23:59:59 | `finished` | 0, таймер скрыт |

Создай `src/sale.ts`. Сначала запиши границы акции, типы и функцию `getSaleState`. Найди два сравнения со строгим знаком `<`. Что произойдёт при точном совпадении `now` с `SALE_START`?

```ts
import type { Game } from "./models.js";

export const SALE_START = new Date("2026-12-20T00:00:00+03:00");
export const SALE_END = new Date("2027-01-10T23:59:59+03:00");

export type SalePhase = "before" | "running" | "finished";

export interface SaleState {
  phase: SalePhase;
  msLeft: number;
}

export interface Countdown {
  days: number;
  hours: number;
  minutes: number;
  seconds: number;
}

const SECOND = 1000;
const MINUTE = 60 * SECOND;
const HOUR = 60 * MINUTE;
const DAY = 24 * HOUR;

export function getSaleState(now: Date): SaleState {
  if (now < SALE_START) {
    return { phase: "before", msLeft: SALE_START.getTime() - now.getTime() };
  }
  if (now < SALE_END) {
    return { phase: "running", msLeft: SALE_END.getTime() - now.getTime() };
  }
  return { phase: "finished", msLeft: 0 };
}
```

При равенстве первое условие ложно. До конца акции ещё есть время, поэтому функция вернёт `running`. В момент окончания оба условия ложны, и функция вернёт `finished`.

### Как из миллисекунд получить четыре числа

Добавь ниже две функции. `splitTime` выделяет целые дни, часы, минуты и секунды. `pad` подготавливает каждое число к выводу.

```ts
export function splitTime(ms: number): Countdown {
  return {
    days: Math.floor(ms / DAY),
    hours: Math.floor((ms % DAY) / HOUR),
    minutes: Math.floor((ms % HOUR) / MINUTE),
    seconds: Math.floor((ms % MINUTE) / SECOND),
  };
}

export function pad(value: number): string {
  return String(value).padStart(2, "0");
}
```

- **`SalePhase`** — тип из трёх строк, как `enum` в C#. Распродажа бывает только в одном из трёх состояний, и TypeScript не даст написать `"runing"` с опечаткой.
- **`getSaleState(now)`** получает текущее время через параметр. Один и тот же расчёт подходит и для часов покупателя, и для выбранного нами момента из таблицы.
- **`splitTime`** раскладывает миллисекунды на дни, часы, минуты и секунды. `%` — остаток от деления, как в C#: `ms % DAY` — то, что осталось после целых дней, из него берём целые часы, и так далее. Константы `HOUR`, `DAY` вместо `3600000` и `86400000` — чтобы код читался без калькулятора.
- **`pad`** добавляет ноль слева: `7` → `"07"`. `padStart(2, "0")` — «дополни строку до 2 символов нулями в начале», как `PadLeft` в C#.

### Самостоятельно. Расшифруй остаток времени

До старта осталось `90_061_000` миллисекунд. Знаки подчёркивания помогают читать длинное число. Сначала переведи его в секунды, затем выдели полные сутки, часы и минуты. Какие четыре значения увидит покупатель?

<details>
<summary>Сверить расчёт</summary>

Всего 90 061 секунда. Вычитаем 86 400 секунд за полные сутки и получаем 3 661. После вычитания часа остаётся 61 секунда, после вычитания минуты — одна. На таймере будет **01 дн 01 ч 01 мин 01 сек**.

Если в поле часов получилось 25, ты посчитал все часы вместе с полными сутками. Именно поэтому в `splitTime` перед делением на `HOUR` берут остаток `ms % DAY`.

</details>

## Шаг 3. Таймер на странице

Создай `src/sale-banner.ts`. В `sale.ts` мы уже решили, сколько времени осталось. Теперь нужно вывести результат в баннере и обновлять его каждую секунду.

Сначала прочитай код от `const state` до последнего вызова `setText`. Это одно обновление экрана. Затем посмотри на последние две строки функции и найди, кто запускает первое обновление и кто отвечает за последующие.

```ts
import { getSaleState, pad, splitTime } from "./sale.js";
import { setText } from "./dom.js";

const PHASE_LABELS = {
  before: "До старта распродажи",
  running: "До конца распродажи",
  finished: "Распродажа завершена",
};

export function startSaleTimer(preview?: Date): void {
  const timer = document.querySelector<HTMLDivElement>("#sale-timer");
  if (timer === null) {
    return;
  }

  const startedAt = Date.now();
  const tick = (): void => {
    const now = preview === undefined
      ? new Date()
      : new Date(preview.getTime() + (Date.now() - startedAt));
    const state = getSaleState(now);
    setText("#sale-label", PHASE_LABELS[state.phase]);

    const time = splitTime(state.msLeft);
    setText("#timer-days", pad(time.days));
    setText("#timer-hours", pad(time.hours));
    setText("#timer-minutes", pad(time.minutes));
    setText("#timer-seconds", pad(time.seconds));

    if (state.phase === "finished") {
      timer.hidden = true;
      clearInterval(intervalId);
    }
  };

  const intervalId = setInterval(tick, 1000);
  tick();
}
```

- При вызове `startSaleTimer()` текущее время даёт `new Date()`. Если передать `preview`, таймер стартует с выбранного момента. Например, через 2 секунды после запуска с 23:59:55 выражение `Date.now() - startedAt` даст примерно 2000 мс, и на учебных часах будет 23:59:57.
- **`PHASE_LABELS[state.phase]`** — подпись выбирается по фазе, без цепочки `if`. Если в объекте забыть одну из фаз, TypeScript заметит (опыт 2).
- **`tick`** — один «тик» часов: узнать фазу, обновить подпись и четыре числа. Модуль только **показывает**, а считает `sale.ts`.
- **`setInterval(tick, 1000)`** планирует повторные вызовы. Браузер может задержать их, особенно в фоновой вкладке. Поэтому каждый раз мы заново вычисляем остаток по часам. Если просто вычитать единицу при каждом вызове, отсчёт начнёт отставать.
- **`tick()`** заполняет баннер сразу. Порядок последних двух строк важен. Если акция уже закончилась, первый же вызов `tick()` скроет таймер и остановит интервал. К этому моменту `intervalId` уже должен быть получен.
- **`if (timer === null)`** завершает функцию на страницах без баннера. Благодаря этой проверке корзина и библиотека не запускают лишние интервалы. В опыте 1 разберём, как TypeScript учитывает эту проверку внутри `tick`.

## Шаг 4. Разметка таймера

В `index.html` в баннере, между абзацем про скидки и кнопкой «Смотреть игры», добавь:

```html
        <p class="sale-label" id="sale-label">До старта распродажи</p>
        <div class="timer" id="sale-timer" role="timer">
          <div class="timer-cell"><span class="timer-value" id="timer-days">00</span> дн</div>
          <div class="timer-cell"><span class="timer-value" id="timer-hours">00</span> ч</div>
          <div class="timer-cell"><span class="timer-value" id="timer-minutes">00</span> мин</div>
          <div class="timer-cell"><span class="timer-value" id="timer-seconds">00</span> сек</div>
        </div>
```

`role="timer"` подсказывает экранным читалкам, что это таймер. Они не будут зачитывать каждую секунду вслух.

В `src/main.ts` добавь импорт в начало файла рядом с остальными импортами.

```ts
import { startSaleTimer } from "./sale-banner.js";
```

Ниже, перед комментарием «Кнопки карточек» и **вне обработчика кликов**, добавь вызов. Таймер должен запускаться один раз при открытии страницы.

```ts
// ===== Распродажа и «Игра дня» =====
startSaleTimer();
```

Сохрани изменения, дождись сборки и открой витрину. Сверь надпись с текущей датой. Оформление добавим в шаге 7.

### Опыт. Пять секунд до начала

Временно **замени** единственный вызов `startSaleTimer();` в `main.ts` следующей строкой. Если оставить оба вызова, два интервала будут записывать разное время в одни и те же элементы.

```ts
startSaleTimer(new Date("2026-12-19T23:59:55+03:00"));
```

> ✅ **Контрольная точка 1.** После обновления осталось около пяти секунд до старта. Затем надпись меняется с «До старта распродажи» на «До конца распродажи», а в поле дней появляется 21. Это смена точки отсчёта. Теперь часы показывают время до 10 января.

Верни `startSaleTimer();` без аргумента. В конце работы проверим вторую границу акции.

## Шаг 5. Игра дня

Покупатель открыл витрину утром, а потом обновил страницу вечером. Как показать ему ту же игру? `Math.random()` при каждом запуске мог бы выбрать другую. Используем календарную дату на компьютере покупателя. Пока дата, состав и порядок каталога одинаковы, индекс будет тем же.

Добавь в конец `src/sale.ts` функцию ниже. Ей нужен непустой массив. При вызове мы проверим его длину.

```ts
export function pickGameOfDay(allGames: Game[], date: Date): Game {
  const dayNumber = date.getFullYear() * 10000 + (date.getMonth() + 1) * 100 + date.getDate();
  return allGames[dayNumber % allGames.length];
}
```

Для 6 ноября 2026 года получится число `20261106`. При 12 играх `20261106 % 12` даёт индекс `6`, а `20261107 % 12` — индекс `7`. Индекс `6` указывает на седьмой элемент массива. У самой игры может быть любой `id`.

Обрати внимание на `getMonth() + 1`. В ноябре метод вернёт `10`, а для записи даты нужен месяц `11`. Здесь берём местную дату покупателя. Границы распродажи при этом по-прежнему заданы по Москве.

В `index.html` найди `<section id="catalog">`. Сразу перед ним, после закрывающего тега баннера, вставь отдельную секцию. Оставь её за пределами сетки каталога, иначе фильтрация удалит «Игру дня».

```html
    <section class="deal-of-day" id="deal-of-day" hidden>
      <h2>Игра дня</h2>
      <div class="deal-of-day-content"></div>
    </section>
```

Она скрыта, пока скрипт её не заполнит. Если JavaScript не загрузится, пустого заголовка «Игра дня» никто не увидит.

В начало `src/main.ts` добавь ещё один импорт. Импорт `startSaleTimer` из `sale-banner.js` оставь на месте.

```ts
import { pickGameOfDay } from "./sale.js";
```

Сразу после вызова `startSaleTimer();` добавь объявление функции. Обрати внимание, что для выбора мы передаём полный массив `games`. Поэтому поиск и сортировка в каталоге не изменят «Игру дня».

```ts
const dealOfDay = document.querySelector<HTMLElement>("#deal-of-day");

function renderDealOfDay(): void {
  if (dealOfDay === null || games.length === 0) {
    return;
  }
  const game = pickGameOfDay(games, new Date());
  const card = createGameCard(game, { inCart: cart.has(game.id), wished: wishlist.has(game.id) });

  const about = document.createElement("div");
  about.className = "deal-of-day-about";
  const title = document.createElement("h3");
  title.textContent = game.title;
  const description = document.createElement("p");
  description.textContent = game.description;
  const link = document.createElement("a");
  link.className = "button";
  link.href = `game.html?id=${game.id}`;
  link.textContent = "Подробнее об игре";
  about.append(title, description, link);

  dealOfDay.querySelector(".deal-of-day-content")?.replaceChildren(card, about);
  dealOfDay.hidden = false;
}
```

**Сразу посмотри результат.** В конце `main.ts` вставь вызов `renderDealOfDay();` между `renderCatalog();` и `renderCart();`. Одно объявление функции не создаст карточку.

> ✅ **Контрольная точка 2.** Запомни название игры под баннером. Нажми F5, затем введи в поиске `minecraft`. Каталог пуст, а выбранная игра по-прежнему видна. Сбрось фильтры и найди её вторую карточку в каталоге.

Карточку строит знакомая `createGameCard` из №08. Общий обработчик кликов из №09 уже реагирует на её кнопки. Попробуй переключить сердечко у одной копии и посмотри на вторую **до обновления страницы**. В следующем шаге научим обработчик менять обе карточки одновременно.

## Шаг 6. «Желаемое» в библиотеке

Открой `library.html`. Найди заголовок «Желаемое» и замени **всю его секцию** от `<section>` до соответствующего `</section>` включительно. Код ниже уже содержит заголовок. Сохрани соседний раздел «Купленные игры».

```html
    <section>
      <h2>Желаемое</h2>
      <div class="catalog-grid" id="wishlist-grid"></div>
      <div class="empty-state" id="wishlist-empty" hidden>
        <p>В желаемом пока пусто. Нажми ♡ на карточке игры, чтобы не пропустить скидку.</p>
        <a class="button" href="index.html#catalog">В каталог</a>
      </div>
    </section>
```

«Купленные игры» пока остаются нарисованными: покупки появятся вместе с сервером в №22.

В `src/main.ts` после закрывающей скобки функции `renderDealOfDay`, перед общим обработчиком кликов, добавь код ниже. Сравни отбор игр с `getCartGames` из №11. Почему здесь каждой карточке можно сразу передать `wished: true`?

```ts
// ===== Библиотека: желаемое =====
const wishlistGrid = document.querySelector<HTMLDivElement>("#wishlist-grid");
const wishlistEmpty = document.querySelector<HTMLDivElement>("#wishlist-empty");

function renderWishlist(): void {
  if (wishlistGrid === null) {
    return;
  }
  const wishedGames = games.filter((game) => wishlist.has(game.id));
  wishlistGrid.replaceChildren(
    ...wishedGames.map((game) => createGameCard(game, { inCart: cart.has(game.id), wished: true })),
  );
  if (wishlistEmpty !== null) {
    wishlistEmpty.hidden = wishedGames.length > 0;
  }
}
```

В конце файла после `renderCart();` добавь вызов `renderWishlist();`. Открой библиотеку. Убедись, что названия совпадают с отмеченными играми на витрине. Все они уже прошли проверку `wishlist.has(game.id)`, поэтому у каждой карточки сердце закрашено.

### Один номер игры, несколько кнопок

Представь, что сегодня выбрана Neon Circuit. В баннере и каталоге есть две разные кнопки с одинаковым `data-game-id="3"`. Щелчок меняет **одну запись** в `wishlist`. Затем нужно обновить **обе кнопки**, иначе покупатель увидит разные отметки.

В `src/main.ts` найди общий обработчик `document.addEventListener("click", …)`. Сохрани проверку `event.target instanceof Element` в начале. Замени участок от `const buyButton` до строки `const removeButton`, **не включая её**. Ветка удаления из корзины и конец обработчика остаются на месте.

```ts
  const buyButton = event.target.closest<HTMLButtonElement>(".buy-button");
  if (buyButton !== null) {
    const id = Number(buyButton.dataset.gameId);
    if (!Number.isSafeInteger(id) || id <= 0) {
      return;
    }
    cart.add(id);
    saveIds("cart", cart);
    updateCartCount();
    const selector = '.buy-button[data-game-id="' + id + '"]';
    for (const button of document.querySelectorAll<HTMLButtonElement>(selector)) {
      button.textContent = "В корзине ✓";
      button.disabled = true;
    }
    return;
  }

  const wishButton = event.target.closest<HTMLButtonElement>(".wish-button");
  if (wishButton !== null) {
    const id = Number(wishButton.dataset.gameId);
    if (!Number.isSafeInteger(id) || id <= 0) {
      return;
    }
    if (wishlist.has(id)) {
      wishlist.delete(id);
    } else {
      wishlist.add(id);
    }
    saveIds("wishlist", wishlist);
    const isWished = wishlist.has(id);
    const selector = '.wish-button[data-game-id="' + id + '"]';
    for (const button of document.querySelectorAll<HTMLButtonElement>(selector)) {
      button.setAttribute("aria-pressed", String(isWished));
      button.textContent = isWished ? "♥" : "♡";
    }
    renderWishlist();
    return;
  }
```

Разбери одно нажатие ♡ по порядку.

1. `closest` находит нажатую кнопку. Проверка номера исключает `NaN`, дробные и неположительные значения.
2. `wishlist.has(id)` подсказывает, добавить номер или удалить. `saveIds` сохраняет результат один раз.
3. Для Neon Circuit получается селектор `.wish-button[data-game-id="3"]`. Цикл меняет значок и `aria-pressed` у всех совпадений. Если переключать само множество внутри цикла, две копии игры отменят изменение друг друга.
4. `renderWishlist()` заново отбирает игры для библиотеки. На витрине нет `#wishlist-grid`, поэтому функция сразу завершится.

Сравни конец `main.ts` с фрагментом ниже. Оба новых вызова ты уже добавил. Каждая строка должна встречаться в этом блоке один раз.

```ts
fillGenres();
renderCatalog();
renderDealOfDay();
renderCart();
renderWishlist();
updateCartCount();
```

> ✅ **Контрольная точка 3.** На витрине переключи сердце у «Игры дня». Обе карточки должны измениться сразу. Оставь сердце закрашенным, открой библиотеку и сними отметку там. Карточка исчезнет без F5. После возврата в каталог оба сердца будут пустыми.

## Шаг 7. Оформление

В `css/styles.css` после правила для `body` добавь:

```css
[hidden] {
  display: none !important;
}
```

Зачем это, если атрибут `hidden` и так прячет элемент? Попробуй без этого правила в опыте 4. Коротко: `hidden` прячет элемент через встроенное правило браузера `display: none`, а наше `.timer { display: flex; }` его перебивает. Правило `[hidden]` с `!important` говорит: «спрятано — значит спрятано, какой бы `display` ни был у класса».

Перед разделом «Узкие экраны» добавь (номера следующих разделов увеличь на 1):

```css
/* ===== 13. Распродажа ===== */
.sale-label {
  display: inline-block;
  margin: 0 0 8px;
  padding: 4px 12px;
  background-color: var(--color-surface-raised);
  color: var(--color-accent);
  border-radius: 999px;
  font-size: 14px;
  font-weight: 700;
}

.timer {
  display: flex;
  gap: 8px;
  margin: 0 0 20px;
}

.timer-cell {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 64px;
  padding: 8px 4px;
  background-color: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  color: var(--color-text-muted);
  font-size: 13px;
}

.timer-value {
  color: var(--color-text);
  font-size: 1.6rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  line-height: 1.2;
}

.deal-of-day-content {
  display: grid;
  grid-template-columns: 240px 1fr;
  align-items: center;
  gap: 32px;
  padding: 24px;
  background: linear-gradient(120deg, var(--color-surface-raised), var(--color-surface));
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
}

.deal-of-day-about h3 {
  font-size: 1.75rem;
}

.deal-of-day-about p {
  color: var(--color-text-muted);
  font-size: 1.1rem;
}
```

И внутрь `@media (max-width: 700px)`, в конец:

```css
  .deal-of-day-content {
    grid-template-columns: 1fr;
  }

  .timer-cell {
    flex: 1;
    min-width: 0;
  }
```

**`font-variant-numeric: tabular-nums`** делает все цифры шрифта одной ширины. Без этого «1» уже, чем «8», и числа таймера дрожат каждую секунду: ячейка то сжимается, то расширяется. Убери это свойство в DevTools и посмотри на секунды.

> ✅ **Проверь себя:**
> - Сверь подпись с текущей датой. Если акция завершилась, проверь тикающий таймер в опыте 3. Секунды выводятся как `07` и не дрожат.
> - Если «Игра дня» уже в корзине, сначала удали её на странице корзины. Вернись на витрину и добавь игру через каталог. Счётчик увеличился на 1, обе кнопки покупки стали недоступны.
> - Открой «Подробнее об игре». Сравни название с карточкой. Вернись по ссылке «Все игры» и убедись, что выбор сохранился.
> - Открой библиотеку и сними оставшиеся отметки. После удаления последней карточки появится подсказка «В желаемом пока пусто». Перейди по ссылке «В каталог».
> - Окно уже 700 px: ячейки таймера делят ширину поровну, «Игра дня» в одну колонку.

![Витрина с таймером и «Игрой дня»](/materials/mediahub/assets/screenshots/lab12-result.webp)

![Желаемое в библиотеке](/materials/mediahub/assets/screenshots/lab12-library.webp)

<details>
<summary>Полный src/main.ts</summary>

```ts
import { games } from "./data.js";
import type { Genre } from "./models.js";
import { getGenres, selectGames, type CatalogFilters, type SortOrder } from "./filters.js";
import { createGameCard } from "./render.js";
import { findGameFromUrl, renderGamePage } from "./game-page.js";
import { loadIds, saveIds } from "./storage.js";
import { calculateTotals, createCartRow, getCartGames, getPromoPercent } from "./cart.js";
import { formatPrice } from "./price.js";
import { setText } from "./dom.js";
import { pickGameOfDay } from "./sale.js";
import { startSaleTimer } from "./sale-banner.js";

// ===== Состояние: корзина и желаемое =====
const cart = loadIds("cart");
const wishlist = loadIds("wishlist");

const cartCount = document.querySelector<HTMLSpanElement>("#cart-count");

function updateCartCount(): void {
  if (cartCount !== null) {
    cartCount.textContent = String(cart.size);
  }
}

// ===== Элементы витрины =====
const catalogGrid = document.querySelector<HTMLDivElement>("#catalog-grid");
const catalogTitle = document.querySelector<HTMLHeadingElement>("#catalog-title");
const catalogStatus = document.querySelector<HTMLParagraphElement>("#catalog-status");
const emptyState = document.querySelector<HTMLDivElement>("#empty-state");

const filtersForm = document.querySelector<HTMLFormElement>("#filters");
const searchInput = document.querySelector<HTMLInputElement>("#search");
const genreSelect = document.querySelector<HTMLSelectElement>("#genre");
const priceSelect = document.querySelector<HTMLSelectElement>("#max-price");
const sortSelect = document.querySelector<HTMLSelectElement>("#sort");
const saleCheckbox = document.querySelector<HTMLInputElement>("#only-sale");

// ===== Фильтры =====
function fillGenres(): void {
  if (genreSelect === null) {
    return;
  }
  for (const genre of getGenres(games)) {
    const option = document.createElement("option");
    option.value = genre;
    option.textContent = genre;
    genreSelect.append(option);
  }
}

function readFilters(): CatalogFilters {
  const maxPrice = priceSelect?.value ?? "";
  return {
    query: searchInput?.value ?? "",
    genre: (genreSelect?.value ?? "") as Genre | "",
    maxPrice: maxPrice === "" ? null : Number(maxPrice),
    onlySale: saleCheckbox?.checked ?? false,
    sort: (sortSelect?.value ?? "rating") as SortOrder,
  };
}

function renderCatalog(): void {
  if (catalogGrid === null) {
    return;
  }

  const found = selectGames(games, readFilters());
  const cards = found.map((game) =>
    createGameCard(game, { inCart: cart.has(game.id), wished: wishlist.has(game.id) }),
  );
  catalogGrid.replaceChildren(...cards);

  if (catalogTitle !== null) {
    catalogTitle.textContent = `Все игры (${games.length})`;
  }
  if (catalogStatus !== null) {
    catalogStatus.textContent = `Найдено: ${found.length} из ${games.length}`;
  }
  if (emptyState !== null) {
    emptyState.hidden = found.length > 0;
  }
}

function resetFilters(): void {
  filtersForm?.reset();
  renderCatalog();
}

filtersForm?.addEventListener("input", renderCatalog);
filtersForm?.addEventListener("submit", (event) => event.preventDefault());

for (const button of document.querySelectorAll<HTMLButtonElement>(".reset-filters")) {
  button.addEventListener("click", resetFilters);
}

// ===== Страница игры =====
const gamePage = document.querySelector<HTMLElement>("#game-page");
const gameNotFound = document.querySelector<HTMLElement>("#game-not-found");

if (gamePage !== null) {
  const game = findGameFromUrl(games);
  if (game === undefined) {
    gamePage.hidden = true;
    if (gameNotFound !== null) {
      gameNotFound.hidden = false;
    }
    document.title = "Игра не найдена — PixelPort";
  } else {
    renderGamePage(game, { inCart: cart.has(game.id), wished: wishlist.has(game.id) });
  }
}

// ===== Страница корзины =====
const cartItems = document.querySelector<HTMLTableSectionElement>("#cart-items");
const cartContent = document.querySelector<HTMLDivElement>("#cart-content");
const cartEmpty = document.querySelector<HTMLDivElement>("#cart-empty");
const discountRow = document.querySelector<HTMLTableRowElement>("#cart-discount-row");
const promoForm = document.querySelector<HTMLFormElement>("#promo-form");
const promoInput = document.querySelector<HTMLInputElement>("#promo");
const checkoutButton = document.querySelector<HTMLButtonElement>("#checkout");

let promoPercent = 0;

function renderCart(): void {
  if (cartItems === null) {
    return;
  }

  const cartGames = getCartGames(games, cart);
  cartItems.replaceChildren(...cartGames.map(createCartRow));

  const totals = calculateTotals(cartGames, promoPercent);
  setText("#cart-subtotal", formatPrice(totals.subtotal));
  setText("#cart-discount", `−${formatPrice(totals.discount)} (−${promoPercent}%)`);
  setText("#cart-total", formatPrice(totals.total));

  if (discountRow !== null) {
    discountRow.hidden = promoPercent === 0;
  }
  if (cartContent !== null) {
    cartContent.hidden = cartGames.length === 0;
  }
  if (cartEmpty !== null) {
    cartEmpty.hidden = cartGames.length > 0;
  }
}

promoForm?.addEventListener("submit", (event) => {
  event.preventDefault();
  const percent = getPromoPercent(promoInput?.value ?? "");
  if (percent === undefined) {
    promoPercent = 0;
    setText("#promo-message", "Такого промокода нет");
  } else {
    promoPercent = percent;
    setText("#promo-message", `Промокод применён: скидка ${percent}%`);
  }
  renderCart();
});

checkoutButton?.addEventListener("click", () => {
  setText("#checkout-message", "Оплата появится, когда у магазина будет свой сервер. Скоро!");
});

// ===== Распродажа и «Игра дня» =====
startSaleTimer();

const dealOfDay = document.querySelector<HTMLElement>("#deal-of-day");

function renderDealOfDay(): void {
  if (dealOfDay === null || games.length === 0) {
    return;
  }
  const game = pickGameOfDay(games, new Date());
  const card = createGameCard(game, { inCart: cart.has(game.id), wished: wishlist.has(game.id) });

  const about = document.createElement("div");
  about.className = "deal-of-day-about";
  const title = document.createElement("h3");
  title.textContent = game.title;
  const description = document.createElement("p");
  description.textContent = game.description;
  const link = document.createElement("a");
  link.className = "button";
  link.href = `game.html?id=${game.id}`;
  link.textContent = "Подробнее об игре";
  about.append(title, description, link);

  dealOfDay.querySelector(".deal-of-day-content")?.replaceChildren(card, about);
  dealOfDay.hidden = false;
}

// ===== Библиотека: желаемое =====
const wishlistGrid = document.querySelector<HTMLDivElement>("#wishlist-grid");
const wishlistEmpty = document.querySelector<HTMLDivElement>("#wishlist-empty");

function renderWishlist(): void {
  if (wishlistGrid === null) {
    return;
  }
  const wishedGames = games.filter((game) => wishlist.has(game.id));
  wishlistGrid.replaceChildren(
    ...wishedGames.map((game) => createGameCard(game, { inCart: cart.has(game.id), wished: true })),
  );
  if (wishlistEmpty !== null) {
    wishlistEmpty.hidden = wishedGames.length > 0;
  }
}

// ===== Кнопки: один обработчик на всю страницу =====
document.addEventListener("click", (event) => {
  if (!(event.target instanceof Element)) {
    return;
  }

  const buyButton = event.target.closest<HTMLButtonElement>(".buy-button");
  if (buyButton !== null) {
    const id = Number(buyButton.dataset.gameId);
    if (!Number.isSafeInteger(id) || id <= 0) {
      return;
    }
    cart.add(id);
    saveIds("cart", cart);
    updateCartCount();
    const selector = '.buy-button[data-game-id="' + id + '"]';
    for (const button of document.querySelectorAll<HTMLButtonElement>(selector)) {
      button.textContent = "В корзине ✓";
      button.disabled = true;
    }
    return;
  }

  const wishButton = event.target.closest<HTMLButtonElement>(".wish-button");
  if (wishButton !== null) {
    const id = Number(wishButton.dataset.gameId);
    if (!Number.isSafeInteger(id) || id <= 0) {
      return;
    }
    if (wishlist.has(id)) {
      wishlist.delete(id);
    } else {
      wishlist.add(id);
    }
    saveIds("wishlist", wishlist);
    const isWished = wishlist.has(id);
    const selector = '.wish-button[data-game-id="' + id + '"]';
    for (const button of document.querySelectorAll<HTMLButtonElement>(selector)) {
      button.setAttribute("aria-pressed", String(isWished));
      button.textContent = isWished ? "♥" : "♡";
    }
    renderWishlist();
    return;
  }

  const removeButton = event.target.closest<HTMLButtonElement>(".remove-button");
  if (removeButton !== null) {
    cart.delete(Number(removeButton.dataset.gameId));
    saveIds("cart", cart);
    updateCartCount();
    renderCart();
  }
});

fillGenres();
renderCatalog();
renderDealOfDay();
renderCart();
renderWishlist();
updateCartCount();
```

</details>

## 🔧 Сломай нарочно

**Опыт 1. Обычная функция вместо стрелочной.** В `sale-banner.ts` замени `const tick = (): void => {` на `function tick(): void {`, а `};` в конце функции — на `}`. Собери:

```text
src/sale-banner.ts(27,7): error TS18047: 'timer' is possibly 'null'.
```

Но ведь проверка `if (timer === null) return;` стоит выше! Дело в том, что объявление `function` **поднимается** (hoisting) в начало функции `startSaleTimer`, и его можно вызвать ещё до проверки. TypeScript не может гарантировать, что к моменту вызова `timer` уже проверен, и честно предупреждает. Стрелочная функция в `const` существует только с той строки, где объявлена, то есть после проверки. Верни `const tick = (): void => {`.

**Опыт 2. Забытая фаза.** Удали из `PHASE_LABELS` строку с `finished`. Собери:

```text
src/sale-banner.ts(17,28): error TS7053: Element implicitly has an 'any' type because expression of type 'SalePhase' can't be used to index type '{ before: string; running: string; }'.
  Property 'finished' does not exist on type '{ before: string; running: string; }'.
```

TypeScript знает, что `state.phase` может быть `"finished"`, и видит, что подписи для этого случая нет. Без проверки 11 января на сайте было бы написано `undefined`. Верни строку.

**Опыт 3. Граница окончания акции.** В шаге 4 ты видел смену `before` на `running`. Теперь запустим часы за пять секунд до конца. Предскажи, что произойдёт с подписью и числами в момент окончания акции. В `src/main.ts` временно замени единственный вызов `startSaleTimer();` строкой ниже.

```ts
startSaleTimer(new Date("2027-01-10T23:59:54+03:00"));
```

После сборки нажми F5. Сначала видно «До конца распродажи», затем числа исчезнут и появится «Распродажа завершена». Сравни время перехода с таблицей в шаге 2. Теперь замени в том же вызове дату на `2027-01-11T12:00:00+03:00`. После сборки и F5 таймер должен быть скрыт с самого начала. Оставь эту дату для опытов 4 и 5.

**Опыт 4. Спрятанный, но видимый.** Временно удали правило `[hidden]` из CSS. В DevTools → Elements проверь, как `.timer { display: flex; }` перебивает скрытие таймера. Верни правило.

**Опыт 5. Таймер, который не останавливается.** В начале `tick` добавь `console.log("tick");`. В завершённой фазе после F5 увидишь одно сообщение. Закомментируй `clearInterval(intervalId);`, пересобери и обнови страницу. Сообщения повторяются каждую секунду. Верни `clearInterval`, убери лог и восстанови `startSaleTimer();` без аргумента. Пересобери проект.

## Дополнительные квесты

### ★★ Дни, дня, день

Сделай подписи под числами по-русски правильными: «1 день», «2 дня», «5 дней», «21 день», «11 дней» — и так же для часов, минут и секунд. Напиши функцию `plural(n: number, forms: [string, string, string]): string`. Подсказка: смотри на остаток от деления на 10 и на 100.

### ★★ Часы из адреса

Чтобы показывать преподавателю фазы без правки кода, сделай «тестовые часы»: если открыть `index.html?now=2026-12-25T12:00:00%2B03:00`, таймер считает от этого момента и идёт дальше секунда за секундой. Без параметра — настоящее время. Понадобится `URLSearchParams` из №10 и разница между «тестовым сейчас» и настоящим временем на момент загрузки.

### ★★★ Скидки только во время распродажи

Сейчас скидки действуют всегда. Сделай, как в настоящих магазинах: до 20 декабря цены полные, а бейджи скидок вместо «−40%» показывают «скоро −40%». Во время распродажи цены со скидкой, после — снова полные. Учти все места, где видна цена: витрина, «Игра дня», страница игры, корзина. Подсказка: `finalPrice` должна узнать, идёт ли распродажа, — подумай, как передать ей «сейчас», чтобы её по-прежнему можно было проверить для любой даты.

## Вопросы к защите

1. Что вернёт `getMonth()` в декабре? Где в твоём коде это учтено?
2. Зачем в строках дат `+03:00`?
3. Чем `setInterval` отличается от `setTimeout`? Как остановить таймер и когда твой таймер останавливается?
4. Зачем в `startSaleTimer` вызывать `tick()` вручную, если есть `setInterval`?
5. Почему `getSaleState` принимает `now` параметром?
6. Как выбирается «Игра дня»? Почему не `Math.random()`?
7. Почему с `function tick()` TypeScript ругается на `timer`, а со стрелочной функцией — нет?
8. Зачем правило `[hidden] { display: none !important; }`?

## Если не получилось

- **Время скачет между двумя значениями.** Найди все вызовы `startSaleTimer` в `main.ts`. Убедись, что запускается только один интервал и запуск находится вне `renderCatalog`.
- **Надпись о завершении видна вместе с нулями.** Открой `#sale-timer` в DevTools. Если есть атрибут `hidden`, проверь правило `[hidden]` в `css/styles.css`.
- **«Игра дня» отсутствует.** Найди вызов `renderDealOfDay()` в конце файла и проверь, что `.deal-of-day-content` находится внутри `#deal-of-day`.
- **Меняется только одно сердце.** Сравни `data-game-id` у двух копий и убедись, что цикл проходит по результату `querySelectorAll`.
- **В библиотеке осталась карточка с пустым сердцем.** Проверь, что `renderWishlist()` вызывается после сохранения множества и до `return` в ветке сердечка.

## Сдача

Покажи смену фазы за пять секунд и объясни, почему обновляются две карточки одной игры. Перед сдачей верни `startSaleTimer();` без аргумента, убери временный вывод в консоль и останови `watch` сочетанием Ctrl+C. Если сборка завершится с ошибкой, исправь её до коммита.

```bash
npm run build
git add src js index.html library.html css/styles.css
git status
git commit -m "Add sale countdown, game of the day and wishlist page"
git push
```

Проверь на `github.io`, что фаза соответствует сегодняшней дате. «Желаемое» на телефоне своё, у каждого браузера отдельное хранилище.

В №13 каталог переедет из `data.ts` в JSON. Найди в `main.ts` функции, которым нужен заполненный массив `games`. Подумай, какие из них придётся вызывать после загрузки данных.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `new Date()` / `new Date("2026-12-20T00:00:00+03:00")` | Сейчас / конкретный момент |
| `date.getTime()` | Миллисекунды с 01.01.1970 |
| `getFullYear()`, `getMonth()`, `getDate()` | Год, месяц **0–11**, число |
| `date1 < date2`, `date2.getTime() - date1.getTime()` | Сравнить даты / разница в мс |
| `setInterval(fn, ms)` / `clearInterval(id)` | Повторять каждые `ms` / остановить |
| `setTimeout(fn, ms)` | Вызвать один раз через `ms` |
| `a % b` | Остаток от деления |
| `str.padStart(2, "0")` | Дополнить слева: `"7"` → `"07"` |
| `type Phase = "a" \| "b"` | Тип из нескольких строк (как `enum`) |
| `[hidden] { display: none !important; }` | `hidden` всегда прячет |
| `font-variant-numeric: tabular-nums` | Цифры одной ширины |
