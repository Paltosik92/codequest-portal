---
title: "Фронтенд + API"
description: "Практическая работа №16 по созданию игрового магазина PixelPort. Фронтенд + API."
slug: "mediahub/lab-16"
courseId: "mediahub"
number: 16
order: 160
status: "published"
demo: false
---

![Каждое изменение фильтра — запрос к серверу](/materials/mediahub/assets/screenshots/lab16-api.gif)

> **Сегодня ты сделаешь:** витрина и сервер наконец заговорят друг с другом. Когда сайт открыт с твоего сервера, поиск, фильтры и страница игры спрашивают данные у API из №15. Когда сайт открыт с GitHub Pages, где сервера нет, всё работает как раньше — на файле `catalog.json`. По пути найдёшь и починишь ошибку, которая появляется только при встрече двух частей программы.

## Тикет PIX-016

![Аня и Гоша достраивают светящийся мост между окном браузера и серверной стойкой и пожимают руки](/materials/mediahub/assets/tickets/pix-016.webp)

> <img src="/materials/mediahub/assets/tickets/gosha.webp" alt="" width="48" align="left"> **От:** Гоша, бэкенд-разработчик PixelPort
>
> API готов, а витрина про него даже не знает: по-прежнему качает весь `catalog.json` и фильтрует сама. Подключай! Только аккуратно: сайт на GitHub Pages ломать нельзя, его смотрят издатели, а сервера там нет и не будет. И ещё: я тут прочитал наш контракт и, кажется, мы с фронтендом по-разному понимаем «у игры нет особенностей». Проверь, пожалуйста.

**Критерии приёмки**

- [ ] На `localhost:5080` витрина получает игры, жанры и одну игру с сервера: в Network видны запросы `/api/games?…`, `/api/genres`, `/api/games/3`.
- [ ] Каждое изменение фильтров — один запрос к серверу с параметрами; при наборе текста в поиске запрос уходит, когда покупатель перестал печатать.
- [ ] Цены на витрине, в корзине и на странице игры берутся из поля `finalPrice`, которое прислал сервер.
- [ ] На Live Server и GitHub Pages витрина работает как раньше, на `catalog.json`.
- [ ] Страницы всех 12 игр открываются в обоих режимах; у игр без особенностей блок «Особенности» скрыт.
- [ ] Если сервер не ответил или ответил ошибкой — экран ошибки с «Повторить».

## Что понадобится

Открой корень проекта из №15 в VS Code. Для работы понадобятся два терминала. Второй открой кнопкой **+** на панели терминала. Перед запуском посмотри, в какой папке находится каждый из них.

| Терминал | Рабочая папка | Команда | Что отслеживает |
| --- | --- | --- | --- |
| 1 | `server`, рядом с `PixelPort.Api.csproj` | `dotnet watch` | Изменения на сервере C# |
| 2 | Корень проекта, рядом с `package.json` | `npm run watch` | Изменения в `src/*.ts` |

Если терминал 1 открыт в корне, выполни в нём `cd server`. Если терминал 2 открылся в `server`, вернись в корень командой `cd ..`. Не запускай второй экземпляр уже работающей команды.

**С чего начинаем.** В первом терминале дождись `Now listening on: http://localhost:5080`. Открой `http://localhost:5080/api/games?q=neon`. В ответе из №15 найди `finalPrice` со значением `599`. Затем открой `http://localhost:5080/`, включи **DevTools → Network → Fetch/XHR** и обнови страницу. Пока там виден `catalog.json`. К концу работы на этом же адресе появятся запросы к API.

## Шаг 1. Два режима

Сейчас у нас три способа открыть сайт, и они очень разные:

| Адрес | Кто отдаёт сайт | Есть `/api/…`? |
| --- | --- | --- |
| `127.0.0.1:5500` | Live Server | нет, только файлы |
| `ты.github.io/pixelport` | GitHub Pages | нет, только файлы |
| `localhost:5080` | твой сервер ASP.NET Core | **да** |

Открой рядом две вкладки с витриной. Первую — по адресу `http://localhost:5080/`, вторую — через Live Server. Сохрани обе до конца работы. Вспомни №11. Корзины и сердечки могут различаться, потому что у этих адресов разные хранилища.

Выбор источника данных сосредоточим в `api.ts`. Модуль `main.ts` будет обращаться к одним и тем же функциям в обеих вкладках. Модуль, который приводит разные источники к общему способу работы с данными, называют **адаптером**.

| Что нужно странице | На порту 5080 | На Live Server и GitHub Pages |
| --- | --- | --- |
| Список игр | `GET /api/games` с параметрами | `selectGames` из №09 |
| Одна игра | `GET /api/games/3` | Поиск по `id` в данных из файла |
| Жанры | `GET /api/genres` | `getGenres` из №09 |
| Итоговая цена | Поле `finalPrice` из ответа | Расчёт по `price` и `discountPercent` |

## Шаг 2. Новый контракт

Сравни в REST Client ответы на `GET /api/games?q=neon` и `GET /api/games/3`. В первом найди массив из одной игры, во втором — объект. У обоих есть `finalPrice`. В каком ответе можно прочитать имя разработчика и список тегов?

В `src/models.ts` сохрани объявление `Genre`. Замени интерфейс `Game` целиком двумя интерфейсами ниже. Краткому типу оставим имя `Game`, чтобы код карточек мог по-прежнему его использовать.

```ts
// Игра в списке: всё для карточки. Цену со скидкой считает сервер
export interface Game {
  id: number;
  slug: string;
  title: string;
  genre: Genre;
  year: number;
  price: number;
  discountPercent: number;
  finalPrice: number;
  rating: number;
  coverAlt: string;
  description: string;
}

// Игра на своей странице: всё о ней
export interface GameDetails extends Game {
  developer: string;
  tags: string[];
  features?: string[];
}
```

`GameDetails extends Game` означает, что полная запись содержит все поля краткой и ещё три собственных. Поэтому полную запись можно передать в `createPrice`, которая работает с `Game`. В обратную сторону это не сработает. У элемента списка нет обязательных для подробной страницы `developer` и `tags`.

Поле `features` пока оставь в виде `features?: string[]`. В шаге 5 мы сравним это описание с реальным ответом сервера.

В `src/price.ts` замени только функцию `finalPrice`. Сохрани `formatPrice` для вывода рублей. Удали импорт типа `Game`, если он больше не используется в файле.

```ts
export function calculateFinalPrice(price: number, discountPercent: number): number {
  return Math.floor((price * (100 - discountPercent)) / 100);
}
```

Она понадобится только в режиме без сервера: в `catalog.json` поля `finalPrice` нет.

Сохрани файлы и посмотри на вывод **второго терминала**. На этом этапе ошибки ожидаемы. Код корзины ещё импортирует удалённую функцию, а страница игры пытается читать поля полной записи у краткой. Номера строк могут отличаться.

```text
src/cart.ts(2,10): error TS2305: Module '"./price.js"' has no exported member 'finalPrice'.
src/filters.ts(2,10): error TS2305: Module '"./price.js"' has no exported member 'finalPrice'.
src/game-page.ts(27,35): error TS2339: Property 'developer' does not exist on type 'Game'.
src/game-page.ts(42,81): error TS2339: Property 'tags' does not exist on type 'Game'.
src/game-page.ts(46,14): error TS2339: Property 'features' does not exist on type 'Game'.
src/game-page.ts(49,84): error TS2339: Property 'features' does not exist on type 'Game'.
src/render.ts(2,10): error TS2305: Module '"./price.js"' has no exported member 'finalPrice'.
```

Разбери сообщения по группам. `TS2305` указывает на устаревший импорт, `TS2339` — на поле, которого нет у выбранного типа. Начни с цены, затем переходи к странице игры.

**`cart.ts`, `filters.ts`, `render.ts`:** удали `finalPrice` из импорта (в `filters.ts` строку импорта целиком) и замени каждый вызов `finalPrice(x)` на `x.finalPrice`. Например, в `cart.ts`:

```ts
  const subtotal = cartGames.reduce((sum, game) => sum + game.finalPrice, 0);
```

Нажми Ctrl+Shift+F и найди `finalPrice(` в папке `src`. Обрати внимание на имена переменных в сортировке. Выражение `finalPrice(a) - finalPrice(b)` станет `a.finalPrice - b.finalPrice`. В `render.ts` оставь вызов `formatPrice` вокруг готового числа. Строка со старой зачёркнутой ценой по-прежнему использует `game.price`.

Если ты выполнил квест №09 про поиск по разработчику, обрати внимание на `game.developer` в `filters.ts`. В базовом `Game` такого поля больше нет. Для основного задания используй поиск по названию, как в обработчике `q` из №15. Сохрани свою версию квеста отдельно, чтобы позже согласовать поиск в двух режимах.

**`game-page.ts`:** страница игры работает с полной версией. Замени импорт на `import type { GameDetails } from "./models.js";` и тип параметра:

```ts
export function renderGamePage(game: GameDetails, state: CardState): void {
```

Функцию `findGameFromUrl` замени на более простую: искать игру теперь будет `api.ts`, а страница только узнаёт номер из адреса.

```ts
export function getGameIdFromUrl(): number {
  const params = new URLSearchParams(window.location.search);
  return Number(params.get("id"));
}
```

> ✅ **Контрольная точка 1.** В `cart.ts`, `filters.ts` и `render.ts` больше нет импортов старой функции `finalPrice`. В `game-page.ts` подробная страница принимает `GameDetails`. Ошибки со старыми импортами в `main.ts` устраним в шаге 4. Пока не обновляй вкладки с витриной.

## Шаг 3. Адаптер

Замени содержимое `src/api.ts` из №13. Ниже код разбит на три фрагмента. Вставляй их **в один файл по порядку**. Первый фрагмент выбирает режим и строит строку запроса. Сравни имена ключей в `params.set` с именами параметров C# из №15.

```ts
import type { Game, GameDetails, Genre } from "./models.js";
import { getGenres, selectGames, type CatalogFilters } from "./filters.js";
import { calculateFinalPrice } from "./price.js";

// Наш сервер ASP.NET Core (порт 5080) отвечает на адреса /api/…,
// а GitHub Pages и Live Server умеют только раздавать файлы.
export const USE_API = window.location.port === "5080";

const API_BASE = "api";
const CATALOG_URL = "data/catalog.json";

async function getJson<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`Сервер ответил ошибкой ${response.status}`);
  }
  return (await response.json()) as T;
}

function toQuery(filters: CatalogFilters): string {
  const params = new URLSearchParams();
  const query = filters.query.trim();
  if (query !== "") {
    params.set("q", query);
  }
  if (filters.genre !== "") {
    params.set("genre", filters.genre);
  }
  if (filters.maxPrice !== null) {
    params.set("maxPrice", String(filters.maxPrice));
  }
  if (filters.onlySale) {
    params.set("onlySale", "true");
  }
  params.set("sort", filters.sort);
  return params.toString();
}
```

### Самостоятельно. Какой адрес получится

Покупатель ввёл `neon` с пробелами по краям, оставил «Все жанры», выбрал «до 700 ₽» и «Дешевле». Галочка скидки снята. Составь строку запроса и назови два параметра, которые `toQuery` пропустит.

<details>
<summary>Сравнить адрес с результатом функции</summary>

Получится `q=neon&maxPrice=700&sort=price-asc`. Параметры `genre` и `onlySale` отсутствуют. `trim()` убрал пробелы. Знак `?` добавится в `fetchGames` при соединении пути и строки запроса.

</details>

### Загрузка из файла

Добавь ниже второй фрагмент. Сравни первую и вторую попытки загрузки на одной странице. При первом обращении `staticGames` равно `null`. После получения файла функция вернёт сохранённый массив и при следующем вызове пропустит блок `if`.

```ts
// ===== Без сервера: весь каталог из файла, фильтры в браузере =====
let staticGames: GameDetails[] | null = null;

async function loadStaticCatalog(): Promise<GameDetails[]> {
  if (staticGames === null) {
    const raw = await getJson<Omit<GameDetails, "finalPrice">[]>(CATALOG_URL);
    staticGames = raw.map((game) => ({
      ...game,
      finalPrice: calculateFinalPrice(game.price, game.discountPercent),
    }));
  }
  return staticGames;
}
```

### Три функции для страниц

Добавь в конец `src/api.ts` третий фрагмент. Проследи за `fetchGame(3)` в обеих ветках. Если игры с таким номером нет, вызывающий код должен получить `undefined` и показать знакомое сообщение из №10.

```ts
// ===== То, чем пользуется витрина =====
export async function fetchGames(filters: CatalogFilters): Promise<Game[]> {
  if (USE_API) {
    return getJson<Game[]>(`${API_BASE}/games?${toQuery(filters)}`);
  }
  return selectGames(await loadStaticCatalog(), filters);
}

export async function fetchGame(id: number): Promise<GameDetails | undefined> {
  if (USE_API) {
    const response = await fetch(`${API_BASE}/games/${id}`);
    if (response.status === 404) {
      return undefined;
    }
    if (!response.ok) {
      throw new Error(`Сервер ответил ошибкой ${response.status}`);
    }
    return (await response.json()) as GameDetails;
  }
  return (await loadStaticCatalog()).find((game) => game.id === id);
}

export async function fetchGenres(): Promise<Genre[]> {
  if (USE_API) {
    const genres = await getJson<{ name: Genre; count: number }[]>(`${API_BASE}/genres`);
    return genres.map((genre) => genre.name);
  }
  return getGenres(await loadStaticCatalog());
}
```

### Как адаптер приводит данные к общему виду

- **`USE_API`** сравнивает порт открытой страницы со строкой `"5080"`. Это соглашение учебного проекта. Если остановить ASP.NET Core, вкладка на порту 5080 продолжит обращаться к API и покажет ошибку. Автоматического переключения на файл здесь нет.
- **`getJson<T>`** объединяет запрос, проверку статуса и чтение JSON. В вызове `getJson<Game[]>(…)` параметр типа `T` обозначает ожидаемый массив игр. Выражение `as T` не проверяет содержимое ответа во время выполнения. В шаге 5 разберём, чем это важно для поля `features`.
- **`toQuery`** превращает фильтры витрины в строку запроса. `URLSearchParams` ты уже использовал в №10, чтобы **читать** параметры. Здесь он их **собирает** и сам кодирует кириллицу: `genre=Гонки` → `genre=%D0%93…`. В строку попадают только заданные фильтры: пустой поиск не превращается в `q=`.
- **`Omit<GameDetails, "finalPrice">`** описывает запись из файла, где ещё нет итоговой цены. Выражение `{ ...game, finalPrice: … }` копирует поля и добавляет цену. Массив `staticGames` остаётся в памяти текущей страницы. После F5 файл потребуется загрузить заново.
- **`fetchGenres`** получает от сервера объекты вида `{ name: "Гонки", count: 2 }`. Строка `genres.map((genre) => genre.name)` оставляет только названия. Именно такой массив уже умеет обрабатывать `fillGenres`.
- **`fetchGame`** отдельно проверяет статус 404: «игры нет» — это не авария, а нормальный ответ, на него витрина покажет «Игра не найдена». Любая другая ошибка — исключение, и витрина покажет экран ошибки.

## Шаг 4. Витрина спрашивает

Теперь открой `src/main.ts`. Двигайся от импортов к функциям и затем к запуску. Меняй существующие блоки на месте. Полный файл для сверки приведён после шага 5.

**4.1. Импорты.** Найди по пути модуля три старые строки с `./api.js`, `./filters.js` и `./game-page.js`. Замени каждую соответствующей строкой ниже. Импорт `Game` и `Genre` из `./models.js` сохрани.

```ts
import { fetchGame, fetchGames, fetchGenres } from "./api.js";
```

```ts
import type { CatalogFilters, SortOrder } from "./filters.js";
```

```ts
import { getGameIdFromUrl, renderGamePage } from "./game-page.js";
```

**4.2. Жанры с сервера.** Найди объявление `function fillGenres()`. Замени функцию целиком следующим фрагментом вместе с константой `ALL_GAMES`. Сохрани функцию `readFilters` ниже.

```ts
const ALL_GAMES: CatalogFilters = { query: "", genre: "", maxPrice: null, onlySale: false, sort: "rating" };

async function fillGenres(): Promise<void> {
  if (genreSelect === null) {
    return;
  }
  const genres = await fetchGenres();
  genreSelect.length = 1; // оставить только «Все жанры», если это повторная попытка
  for (const genre of genres) {
    const option = document.createElement("option");
    option.value = genre;
    option.textContent = genre;
    genreSelect.append(option);
  }
}
```

`genreSelect.length = 1` обрезает список до первого пункта: если загрузка уже была и упала на полпути, после «Повторить» жанры не задвоятся.

**4.3. Каталог по запросу.** Замени начало `renderCatalog` до строки `const found = selectGames(games, readFilters());` включительно.

```ts
async function renderCatalog(): Promise<void> {
  if (catalogGrid === null) {
    return;
  }

  const found = await fetchGames(readFilters());
```

Продолжение от `const cards = found.map(…)` до конца функции оставь на месте. Сравни переменные `games` и `found`. Первая хранит все игры для корзины и библиотеки. Вторая существует только внутри отрисовки текущей выдачи. Если перезаписать `games` результатами поиска, часть покупок может исчезнуть из расчёта.

**4.4. Не дёргать сервер на каждую букву.** Сейчас фильтры перерисовывают каталог на каждое событие `input`. Раньше это было бесплатно, а теперь каждое событие — запрос по сети. Покупатель набирает «neon» — четыре запроса, и три из них никому не нужны. Поэтому ждём паузу в 300 мс: если за это время пришло новое событие, предыдущее ожидание отменяем. Приём называется **debounce** («подавление дребезга»).

Замени участок от объявления `function resetFilters()` до строки `filtersForm?.addEventListener("input", renderCatalog);` включительно. Оставь обработчик `submit` и подключение кнопок сброса из №09. Функцию `showLoadError` добавим в пункте 4.6.

```ts
async function updateCatalog(): Promise<void> {
  try {
    await renderCatalog();
  } catch (error) {
    showLoadError(error, updateCatalog);
  }
}

// Ждём, пока покупатель перестанет печатать, и только тогда спрашиваем сервер
let filterTimer: number | undefined;

function onFiltersChanged(): void {
  clearTimeout(filterTimer);
  filterTimer = setTimeout(updateCatalog, 300);
}

function resetFilters(): void {
  filtersForm?.reset();
  updateCatalog();
}

filtersForm?.addEventListener("input", onFiltersChanged);
```

Представь, что буквы `n`, `e`, `o` введены на отметках 0, 100 и 200 мс. Первые два ожидания отменяются. Примерно на отметке 500 мс `updateCatalog` прочитает `neo` и выполнит один запрос. Если сделать паузу дольше 300 мс после каждой буквы, запросов будет три.

`clearTimeout` отменяет только запланированный вызов. Уже отправленный запрос продолжит выполняться. Почему это важно при медленной связи, разберём в квесте «Гонка запросов».

**4.5. Страница игры.** Замени начало `renderGameSection` до строки `const game = findGameFromUrl(games);` включительно. Сохрани обе ветки кода, начиная с `if (game === undefined)`.

```ts
async function renderGameSection(): Promise<void> {
  if (gamePage === null) {
    return;
  }
  const game = await fetchGame(getGameIdFromUrl());
```

**4.6. Запуск.** В конце файла оставь объявление `const pageMain = document.querySelector("main");`. Замени старую функцию `start` двумя функциями ниже. После них должны остаться вызовы `updateCartCount();` и `start();`, по одному разу каждый.

```ts
function showLoadError(error: unknown, onRetry: () => void): void {
  const message = error instanceof Error ? error.message : "Неизвестная ошибка";
  console.error("Каталог не загрузился:", error);
  catalogGrid?.replaceChildren();
  setText("#catalog-status", "");
  pageMain?.prepend(createLoadError(message, onRetry));
}

async function start(): Promise<void> {
  catalogGrid?.replaceChildren(...createSkeletonCards(8));
  setText("#catalog-status", "Загружаем каталог…");
  if (filtersForm !== null) {
    filtersForm.inert = true;
  }

  try {
    games = await fetchGames(ALL_GAMES);
    await fillGenres();
    await renderCatalog();
    await renderGameSection();
  } catch (error) {
    showLoadError(error, start);
    return;
  }

  if (filtersForm !== null) {
    filtersForm.inert = false;
  }
  renderDealOfDay();
  renderCart();
  renderWishlist();
}
```

При запуске `fetchGames(ALL_GAMES)` получает весь каталог. Затем каждая функция проверяет, есть ли на странице нужный ей элемент. На витрине понадобится выдача по фильтрам. На странице игры — подробная запись по номеру.

Сравни два вызова `showLoadError`. При ошибке запуска кнопка «Повторить» вызывает `start`. Если ошибка возникла при изменении фильтра, достаточно повторить `updateCatalog` с текущими значениями формы.

### Контрольная точка 2. Сравни запросы в двух вкладках

Дождись, пока во втором терминале исчезнут ошибки TypeScript. На витрине `http://localhost:5080/` открой **Network → Fetch/XHR**. Выключи `Preserve log` и обнови страницу.

> **Режим API**
> 1. Найди последовательно `games?sort=rating`, `genres` и ещё раз `games?sort=rating`. Первый список нужен всей странице, второй получен для текущих фильтров. При пустой форме адреса совпадают.
> 2. Очисти журнал Network. Быстро набери `neo` и дождись результата. Ожидается один запрос `games?q=neo&sort=rating`.
> 3. Дополни запрос до `neon`, выбери «до 700 ₽» и «Дешевле». Сравни последний адрес с ответом на самостоятельное задание из шага 3.
> 4. **Сбрось фильтры** и дождись всех 12 игр. Затем выбери «Гонки», дождись ответа и выбери «Дешевле». Теперь видны Neon Circuit и Dune Runner. Если оставить `neon`, вторая игра не пройдёт поиск.
> 5. Открой Neon Circuit. Среди запросов найди `games/3`. В Response у игры есть `tags` и `developer`.
>
> **Режим файла.** Перейди на вкладку Live Server, открой Network и обнови витрину. Найди `catalog.json`. Повтори поиск и выбор жанра. Новых запросов за играми нет, потому что `selectGames` работает с массивом в памяти.

## Шаг 5. Охота на ошибку

В режиме API открой `http://localhost:5080/game.html?id=1`. В исходном каталоге это Orbital Echo без особенностей. Если в №13 ты перенёс для неё свои `features`, выбери другую игру, у которой в `data/catalog.json` отсутствует этот ключ. Подставь её номер вместо `1` во всех действиях ниже.

![Страница Orbital Echo показывает ошибку загрузки](/materials/mediahub/assets/screenshots/lab16-bug.webp)

Открой ту же игру через Live Server. Если одна вкладка работает, а вторая показывает ошибку, начни со статуса запроса `games/1`. При статусе 200 сервер вернул данные. Теперь нужно выяснить, на какой строке браузер не смог их отобразить.

1. **Симптом.** Текст ошибки на экране: `Cannot read properties of null (reading 'map')` — кто-то вызвал `.map` у `null`.
2. **Улика 1: где.** Console: стек вызовов.

   ```text
   Каталог не загрузился: TypeError: Cannot read properties of null (reading 'map')
       at createListItems (game-page.js:9:18)
       at renderGamePage (game-page.js:40:69)
   ```

   `.map` вызывается в `createListItems`, а та вызвана из `renderGamePage` — для списка особенностей.
3. **Улика 2: что пришло.** Network → `games/1` → **Response**: `"features": null`. А в `catalog.json` у Orbital Echo поля `features` **нет совсем**.
4. **Гипотеза.** Код проверяет `game.features === undefined` («поля нет»). В режиме файла поля действительно нет — `undefined`, и всё хорошо. Сервер же отправляет поле со значением `null` — «поле есть, значения нет». `null` не равен `undefined`, проверка пропускает его дальше, и `createListItems(null)` падает.

Почему TypeScript не предупредил? В `models.ts` запись `features?: string[]` учитывает массив и отсутствие свойства. При чтении JSON выражение `as GameDetails` попросило компилятор считать ответ подходящим под этот тип. Значение `null` в него не входит.

**Исправление 1: честный тип.** В `GameDetails`:

```ts
  features?: string[] | null;
```

Собери — и TypeScript сразу показывает проблему, о которой молчал:

```text
src/game-page.ts(48,79): error TS2345: Argument of type 'string[] | null' is not assignable to parameter of type 'string[]'.
  Type 'null' is not assignable to type 'string[]'.
```

**Исправление 2. Обработай оба варианта.** В `src/game-page.ts` внутри `renderGamePage` **оставь внешнюю проверку** `if (featuresSection !== null)`. Внутри неё замени только `if (game.features === undefined) { … } else { … }` тремя строками ниже.

```ts
    const features = game.features ?? [];
    featuresSection.hidden = features.length === 0;
    featuresSection.querySelector("ul")?.replaceChildren(...createListItems(features));
```

`??` подставит пустой массив и для `undefined`, и для `null`. Пустой список — блок скрыт. Заодно исчезла ветка `if`: «нет особенностей» и «ноль особенностей» теперь одно и то же.

### Самостоятельно. Каким будет раздел «Особенности»

До запуска предскажи длину массива после `??` и значение `hidden` для каждой строки. Затем сравни две вкладки.

<details>
<summary>Сверить прогноз</summary>

| Данные игры | Значение после `?? []` | Раздел |
| --- | --- | --- |
| Ключ отсутствует | `[]` | Скрыт |
| `"features": null` | `[]` | Скрыт |
| `"features": []` | `[]` | Скрыт |
| `"features": ["Тюнинг"]` | `["Тюнинг"]` | Виден один пункт |

</details>

> ✅ **Контрольная точка 3.** Сначала проверь игру, на которой возникла ошибка, затем Neon Circuit с заполненным списком. Открой остальные игры в обоих режимах. У всех 12 страниц должен отображаться заголовок игры, а у пустого списка не должно оставаться заголовка «Особенности».

**Вывод.** Статус 200 подтвердил, что данные дошли до браузера. Причину ошибки удалось найти, сопоставив поле в Response, ожидаемый тип в `models.ts` и строку вызова `map` в Console. Такой сбой при совместной работе частей приложения называют ошибкой интеграции.

<details>
<summary>Полный src/main.ts</summary>

```ts
import type { Game, Genre } from "./models.js";
import { fetchGame, fetchGames, fetchGenres } from "./api.js";
import { createLoadError, createSkeletonCards } from "./loading.js";
import type { CatalogFilters, SortOrder } from "./filters.js";
import { createGameCard } from "./render.js";
import { getGameIdFromUrl, renderGamePage } from "./game-page.js";
import { loadIds, saveIds } from "./storage.js";
import { calculateTotals, createCartRow, getCartGames, getPromoPercent } from "./cart.js";
import { formatPrice } from "./price.js";
import { setText } from "./dom.js";
import { pickGameOfDay } from "./sale.js";
import { startSaleTimer } from "./sale-banner.js";

// ===== Состояние: каталог, корзина и желаемое =====
let games: Game[] = [];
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
const ALL_GAMES: CatalogFilters = { query: "", genre: "", maxPrice: null, onlySale: false, sort: "rating" };

async function fillGenres(): Promise<void> {
  if (genreSelect === null) {
    return;
  }
  const genres = await fetchGenres();
  genreSelect.length = 1; // оставить только «Все жанры», если это повторная попытка
  for (const genre of genres) {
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

async function renderCatalog(): Promise<void> {
  if (catalogGrid === null) {
    return;
  }

  const found = await fetchGames(readFilters());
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

async function updateCatalog(): Promise<void> {
  try {
    await renderCatalog();
  } catch (error) {
    showLoadError(error, updateCatalog);
  }
}

// Ждём, пока покупатель перестанет печатать, и только тогда спрашиваем сервер
let filterTimer: number | undefined;

function onFiltersChanged(): void {
  clearTimeout(filterTimer);
  filterTimer = setTimeout(updateCatalog, 300);
}

function resetFilters(): void {
  filtersForm?.reset();
  updateCatalog();
}

filtersForm?.addEventListener("input", onFiltersChanged);
filtersForm?.addEventListener("submit", (event) => event.preventDefault());

for (const button of document.querySelectorAll<HTMLButtonElement>(".reset-filters")) {
  button.addEventListener("click", resetFilters);
}

// ===== Страница игры =====
const gamePage = document.querySelector<HTMLElement>("#game-page");
const gameNotFound = document.querySelector<HTMLElement>("#game-not-found");

async function renderGameSection(): Promise<void> {
  if (gamePage === null) {
    return;
  }
  const game = await fetchGame(getGameIdFromUrl());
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

// ===== Запуск: загрузить каталог и нарисовать страницу =====
const pageMain = document.querySelector("main");

function showLoadError(error: unknown, onRetry: () => void): void {
  const message = error instanceof Error ? error.message : "Неизвестная ошибка";
  console.error("Каталог не загрузился:", error);
  catalogGrid?.replaceChildren();
  setText("#catalog-status", "");
  pageMain?.prepend(createLoadError(message, onRetry));
}

async function start(): Promise<void> {
  catalogGrid?.replaceChildren(...createSkeletonCards(8));
  setText("#catalog-status", "Загружаем каталог…");
  if (filtersForm !== null) {
    filtersForm.inert = true;
  }

  try {
    games = await fetchGames(ALL_GAMES);
    await fillGenres();
    await renderCatalog();
    await renderGameSection();
  } catch (error) {
    showLoadError(error, start);
    return;
  }

  if (filtersForm !== null) {
    filtersForm.inert = false;
  }
  renderDealOfDay();
  renderCart();
  renderWishlist();
}

updateCartCount();
start();
```

</details>

## 🔧 Сломай нарочно

Все опыты — в режиме сервера, с открытой вкладкой Network.

**Опыт 1. Сервер ушёл.** Открой витрину, затем останови сервер (Ctrl+C в его терминале). Поменяй любой фильтр: экран ошибки с причиной `Failed to fetch`, в Network красная строка без статуса — до сервера запрос не дошёл. Запусти сервер снова и нажми «Повторить» — витрина ожила **без перезагрузки страницы**. Обрати внимание: страница-то была открыта, HTML и скрипты уже в браузере. Пропал только источник данных.

**Опыт 2. Сервер упал.** В `GameEndpoints.cs` в начале эндпоинта списка добавь:

```csharp
            if (q == "crash")
            {
                throw new InvalidOperationException("Сервер сломался нарочно");
            }
```

Набери в поиске `crash`. Витрина: «Сервер ответил ошибкой 500». В Network → `games?q=crash` → **Response**: Problem Details с `"title": "System.InvalidOperationException"` и `"detail": "Сервер сломался нарочно"`. А в терминале сервера:

```text
fail: Microsoft.AspNetCore.Diagnostics.DeveloperExceptionPageMiddleware[1]
      An unhandled exception has occurred while executing the request.
      System.InvalidOperationException: Сервер сломался нарочно
         at PixelPort.Api.GameEndpoints… in …\server\GameEndpoints.cs:line 23
```

**500** — «ошибка на стороне сервера»: запрос был правильный, сломался сервер. Сравни с 400 из №15, где виноват клиент. Правило диагностики: **4xx — смотри, что отправил браузер; 5xx — смотри лог сервера.** Убери `if`.

**Опыт 3. Контракт разъехался.** В `GameDtos.cs` в `GameSummary` переименуй `int FinalPrice` в `int Final` (и в `ToSummary` ничего не меняй — там значения идут по порядку). Сервер собрался, витрина загрузилась без ошибок… и на всех карточках `undefined ₽`, а в корзине итог `NaN ₽`. Ни сервер, ни TypeScript не заметили: `getJson<Game[]>` поверил серверу на слово. Именно поэтому в шаге 3 мы назвали `getJson` обещанием, а не проверкой. Верни `FinalPrice`.

**Опыт 4. Без паузы.** Замени `filtersForm?.addEventListener("input", onFiltersChanged);` на прямой вызов `updateCatalog`. Набери в поиске `skyline` и посчитай запросы в Network — семь, по одному на букву. Теперь включи в Network троттлинг **3G** и снова быстро набери `neon`: ответы приходят с задержкой, карточки «мигают» промежуточными результатами. Верни `onFiltersChanged` и выключи троттлинг.

## Дополнительные квесты

### ★★ Гонка запросов

Даже с паузой можно поймать неприятность: на медленной сети (3G) набери `n`, подожди полсекунды, допиши `eon`. Ушли два запроса. Если первый (медленный, с большим ответом) вернётся **позже** второго, на экране окажется результат для `n`, а в поле написано `neon`. Защити витрину: при каждом новом запросе отменяй предыдущий. Понадобится `AbortController`: создай его перед `fetch`, передай `signal` в параметры `fetch`, а при следующем запросе вызови `abort()` у старого. Отменённый запрос бросает ошибку `AbortError` — её не надо показывать покупателю. Проверь в Network: у отменённых запросов статус `(canceled)`.

### ★★ Быстрее вдвое

В `start` четыре `await` идут друг за другом: пока не пришёл весь каталог, жанры даже не запрашиваются. Но эти запросы друг от друга не зависят. Запусти их одновременно через `Promise.all` (вспомни босса блока 2). Сравни на 3G во вкладке Network полосы времени (колонка **Waterfall**) до и после: запросы должны идти параллельно.

### ★★★ Режим без угадывания

Проверка порта 5080 хрупкая: поменяй порт сервера — и витрина перестанет ходить в API. Сделай определение режима надёжным. Добавь на сервер `GET /api/health` (если не сделал квест №14), а витрина при запуске пусть спрашивает его: ответил `200` — режим сервера, нет — режим файла. Сделай так, чтобы проверка шла **один раз** за загрузку страницы, а не перед каждым запросом, и не ждала дольше 2 секунд (`AbortSignal.timeout`). Проверь все три адреса из таблицы шага 1 и сервер на другом порту (`dotnet run --urls http://localhost:5090`).

## Вопросы к защите

1. Почему витрина работает в двух режимах? Как она понимает, в каком она сейчас?
2. Что такое адаптер? Почему проверка режима только в `api.ts`, а не по всему `main.ts`?
3. Как фильтры витрины превращаются в адрес запроса? Покажи в Network.
4. Что такое debounce? Сколько запросов было бы без него при наборе `skyline`?
5. Почему цену теперь присылает сервер, а `calculateFinalPrice` осталась?
6. Расскажи, как ты нашёл ошибку на странице Orbital Echo. Чем `null` отличается от `undefined`?
7. Почему TypeScript не заметил ошибку с `features` до исправления типа?
8. Сервер ответил 404, 400, 500. Где искать причину в каждом случае?
9. Почему опыт 3 не поймал ни один компилятор?

## Если не получилось

- **На `localhost:5080` виден только `catalog.json`.** Проверь адрес текущей вкладки, вывод `npm run watch` и импорт `fetchGames` в `main.ts`. После успешной сборки обнови страницу.
- **В списке одна гонка вместо двух.** Очисти поисковую строку и ограничение цены. Посмотри в Network, какие параметры отправились вместе с `genre`.
- **В консоли `pageMain is not defined`.** Верни объявление `pageMain` перед `showLoadError`.
- **После «Повторить» жанры дублируются.** Проверь строку `genreSelect.length = 1` перед добавлением вариантов.
- **Карточки работают, но одна игра не открывается.** Посмотри тело ответа `games/{id}` и первую ошибку в Console. Сравни поля `GameDetails` со значениями в ответе.

## Сдача

Покажи один и тот же фильтр на двух вкладках и объясни разницу в Network. Верни изменения из опытов, включая `FinalPrice` и `onFiltersChanged`. Останови обе команды `watch` сочетанием Ctrl+C в каждом терминале. Выполни команды во втором терминале из корня проекта. При ошибке сборки сначала исправь её.

```bash
npm run build
git add src js
git status
git commit -m "Connect storefront to the API"
git push
```

Проверь **оба** режима после push: `github.io` (режим файла, в Network только `catalog.json`) и `localhost:5080` (режим сервера).

В №17 начнём проектировать базу данных. Подумай, какие значения для Neon Circuit уже хранятся в файле, какие вычисляются сервером и какие относятся сразу к нескольким играм.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `interface B extends A { … }` | Интерфейс со всеми полями `A` и новыми |
| `Omit<T, "поле">` | Тип `T` без указанного поля |
| `{ ...obj, поле: значение }` | Копия объекта с добавленным полем |
| `function f<T>(…): Promise<T>` | Обобщённая функция, тип задаёт вызывающий |
| `new URLSearchParams()`, `.set(k, v)`, `.toString()` | Собрать строку запроса |
| `window.location.port` | Порт текущей страницы |
| `setTimeout(fn, ms)` / `clearTimeout(id)` | Вызвать один раз позже / отменить |
| `a ?? b` | `b`, если `a` — `null` или `undefined` |
| `select.length = 1` | Оставить в списке только первый пункт |
| Network → фильтр **Fetch/XHR** | Только запросы скриптов |
| Network → запрос → **Response** | Что ответил сервер |
| 4xx / 5xx | Виноват запрос / виноват сервер |
