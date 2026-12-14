---
title: "Корзина"
description: "Практическая работа №11 по созданию игрового магазина PixelPort. Корзина."
slug: "mediahub/lab-11"
courseId: "mediahub"
number: 11
order: 110
status: "published"
demo: false
---

![Игры добавляются в корзину, переживают перезагрузку, работает промокод и удаление](/materials/mediahub/assets/screenshots/lab11-cart.gif)

> **Сегодня ты сделаешь:** настоящую корзину. Она помнит игры после перезагрузки страницы и при переходе между страницами, считает сумму, принимает промокод и показывает спящего кота, когда в ней пусто. «Желаемое» тоже перестанет забываться.

## Тикет PIX-011

![Аня катит тележку с играми, над ней крутится стрелка обновления](/materials/mediahub/assets/tickets/pix-011.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Покупатели жалуются: положили три игры в корзину, открыли страницу корзины — а там совсем другие две игры, ещё из прототипа. А после обновления страницы пропадает вообще всё. Так мы ничего не продадим! Корзина должна помнить выбор, считать итог, давать удалить лишнее. И давай сразу промокоды — маркетинг хочет запустить PIXEL10 на минус 10%.

**Критерии приёмки**

- [ ] Игры в корзине и в «Желаемом» сохраняются после F5 и при переходе на любую страницу сайта.
- [ ] Счётчик в шапке одинаковый на всех страницах.
- [ ] Страница корзины строится из сохранённых данных: обложка, название-ссылка, цена со скидкой, «Удалить».
- [ ] Внизу таблицы сумма и итог; промокод `PIXEL10` даёт −10%, `WINTER25` — −25%, регистр не важен.
- [ ] Неизвестный промокод — сообщение «Такого промокода нет».
- [ ] Пустая корзина — картинка, текст и ссылка в каталог.
- [ ] Данные разных студентов на одном компьютере не смешиваются.
- [ ] Испорченные данные в хранилище не ломают сайт.

## Что понадобится

Понадобится одна картинка из [архива изображений](/materials/mediahub/downloads/pixelport-images.zip). Если она уже есть в проекте, переходи дальше.

| Файл | Где |
| --- | --- |
| `img/states/empty-cart.png` | «Корзина пуста» |

Перечитай пункт 4 [памятки общего компьютера](/materials/mediahub/%D0%9F%D0%B0%D0%BC%D1%8F%D1%82%D0%BA%D0%B0_%D0%BE%D0%B1%D1%89%D0%B5%D0%B3%D0%BE_%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%B0.md) — сегодня он станет кодом.

Продолжай проект из №10. Открой `index.html` через Live Server. Запусти `npm run watch`, если он ещё не работает. При ручной сборке выполняй `npm run build` после правок в TypeScript.

**Воспроизведи жалобу.** Добавь Neon Circuit в корзину, отметь сердечком другую игру и нажми F5. Посмотри на счётчик и обе кнопки. Теперь открой `cart.html`. Почему на странице видны две игры, даже когда счётчик показывает ноль?

Здесь две отдельные задачи. Сначала научим каждую страницу восстанавливать выбор покупателя. Затем заменим две строки таблицы из №02 играми из этого набора.

## Шаг 1. Память браузера

Вспомни Гошу из №07: «нажми F5 — куда делась корзина?» Переменные JavaScript живут, пока открыта страница. Переход на другую страницу или перезагрузка — и скрипт начинает с нуля.

Чтобы данные пережили перезагрузку, их нужно положить **вне страницы**. У браузера для этого есть **`localStorage`** — небольшое хранилище «ключ → значение»:

- хранится на компьютере пользователя, в профиле браузера;
- переживает перезагрузку, закрытие вкладки и даже перезапуск браузера;
- записи разделены по протоколу, имени хоста и порту. Например, `http://localhost:5500` и `http://127.0.0.1:5500` дают разные хранилища. Переход с `index.html` на `game.html?id=3` по ссылке внутри одного сайта сохраняет доступ к тем же записям;
- хранит **только строки**, до нескольких мегабайт.

Открой витрину и в **DevTools → Console** выполни по одной только первые две команды. Третью оставь до обновления страницы. В примере замени `is31-ivanov` своим кодом группы и фамилией. Используй этот же код до конца работы.

```js
localStorage.setItem("pixelport:is31-ivanov:demo", "мир");
localStorage.getItem("pixelport:is31-ivanov:demo"); // "мир"
localStorage.removeItem("pixelport:is31-ivanov:demo");
```

После первых двух команд открой **Application → Storage → Local storage** и выбери адрес витрины. Если вкладка Application не видна, раскрой меню `»`. Найди свой ключ с окончанием `:demo`, нажми F5 и убедись, что значение сохранилось. Теперь выполни третью команду и повтори вторую. Для удалённого ключа `getItem` вернёт `null`. На общем компьютере удаляй только свои учебные записи.

**Как сохранить множество?** Корзина в `main.ts` имеет тип `Set<number>`. Сравни результаты команд в консоли. Обрати внимание, на каком шаге в строке появляются номера игр.

```js
JSON.stringify(new Set([3, 7]));      // "{}"
JSON.stringify([...new Set([3, 7])]); // "[3,7]"
JSON.parse("[3,7]");                  // [3, 7]
new Set(JSON.parse("[3,7]")).has(3);  // true
```

`JSON.stringify` не перечисляет элементы `Set`. Оператор `...` раскладывает их в массив, который уже можно записать в JSON. Обратный путь состоит из двух действий. `JSON.parse` восстанавливает массив, а `new Set` возвращает нам знакомые методы `has`, `add` и `delete`.

**Почему достаточно номеров?** Если завтра у Neon Circuit изменится цена, в корзине по-прежнему будет номер `3`. Название, обложку и актуальную цену мы получим из `games` при открытии корзины.

## Шаг 2. Модуль хранилища

Создай `src/storage.ts`. Начни с ключа. Замени `is31-ivanov` своим кодом сразу, до первого сохранения. Сравни, какие строки вернёт `storageKey` для аргументов `"cart"` и `"wishlist"`.

```ts
// Код студента: у каждого на общем компьютере свой, например "is31-petrova"
const STUDENT_CODE = "is31-ivanov";

function storageKey(name: string): string {
  return `pixelport:${STUDENT_CODE}:${name}`;
}
```

Добавь ниже чтение и запись. Разбери сначала короткую функцию `saveIds` в конце примера. Затем прочитай `loadIds` и найди, что она вернёт при первом открытии сайта, когда записи ещё нет.

```ts
export function loadIds(name: string): Set<number> {
  const raw = localStorage.getItem(storageKey(name));
  if (raw === null) {
    return new Set();
  }

  try {
    const parsed: unknown = JSON.parse(raw);
    if (Array.isArray(parsed)) {
      const ids = parsed.filter((id): id is number =>
        typeof id === "number" && Number.isSafeInteger(id) && id > 0
      );
      return new Set(ids);
    }
  } catch {
    // В хранилище лежит не JSON — считаем, что данных нет
  }

  return new Set();
}

export function saveIds(name: string, ids: Set<number>): void {
  localStorage.setItem(storageKey(name), JSON.stringify([...ids]));
}
```

На общем компьютере у студентов может совпадать адрес Live Server и профиль браузера. Код в ключе отделяет твою корзину `pixelport:is31-ivanov:cart` от других учебных корзин. Все записи видны в DevTools. Сохраняй здесь только учебные данные.

**`loadIds`** — самая осторожная функция в проекте, потому что читает данные, которые мы не контролируем. Пользователь мог отредактировать их в DevTools, их могла оставить старая версия сайта, они могли просто испортиться.

- **`getItem` вернул `null`** — ключа ещё нет, корзина пустая.
- **`JSON.parse` может бросить исключение**, если строка не JSON. **`try { … } catch { … }`** работает как в C#: если внутри `try` что-то пошло не так, выполнение переходит в `catch`, и программа не падает.
- **`unknown`** — тип «что-то, но неизвестно что». `JSON.parse` может вернуть что угодно: число, строку, объект. Тип `unknown` не даёт пользоваться значением, пока мы не проверим, что это такое (опыт 4).
- `Array.isArray` проверяет, что получен массив. `filter` оставляет только положительные целые числа, которые JavaScript хранит точно. Запись `id is number` сообщает TypeScript тип прошедших проверку элементов. `Set` убирает повторы.

**`saveIds`** обратная: множество → массив (`[...ids]`, как в №09) → строка JSON → в хранилище.

### Самостоятельно. Что попадёт в корзину

Представь, что по твоему ключу хранится строка `[3,"7",3,-1,7.5,10]`. Пройди по `loadIds` и выпиши результат после каждого действия. Сколько игр покажет счётчик? Менять хранилище для этого задания не нужно.

<details>
<summary>Сверить ход решения</summary>

1. `JSON.parse` вернёт массив из шести элементов. Кавычки у `"7"` сохранят тип строки.
2. `filter` отбросит строку, отрицательное число и дробь. Останется `[3, 3, 10]`.
3. `new Set` оставит два уникальных номера, `3` и `10`. Значение `cart.size` будет равно 2.

</details>

## Шаг 3. Корзина, которая помнит

В `src/main.ts` добавь импорт:

```ts
import { loadIds, saveIds } from "./storage.js";
```

Найди в блоке состояния две строки с `new Set<number>()`. Замени их кодом ниже. Оставь `updateCartCount` на месте. Множества должны загрузиться до первой отрисовки карточек.

```ts
const cart = loadIds("cart");
const wishlist = loadIds("wishlist");
```

Теперь сохраняем после каждого изменения. В общем обработчике кликов после `cart.add(…)` добавь строку:

```ts
    saveIds("cart", cart);
```

В ветке сердечка поставь следующую строку **после закрывающей скобки всего `if … else`**, перед `const isWished`. Так запись обновится и при добавлении игры, и при снятии отметки.

```ts
    saveIds("wishlist", wishlist);
```

Сохрани изменения, дождись сборки и обнови витрину. Для первого опыта используй Neon Circuit и Cloud Bakery. Если по своему ключу уже есть другие игры, запомни их количество и учитывай их при подсчёте.

> ✅ **Контрольная точка 1.** При изначально пустой корзине выполни действия по порядку.
>
> 1. Добавь Neon Circuit и Cloud Bakery в корзину. Отметь третью игру сердечком. В Application найди свои записи с окончаниями `:cart` и `:wishlist`.
> 2. Нажми F5. Счётчик показывает 2, обе покупки отмечены, сердечко закрашено.
> 3. Сними сердечко и снова нажми F5. Оно должно остаться пустым.
> 4. Открой Neon Circuit по ссылке. Кнопка покупки заблокирована, в шапке по-прежнему 2.

Открой `cart.html`. Счётчик уже читает сохранённые номера, но строки таблицы по-прежнему заданы вручную. Оставь обе игры в корзине. На их примере мы посчитаем скидку.

## Шаг 4. Общий помощник

На странице корзины тоже понадобится функция `setText` из `game-page.ts`. Копировать её — плохая идея: копии разойдутся. Вынесем её в отдельный модуль. Создай `src/dom.ts`:

```ts
export function setText(selector: string, text: string): void {
  const element = document.querySelector(selector);
  if (element !== null) {
    element.textContent = text;
  }
}
```

В `src/game-page.ts` удали только объявление `function setText(…)` вместе с телом до парной закрывающей скобки. Оставь все вызовы `setText(…)`. В начало файла к остальным импортам добавь строку ниже.

```ts
import { setText } from "./dom.js";
```

Такое изменение структуры кода с сохранением поведения называется **рефакторингом**. После сборки открой `game.html?id=3`. Если заголовок и жанр заполнились, страница игры успешно использует функцию из нового модуля.

## Шаг 5. Логика корзины

### Сначала посчитай вручную

В корзине Neon Circuit за 599 ₽ и Cloud Bakery за 349 ₽. Это уже цены с учётом скидок на сами игры. Покупатель вводит `PIXEL10`. Какую сумму он увидит в строке «Итого»?

| Что считаем | Действие | Результат |
| --- | --- | --- |
| Сумма до промокода | `599 + 349` | 948 ₽ |
| Скидка по промокоду | `Math.floor(948 * 10 / 100)` | 94 ₽ |
| К оплате | `948 - 94` | 854 ₽ |

По правилам PixelPort отбрасываем копейки у **суммы скидки** один раз для всей корзины. Если отдельно округлить скидку на каждую игру, получится `59 + 34 = 93` ₽. Это на рубль меньше.

### От номеров игр к сумме

Создай `src/cart.ts`. В первом фрагменте найди три операции. `getPromoPercent` определяет процент по коду, `getCartGames` выбирает игры по сохранённым номерам, `calculateTotals` выполняет расчёт из таблицы.

```ts
import type { Game } from "./models.js";
import { finalPrice, formatPrice } from "./price.js";

const PROMO_CODES: Record<string, number> = {
  PIXEL10: 10,
  WINTER25: 25,
};

export interface CartTotals {
  subtotal: number;
  discount: number;
  total: number;
}

export function getPromoPercent(code: string): number | undefined {
  return PROMO_CODES[code.trim().toUpperCase()];
}

export function getCartGames(allGames: Game[], cart: Set<number>): Game[] {
  return allGames.filter((game) => cart.has(game.id));
}

export function calculateTotals(cartGames: Game[], promoPercent: number): CartTotals {
  const subtotal = cartGames.reduce((sum, game) => sum + finalPrice(game), 0);
  const discount = Math.floor((subtotal * promoPercent) / 100);
  return { subtotal, discount, total: subtotal - discount };
}
```

В `reduce` начальное значение суммы задано последним аргументом `0`. Если в массиве сначала идёт Neon Circuit, накопленная сумма меняется так: `0 → 599 → 948`. Если корзина пуста, функция сразу вернёт начальное значение. Числа остаются числами до вывода на страницу.

### От игры к строке таблицы

Ниже в том же файле добавь `createCartRow`. Она получает одну игру и создаёт одну строку с тремя ячейками. Сравни `link.href` со ссылкой на карточке из №10 и `dataset.gameId` с кнопками из №09.

```ts
export function createCartRow(game: Game): HTMLTableRowElement {
  const row = document.createElement("tr");

  const gameCell = document.createElement("td");
  const cover = document.createElement("img");
  cover.src = `img/${game.slug}.png`;
  cover.alt = "";
  cover.width = 60;
  cover.height = 80;
  const link = document.createElement("a");
  link.href = `game.html?id=${game.id}`;
  link.textContent = game.title;
  gameCell.append(cover, link);

  const priceCell = document.createElement("td");
  priceCell.textContent = formatPrice(finalPrice(game));

  const actionCell = document.createElement("td");
  const removeButton = document.createElement("button");
  removeButton.type = "button";
  removeButton.className = "button-secondary remove-button";
  removeButton.dataset.gameId = String(game.id);
  removeButton.setAttribute("aria-label", `Удалить из корзины: ${game.title}`);
  removeButton.textContent = "Удалить";
  actionCell.append(removeButton);

  row.append(gameCell, priceCell, actionCell);
  return row;
}
```

- **`Record<string, number>`** — объект-словарь «строка → число», как `Dictionary<string, int>`. `PROMO_CODES["PIXEL10"]` даёт 10. Для неизвестного ключа JavaScript вернёт `undefined`, поэтому в типе результата `getPromoPercent` честно стоит `number | undefined`.
- **`code.trim().toUpperCase()`** — `pixel10`, ` Pixel10 ` и `PIXEL10` считаются одним промокодом.
- **`getCartGames`** перебирает `games`. Поэтому порядок строк совпадает с порядком игр в данных, даже если покупатель добавлял их в обратном порядке.
- **`CartTotals`** объединяет три числа. Поле `subtotal` хранит сумму до промокода, `discount` — скидку в рублях, `total` — сумму к оплате. Процент передаётся в функцию отдельным аргументом.
- **`createCartRow`** строит строку таблицы так же, как `createGameCard` строит карточку. У кнопки «Удалить» класс `remove-button` и `data-game-id`, и её обслужит общий обработчик кликов.

## Шаг 6. Страница корзины из данных

В `cart.html` замени блок от `<main>` до `</main>` включительно. Сохрани шапку со счётчиком, подвал и подключение скрипта. Найди в новой разметке три места для чисел из `CartTotals`.

```html
  <main>
    <h1>Корзина</h1>

    <div id="cart-content">
      <div class="table-scroll">
        <table>
          <thead>
            <tr>
              <th>Игра</th>
              <th>Цена</th>
              <th>Действие</th>
            </tr>
          </thead>
          <tbody id="cart-items"></tbody>
          <tfoot>
            <tr>
              <th>Сумма</th>
              <td colspan="2" id="cart-subtotal"></td>
            </tr>
            <tr id="cart-discount-row" hidden>
              <th>Промокод</th>
              <td colspan="2" id="cart-discount"></td>
            </tr>
            <tr>
              <th>Итого</th>
              <td colspan="2"><strong id="cart-total"></strong></td>
            </tr>
          </tfoot>
        </table>
      </div>

      <form class="promo-form" id="promo-form">
        <label for="promo">Промокод</label>
        <input id="promo" name="promo" type="text" placeholder="Например, PIXEL10" autocomplete="off">
        <button type="submit" class="button-secondary">Применить</button>
      </form>
      <p class="form-message" id="promo-message" aria-live="polite"></p>

      <p><button type="button" id="checkout">Оформить заказ</button></p>
      <p class="form-message" id="checkout-message" aria-live="polite"></p>
    </div>

    <div class="empty-state" id="cart-empty" hidden>
      <img src="img/states/empty-cart.png" alt="" width="240" height="240">
      <h2>Корзина пуста</h2>
      <p>Загляни в каталог — там скидки до 60%.</p>
      <a class="button" href="index.html">В каталог</a>
    </div>
  </main>
```

Тело таблицы `#cart-items` пустое: строки построит скрипт. Строка промокода в итогах скрыта, пока промокод не применён. Блок «Корзина пуста» скрыт, пока в корзине что-то есть. Кнопка «Применить» стала `type="submit"`: Enter в поле промокода тоже применяет его, а отправку формы мы отменим, как в №09.

> ✅ **Контрольная точка 2.** После замены разметки старые строки исчезли. Счётчик в шапке по-прежнему показывает сохранённое количество игр. Таблица заполнится, когда мы вызовем `renderCart` в следующем шаге.

## Шаг 7. Главный модуль рисует корзину

В `main.ts` добавь импорты:

```ts
import { calculateTotals, createCartRow, getCartGames, getPromoPercent } from "./cart.js";
import { formatPrice } from "./price.js";
import { setText } from "./dom.js";
```

В `src/main.ts` перед комментарием «Кнопки карточек» добавь блок ниже. Сначала найди в `renderCart` проверку `cartItems === null`. Она позволяет вызывать функцию на каждой странице, даже если на ней нет таблицы корзины.

```ts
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
```

Сразу под функцией добавь обработчики формы и кнопки оформления. При отправке формы обновится `promoPercent` и заново выполнится `renderCart`. Обрати внимание, какое значение получит `promoPercent`, если после верного кода ввести ошибочный.

```ts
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
```

Теперь найди общий обработчик `document.addEventListener("click", …)`. **Замени его конец** от строки `wishButton.textContent = isWished ? "♥" : "♡";` до закрывающего `});` включительно. Первая строка в примере служит ориентиром и должна остаться в файле один раз.

```ts
    wishButton.textContent = isWished ? "♥" : "♡";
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
```

В конце файла вставь вызов `renderCart();` между `renderCatalog();` и `updateCartCount();`. Так таблица заполнится сразу при открытии страницы.

Проследи за одним нажатием «Удалить». `cart.delete` меняет множество в памяти, `saveIds` сохраняет его для следующей загрузки, `updateCartCount` меняет число в шапке, а `renderCart` пересчитывает сумму и заменяет строки. Если удалить последнюю игру, та же функция скроет таблицу и покажет приглашение в каталог.

Кнопка «Оформить заказ» пока только сообщает, что оплата появится позже. Честно: для настоящей покупки нужен сервер, который проверит цены и запишет заказ. Помнишь «взлом цены» в DevTools из №01? Мы сделаем покупку в №22.

## Шаг 8. Оформление

В `css/styles.css` перед разделом «Узкие экраны» добавь (номера следующих разделов увеличь на 1):

```css
/* ===== 12. Корзина ===== */
.promo-form {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
}

.form-message {
  min-height: 1.6em;
  margin: 8px 0;
  color: var(--color-text-muted);
}

.remove-button {
  padding: 6px 14px;
}
```

`min-height` у строк сообщений резервирует под них место: когда появляется «Промокод применён», кнопка «Оформить заказ» не прыгает вниз.

### Самостоятельно. Проверь пересчёт после удаления

Оставь в корзине только Neon Circuit и Cloud Bakery. Если каких-то игр не хватает, добавь их через витрину. Перед каждым действием предскажи итог, затем сравни его с результатом на странице.

> ✅ **Контрольная точка 3.**
> 1. Введи ` pixel10 ` с пробелами по краям и нажми Enter. Из 948 ₽ вычтено 94 ₽, к оплате 854 ₽.
> 2. Введи `WINTER25`. Скидка стала 237 ₽, итог 711 ₽. Второй код заменил первый.
> 3. Удали Cloud Bakery. Скидка пересчитана для 599 ₽ и составляет 149 ₽. Итог 450 ₽, в шапке 1.
> 4. Введи `FREE`. Появится «Такого промокода нет», строка скидки исчезнет, итог вернётся к 599 ₽.
> 5. Удали последнюю игру и нажми F5. Видны подсказка и ссылка в каталог, счётчик равен 0.

**Что переживёт F5?** Мы сохранили номера игр. Значение `promoPercent` пока живёт только в переменной. Сохранение промокода вынесено в дополнительный квест.

![Корзина с промокодом PIXEL10](/materials/mediahub/assets/screenshots/lab11-result.webp)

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

// ===== Кнопки: один обработчик на всю страницу =====
document.addEventListener("click", (event) => {
  if (!(event.target instanceof Element)) {
    return;
  }

  const buyButton = event.target.closest<HTMLButtonElement>(".buy-button");
  if (buyButton !== null) {
    cart.add(Number(buyButton.dataset.gameId));
    saveIds("cart", cart);
    updateCartCount();
    buyButton.textContent = "В корзине ✓";
    buyButton.disabled = true;
    return;
  }

  const wishButton = event.target.closest<HTMLButtonElement>(".wish-button");
  if (wishButton !== null) {
    const id = Number(wishButton.dataset.gameId);
    if (wishlist.has(id)) {
      wishlist.delete(id);
    } else {
      wishlist.add(id);
    }
    saveIds("wishlist", wishlist);
    const isWished = wishlist.has(id);
    wishButton.setAttribute("aria-pressed", String(isWished));
    wishButton.textContent = isWished ? "♥" : "♡";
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
renderCart();
updateCartCount();
```

</details>

## 🔧 Сломай нарочно

**Опыт 1. Испорченные данные.** Добавь одну игру, открой витрину и скопируй значение своей записи `:cart` во временную вкладку редактора. В DevTools → Application дважды щёлкни по значению этой записи и впиши `привет` без кавычек. Обнови страницу. Счётчик показывает 0, витрина работает. Сработал `catch`.

Теперь посмотрим, что было бы без него. Временно убери из `loadIds` строки `try {`, `} catch {` с комментарием и закрывающей скобкой (оставь проверки внутри), собери и обнови страницу. **Каталог пуст**, а в консоли:

```text
Uncaught SyntaxError: Unexpected token 'п', "привет" is not valid JSON
```

Исключение остановило выполнение `main.ts` при загрузке корзины. Скрипт не дошёл до отрисовки витрины. Верни `try/catch` и восстанови скопированное значение своей записи в Application. Дождись сборки и открой корзину. Сохранённая игра понадобится в следующем опыте.

**Опыт 2. Забыли сохранить.** В ветке «Удалить» закомментируй `saveIds("cart", cart);`. Удали игру из корзины — строка исчезла. Нажми F5 — игра вернулась. Интерфейс показал одно, а в хранилище осталось другое. Верни строку.

**Опыт 3. Два студента за одним компьютером.** Запиши свой `STUDENT_CODE`, затем временно добавь в конец кода суффикс `-demo`. После сборки обнови страницу. При первом использовании такого ключа корзина пуста. Добавь игру и найди в Application свой новый ключ с окончанием `-demo:cart`. Удали только этот временный ключ, верни исходный `STUDENT_CODE` и обнови страницу после сборки. Твой прежний выбор сохранился.

**Проверь восстановление.** В Application запиши в ключ своей корзины `[1,2,null,-1,1,1.5,"3"]` и нажми F5. Останутся две игры. Теперь попробуй `[1,2,9999]`. Счётчик покажет 3, а в таблице будет две строки. `loadIds` проверяет тип и диапазон номера, `getCartGames` находит только существующие игры. Восстанови значение, скопированное в опыте 1, и нажми F5. В №21 разберём удаление игр.

**Опыт 4. Без проверок.** В `loadIds` замени весь `if` с `Array.isArray` на одну строку `return new Set(parsed);`:

```text
src/storage.ts(16,20): error TS2769: No overload matches this call.
  Argument of type 'unknown' is not assignable to parameter of type 'readonly number[] | null | undefined'.
```

Тип `unknown` не даёт сделать вид, что мы знаем, что пришло из хранилища. Если написать `const parsed: any`, ошибка исчезнет. Но тогда в корзину могли бы попасть строки или объекты, и сломалось бы что-нибудь дальше, в совсем другом месте. Верни проверки.

## Дополнительные квесты

### ★★ Промокод не забывается

Сохраняй применённый промокод в `localStorage` (не множество, а одну строку — придётся написать пару своих функций рядом с `loadIds`). После F5 он должен оставаться применённым. Добавь кнопку «Убрать промокод».

### ★★ Синхронизация вкладок

Открой витрину в двух вкладках. Добавь игру в корзину в первой — во второй счётчик не изменится, пока не обновишь её. Исправь это: у `window` есть событие `storage`, которое срабатывает, когда **другая** вкладка того же сайта меняет `localStorage`. В обработчике перечитай корзину и желаемое и перерисуй страницу.

### ★★★ Очистить с возможностью вернуть

Добавь кнопку «Очистить корзину». После нажатия корзина пустеет, а на 5 секунд появляется сообщение «Корзина очищена. Вернуть?» с кнопкой. Нажатие возвращает все игры, а если её не нажать, сообщение исчезает. Понадобятся копия множества перед очисткой, `setTimeout` и `clearTimeout`.

## Вопросы к защите

1. Где хранятся данные `localStorage`? Увидит ли твою корзину человек, открывший сайт на другом компьютере?
2. Почему в `localStorage` нельзя положить множество напрямую? Как ты его сохраняешь?
3. Зачем в ключе код студента? Это защита?
4. Что произойдёт, если в хранилище окажется не JSON? Покажи, где это обработано.
5. Чем `unknown` отличается от `any`?
6. Как считается итог корзины с промокодом? Покажи `reduce`.
7. Почему кнопка «Оформить заказ» пока не оформляет заказ? Что для этого нужно?

## Если не получилось

- **После F5 корзина снова пустая.** Сравни адрес сайта, `STUDENT_CODE` и ключ в Application. Проверь, что `saveIds` вызывается после изменения множества.
- **Снятое сердечко после F5 снова закрашено.** Вынеси сохранение `wishlist` за пределы обеих веток `if … else`.
- **Счётчик верный, но строк нет.** Сверь `id="cart-items"` у `<tbody>` с селектором в `main.ts` и найди вызов `renderCart()` в конце файла.
- **Скидка отличается на рубль.** Проверь, что `Math.floor` применяется один раз к скидке от общей суммы.

## Сдача

Покажи сохранение корзины после F5 и пересчёт при удалении игры с действующим промокодом. Останови `watch` сочетанием Ctrl+C. Если сборка завершится с ошибкой, исправь её до коммита.

```bash
npm run build
git add src js cart.html css/styles.css img/states
git status
git commit -m "Persist cart and wishlist in localStorage"
git push
```

На `github.io` у тебя будет **своя отдельная** корзина: `localStorage` привязан к адресу сайта, и данные с `127.0.0.1:5500` туда не попадут.

В №12 мы используем вторую сохранённую запись, `wishlist`, чтобы заполнить раздел «Желаемое» в библиотеке.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `localStorage.setItem(k, v)` / `getItem(k)` | Записать / прочитать строку (`null`, если ключа нет) |
| `localStorage.removeItem(k)`, `.clear()` | Удалить ключ / всё |
| `JSON.stringify(x)` / `JSON.parse(s)` | Значение → строка / строка → значение |
| `try { … } catch { … }` | Перехват исключения |
| `unknown` | «Неизвестно что» — сначала проверь |
| `Array.isArray(x)`, `array.filter(…)` | Проверить массив и отобрать подходящие элементы |
| `array.reduce((acc, x) => …, 0)` | Свернуть массив в одно значение (`Aggregate`) |
| `Record<string, number>` | Объект-словарь |
| `str.toUpperCase()` | В верхний регистр |
| DevTools → Application → Local storage | Посмотреть и поправить хранилище |
