---
title: "Админка: новая игра"
description: "Практическая работа №20 по созданию игрового магазина PixelPort. Админка: новая игра."
slug: "mediahub/lab-20"
courseId: "mediahub"
number: 20
order: 200
status: "published"
demo: false
---

![Админ заполняет форму, сервер отклоняет занятый адрес, после исправления игра появляется в магазине](/materials/mediahub/assets/screenshots/lab20-admin.gif)

> **Сегодня ты сделаешь:** страница «Админка», нарисованная ещё в №02, наконец заработает. Аня заполнит форму — и новая игра появится на витрине, со своей страницей, заглушкой вместо обложки и пустыми отзывами. Сервер проверит каждое поле и, если что-то не так, скажет, у **какого именно** поля ошибка. А после перезапуска сервера игра никуда не денется: она в базе.

## Тикет PIX-020

![Аня заполняет светящуюся форму на панели, на полке материализуется новая коробка с игрой](/materials/mediahub/assets/tickets/pix-020.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Студия Comet Post прислала нам свою игру, а я третий день жду, пока Гоша найдёт время её добавить. Хочу добавлять игры сама! Форма в админке у нас есть с самого начала, но она никуда не отправляет. Только сделай так, чтобы я не могла ничего сломать: если ошибусь, пусть подсветит, где именно. И если я нервно нажму «Сохранить» три раза — игра должна добавиться одна.

**Критерии приёмки**

- [ ] `POST /api/games` создаёт игру и отвечает 201 с полной информацией о ней.
- [ ] Сервер проверяет все поля; ошибки — 400 по именам полей. Занятый адрес и несуществующий жанр — тоже ошибки у своих полей.
- [ ] В админке форма с полями: название, адрес, жанр (список с сервера), разработчик, год, цена, скидка, описание.
- [ ] Ошибки сервера показываются под своими полями, поле с ошибкой подсвечено, фокус — на первом таком поле.
- [ ] Пока идёт отправка, форма заблокирована; повторное нажатие ничего не отправляет.
- [ ] После успеха — ссылка на страницу новой игры, форма очищена.
- [ ] Новая игра есть на витрине (без обложки — заглушка) и остаётся после перезапуска сервера.
- [ ] На GitHub Pages вместо формы — пояснение.

## Что понадобится

Найди `img/no-cover.png` в проекте. Если его нет, возьми файл из [архива изображений](/materials/mediahub/downloads/pixelport-images.zip). Заглушка понадобится сразу после создания первой игры.

Продолжай проект из №19. В первом терминале Git Bash перейди в `server`, задай `PGPASSWORD` по шагу 5 работы №18 и запусти `dotnet watch`. Во втором терминале из корня проекта запусти `npm run watch`. Открой `http://localhost:5080/admin.html`.

**Вспомни отправку отзыва.** В `src/api.ts` найди `postReview`. Обрати внимание на адрес запроса, объект в `body` и тип успешного ответа. В шаге 5 используем тот же способ отправки для игры.

За занятие создадим две разные записи. В REST Client добавим **Starlight Courier** с адресом `starlight-courier`. Через форму добавим **Moon Station** с адресом `moon-station`. Сохрани первую игру для следующей работы.

## Шаг 1. Что присылает админка

В `server/GameDtos.cs` перед `NewReview` добавь запись `NewGame`. Сравни её с `GameDetails` из №19. Представь, что заполняешь форму за Аню. Какие значения ты знаешь до сохранения игры, а какие появятся только после ответа сервера?

```csharp
// Что присылает админка, когда добавляет игру
public record NewGame(
    string? Title,
    string? Slug,
    string? Genre,
    string? Developer,
    int ReleaseYear,
    int Price,
    int DiscountPercent,
    string? Description);
```

Строки — с `?`. Клиент может вообще не прислать поле, и тогда мы хотим получить `null` и аккуратную ошибку «укажи название», а не исключение. Жанр — **по названию**: у админа в списке названия, а не номера. Номер жанра найдёт сервер.

| Что вводит Аня | Что происходит после отправки |
| --- | --- |
| `title` и `slug` | Сервер составляет текст для обложки, а клиент строит путь к картинке по `slug` |
| `genre` | Сервер ищет запись в `genres` |
| `price` и `discountPercent` | PostgreSQL вычисляет `finalPrice` |
| `releaseYear` | В ответе `GameDetails` год называется `year` |

Номер `id` выдаст база. Отзывов пока нет, поэтому ожидаем `rating: null` и `reviewsCount: 0`. Вспомни разницу между отсутствием рейтинга и рейтингом 0% из №19.

## Шаг 2. Проверки отдельно от эндпоинта

До обращения к базе можно проверить формат и диапазон значений. Например, `Moon Station` подходит для названия, но для адреса понадобятся строчные латинские буквы и дефис. Узнать, свободен ли `moon-station`, можно только по данным каталога.

Создай `server/GameValidation.cs`. Метод накапливает сообщения в словаре и возвращает его после всех проверок. Так Аня увидит несколько ошибок за одну отправку.

```csharp
using System.Text.RegularExpressions;

namespace PixelPort.Api;

public static partial class GameValidation
{
    // slug — латиница, цифры и дефисы между словами: neon-circuit-2
    [GeneratedRegex("^[a-z0-9]+(-[a-z0-9]+)*$")]
    private static partial Regex SlugPattern();

    // Проверки, которые не требуют базы. Ключи — имена полей из JSON:
    // по ним фронтенд найдёт, у какого поля показать ошибку
    public static Dictionary<string, string[]> Validate(NewGame input)
    {
        var errors = new Dictionary<string, string[]>();

        string title = input.Title?.Trim() ?? "";
        if (title.Length is < 2 or > 80)
        {
            errors["title"] = ["Название — от 2 до 80 символов"];
        }

        string slug = input.Slug?.Trim() ?? "";
        if (!SlugPattern().IsMatch(slug))
        {
            errors["slug"] = ["Только маленькие латинские буквы, цифры и дефисы: neon-circuit-2"];
        }

        if (string.IsNullOrWhiteSpace(input.Genre))
        {
            errors["genre"] = ["Выбери жанр"];
        }

        if (string.IsNullOrWhiteSpace(input.Developer))
        {
            errors["developer"] = ["Укажи разработчика"];
        }

        if (input.ReleaseYear is < 1970 or > 2100)
        {
            errors["releaseYear"] = ["Год — от 1970 до 2100"];
        }

        if (input.Price is < 0 or > 100_000)
        {
            errors["price"] = ["Цена — от 0 до 100 000 ₽"];
        }

        if (input.DiscountPercent is < 0 or > 90)
        {
            errors["discountPercent"] = ["Скидка — от 0 до 90%"];
        }

        string description = input.Description?.Trim() ?? "";
        if (description.Length is < 10 or > 1000)
        {
            errors["description"] = ["Описание — от 10 до 1000 символов"];
        }

        return errors;
    }
}
```

- **Ключи словаря — имена полей в JSON:** `title`, `releaseYear`, `discountPercent`. Это **контракт** с фронтендом: по этим ключам форма найдёт, под каким полем показать ошибку (шаг 5).
- **`input.Price is < 0 or > 100_000`** — **шаблоны** C#: «меньше 0 или больше 100 000». `100_000` — то же, что `100000`, подчёркивание только для удобства чтения.
- **Регулярное выражение** `^[a-z0-9]+(-[a-z0-9]+)*$` описывает адрес: одно или несколько «слов» из латиницы и цифр, через дефис. `[GeneratedRegex]` и `partial` — современный способ в .NET: выражение проверяется и собирается при компиляции, а не при каждом вызове.
### Самостоятельно. Что можно проверить без базы

Для каждого значения реши, на каком этапе появится ошибка. Считай, что остальные поля заполнены верно.

<details>
<summary>Сравнить решение</summary>

| Значение | Где обнаружим проблему | Почему |
| --- | --- | --- |
| `slug = "moon--station"` | `GameValidation.Validate` | Между двумя дефисами нет букв или цифр |
| `slug = "neon-circuit"` | Запрос к `games` | Формат подходит, но такой адрес уже есть |
| `genre = ""` | `GameValidation.Validate` | Жанр не выбран |
| `genre = "Шутер"` | Запрос к `genres` | В исходном справочнике нет такого жанра |
| `discountPercent = 95` | `GameValidation.Validate` | Максимум 90% |

</details>

## Шаг 3. Эндпоинт создания

В `server/GameEndpoints.cs` внутри `MapGameEndpoints` найди `api.MapGet("/genres", …)`. Перед ним, после закрывающего `});` обработчика одной игры, добавь `MapPost`. Существующий `GET /api/games` оставь. Запросы к одному пути будут выполнять разные действия в зависимости от метода.

```csharp
        api.MapPost("/games", async (PixelPortDb db, NewGame input) =>
        {
            Dictionary<string, string[]> errors = GameValidation.Validate(input);

            // Проверки, для которых нужна база
            Genre? genre = await db.Genres.FirstOrDefaultAsync(item => item.Name == input.Genre);
            if (genre is null && !errors.ContainsKey("genre"))
            {
                errors["genre"] = [$"Жанра «{input.Genre}» нет в каталоге"];
            }

            string slug = input.Slug?.Trim() ?? "";
            if (!errors.ContainsKey("slug") && await db.Games.AnyAsync(game => game.Slug == slug))
            {
                errors["slug"] = [$"Адрес «{slug}» уже занят другой игрой"];
            }

            if (errors.Count > 0)
            {
                return Results.ValidationProblem(errors);
            }

            string title = input.Title!.Trim();
            var game = new Game
            {
                Slug = slug,
                Title = title,
                Genre = genre!,
                Developer = input.Developer!.Trim(),
                ReleaseYear = input.ReleaseYear,
                Price = input.Price,
                DiscountPercent = input.DiscountPercent,
                CoverAlt = $"Обложка игры {title}",
                Description = input.Description!.Trim(),
            };
            db.Games.Add(game);
            await db.SaveChangesAsync();

            GameDetails created = await db.Games
                .Where(item => item.Id == game.Id)
                .Select(GameMapping.ToDetails)
                .FirstAsync();
            return Results.Created($"/api/games/{game.Id}", created);
        });
```

1. **Сначала проверки без базы**, потом — с базой: есть ли такой жанр и не занят ли адрес. Ошибки базы добавляются в тот же словарь — клиент получит **всё** одним ответом.
2. **`!errors.ContainsKey(…)`** — если жанр не выбран вообще, не добавляем вторую ошибку «жанра нет»: одна ошибка на поле.
3. **`Genre = genre!`** — найденный объект жанра. EF Core сам запишет его номер в `genre_id`.
4. **Ответ — `GameDetails`**, как у `GET /api/games/{id}`. Мы перечитываем игру из базы через то же отображение: так ответ точно совпадёт с тем, что клиент получит позже, включая `finalPrice`, который посчитала база.
5. **`Results.Created`** с адресом новой игры — как в №19.

Представь, что две вкладки одновременно проверили один и тот же свободный адрес. Обе могут пройти предварительную проверку до завершения первой вставки. Уникальный индекс в базе всё равно позволит сохранить только одну игру. В опыте 3 сравним сообщения, которые видит пользователь на разных этапах проверки.

В `server/pixelport.http` найди запрос «Попробуем изменить каталог» из №15. Тогда `POST /api/games` возвращал 405. Теперь обработчик существует, а старое тело с одним названием не пройдёт проверку. Убери этот устаревший блок, сохрани остальные запросы и вставь два новых после `@host`.

```http
### Новая игра → 201
POST {{host}}/api/games
Content-Type: application/json

{
  "title": "Starlight Courier",
  "slug": "starlight-courier",
  "genre": "Приключения",
  "developer": "Comet Post",
  "releaseYear": 2026,
  "price": 899,
  "discountPercent": 10,
  "description": "Развозите письма между планетами на маленьком почтовом корабле."
}

### Всё неправильно → 400 с ошибкой у каждого поля
POST {{host}}/api/games
Content-Type: application/json

{
  "title": "X",
  "slug": "Моя Игра",
  "genre": "Шутер",
  "developer": "",
  "releaseYear": 1900,
  "price": -5,
  "discountPercent": 95,
  "description": "коротко"
}
```

### Контрольная точка 1. Отправь запросы через REST Client

1. Сначала отправь **второй** запрос «Всё неправильно». Открой `errors` в ответе 400. Найди восемь ключей. Какой из них появился после поиска в базе?
2. Отправь **первый** запрос со Starlight Courier. Ожидается 201. В теле ответа найди `id` и запиши его для №21. На исходной базе это обычно 13, но после предыдущих вставок номер может отличаться.
3. Сверь цену вручную. За 899 ₽ со скидкой 10% покупатель заплатит `899 * 90 / 100` с отброшенной дробной частью, то есть 809 ₽. Найди `finalPrice: 809`, `rating: null` и `reviewsCount: 0`.
4. Открой путь из заголовка `Location` на `http://localhost:5080`. Сравни `id` и `slug` с ответом на `POST`.
5. Повтори запрос создания Starlight Courier. Теперь ожидается 400 с ключом `errors.slug`. Проверь, что в каталоге осталась одна запись с этим адресом.

Если ты уже создавал Starlight Courier, получишь ошибку занятого адреса при первой попытке. Найди существующую игру через `GET /api/games?q=Starlight` и используй её номер дальше.

## Шаг 4. Заглушка вместо обложки

Открой витрину на `localhost:5080` и найди Starlight Courier. Посмотри в Network два разных запроса. Данные игры загрузились, но для `img/starlight-courier.png` пришёл 404. Карточку можно показать и без этой картинки. Добавь в конец `src/dom.ts` функцию ниже.

```ts
// Нет картинки (например, у новой игры ещё нет обложки) — показать заглушку
export function useFallbackImage(image: HTMLImageElement, fallback = "img/no-cover.png"): void {
  image.addEventListener(
    "error",
    () => {
      image.src = fallback;
    },
    { once: true },
  );
}
```

Событие **`error`** у картинки срабатывает, когда она не загрузилась. `{ once: true }` — обработчик сработает один раз: если вдруг не загрузится и заглушка, не будет бесконечного цикла.

Используй его везде, где показывается обложка:

- `render.ts`, в `createGameCard` после `cover.height = 240;` — `useFallbackImage(cover);`
- `cart.ts`, в `createCartRow` после `cover.height = 80;` — то же;
- `game-page.ts`, в `renderGamePage` первой строкой внутри `if (cover !== null)` — `useFallbackImage(cover);`

В каждом из трёх файлов импортируй `useFallbackImage` из `"./dom.js"`. Если уже есть импорт `setText` из этого модуля, допиши новое имя в те же фигурные скобки.

У новой игры пока нет скриншотов. В `src/game-page.ts` найди `document.querySelector("#game-slider")?.replaceChildren(slider);`. Сразу после этой строки добавь обработчик. Если скриншот не загрузился, слайдер исчезнет, а описание и кнопка покупки останутся.

```ts
  // Скриншотов нет (новая игра) — слайдер не нужен
  slider.querySelector("img")?.addEventListener("error", () => slider.remove(), { once: true });
```

> ✅ **Контрольная точка 2.** После сборки обнови витрину. Найди Starlight Courier, открой её страницу и добавь в корзину. Во всех трёх местах должна отображаться заглушка. На странице Neon Circuit должны остаться собственная обложка и скриншоты. В Network по-прежнему возможен 404 для исходной картинки. Следом ищи успешную загрузку `no-cover.png`.

## Шаг 5. Форма

### Подготовь тип запроса

В конец `src/models.ts` добавь тип `NewGame`. Здесь описаны данные, которые форма отправит в JSON. Сравни имена с параметрами записи C# из шага 1.

```ts
export interface NewGame {
  title: string;
  slug: string;
  genre: string;
  developer: string;
  releaseYear: number;
  price: number;
  discountPercent: number;
  description: string;
}
```

В `src/api.ts` добавь `NewGame` в существующий импорт типов из `"./models.js"`. Остальные типы сохрани.

### Объедини отправку игры и отзыва

Обе формы отправляют JSON и должны разобрать ответ 400. Различаются адрес, содержимое запроса и тип успешного ответа. В `src/api.ts` замени блок от `interface ProblemDetails` до конца старой функции `postReview`. Оставь выше функции `fetchPlayers` и `fetchReviews`.

```ts
interface ProblemDetails {
  title: string;
  detail?: string;
  errors?: Record<string, string[]>;
}

// Результат отправки: или успех с данными, или ошибки, которые можно показать у формы
export type PostResult<T> =
  | { ok: true; data: T }
  | { ok: false; message: string; errors: Record<string, string[]> };

async function postJson<T>(url: string, body: unknown): Promise<PostResult<T>> {
  const response = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });

  if (response.ok) {
    return { ok: true, data: (await response.json()) as T };
  }
  if (response.status >= 400 && response.status < 500) {
    const problem = (await response.json()) as ProblemDetails;
    return { ok: false, message: problem.detail ?? problem.title, errors: problem.errors ?? {} };
  }
  throw new Error(`Сервер ответил ошибкой ${response.status}`);
}

export function postReview(gameId: number, input: NewReview): Promise<PostResult<Review>> {
  return postJson<Review>(`${API_BASE}/games/${gameId}/reviews`, input);
}

export function postGame(input: NewGame): Promise<PostResult<GameDetails>> {
  return postJson<GameDetails>(`${API_BASE}/games`, input);
}
```

У `PostResult<T>` два варианта. Если `ok` равно `true`, поле `data` содержит объект типа `T`. Для `postReview` это `Review`, для `postGame` — `GameDetails`. При `ok: false` обе формы получают одинаковые поля `errors` и `message`.

В `src/reviews.ts` найди `list.prepend(createReviewItem(result.review));` и замени `result.review` на `result.data`. Дождись, пока второй терминал перестанет показывать ошибку о неизвестном свойстве `review`.

### Свяжи поля с ошибками сервера

В ответе 400 сервер прислал `errors.slug`. Скрипт найдёт поле с `name="slug"` и запишет сообщение в элемент `id="error-slug"`. Атрибут `id="new-slug"` связывает поле с его подписью `label`.

В `admin.html` замени блок от `<main>` до `</main>` включительно. Сохрани шапку, подвал, подключение стилей и `main.js`. Найди в новой разметке те же три атрибута для года выхода.

```html
  <main>
    <h1>Управление каталогом</h1>

    <p class="admin-offline" id="admin-offline" hidden>
      Админка работает, только когда магазин запущен со своим сервером.
    </p>

    <form class="admin-form" id="new-game-form">
      <fieldset id="new-game-fields">
        <legend>Новая игра</legend>

        <div class="form-field">
          <label for="new-title">Название</label>
          <input id="new-title" name="title" type="text" required minlength="2" maxlength="80">
          <p class="field-error" id="error-title"></p>
        </div>

        <div class="form-field">
          <label for="new-slug">Адрес страницы</label>
          <input id="new-slug" name="slug" type="text" required pattern="[a-z0-9]+(-[a-z0-9]+)*"
                 placeholder="starlight-courier" aria-describedby="slug-hint">
          <p class="field-hint" id="slug-hint">Латиницей через дефис. По нему ищется обложка: img/адрес.png</p>
          <p class="field-error" id="error-slug"></p>
        </div>

        <div class="form-field">
          <label for="new-genre">Жанр</label>
          <select id="new-genre" name="genre" required>
            <option value="">— выбери жанр —</option>
          </select>
          <p class="field-error" id="error-genre"></p>
        </div>

        <div class="form-field">
          <label for="new-developer">Разработчик</label>
          <input id="new-developer" name="developer" type="text" required maxlength="80">
          <p class="field-error" id="error-developer"></p>
        </div>

        <div class="form-row">
          <div class="form-field">
            <label for="new-year">Год выхода</label>
            <input id="new-year" name="releaseYear" type="number" min="1970" max="2100" required>
            <p class="field-error" id="error-releaseYear"></p>
          </div>

          <div class="form-field">
            <label for="new-price">Цена, ₽</label>
            <input id="new-price" name="price" type="number" min="0" max="100000" step="1" required>
            <p class="field-error" id="error-price"></p>
          </div>

          <div class="form-field">
            <label for="new-discount">Скидка, %</label>
            <input id="new-discount" name="discountPercent" type="number" min="0" max="90" value="0" required>
            <p class="field-error" id="error-discountPercent"></p>
          </div>
        </div>

        <div class="form-field">
          <label for="new-description">Описание</label>
          <textarea id="new-description" name="description" rows="4" required minlength="10" maxlength="1000"></textarea>
          <p class="field-error" id="error-description"></p>
        </div>

        <button type="submit">Сохранить игру</button>
      </fieldset>
      <p class="form-message" id="new-game-message" aria-live="polite"></p>
    </form>
  </main>
```

- **`name` у полей — те же, что ключи ошибок сервера** (`releaseYear`, `discountPercent`), а у элементов ошибок `id` — `error-` + имя. Так один цикл покажет любую ошибку у её поля.
- **`id` с приставкой `new-`.** Без неё `id="genre"` совпал бы с фильтром жанров на витрине — а `main.ts` ищет `#genre` на любой странице и заполнил бы список админки второй раз.
- **Атрибуты `required`, `min`, `max`, `pattern`** — браузер не даст отправить пустое название или скидку 95. Это удобство: ошибка видна сразу, без запроса к серверу. Защиту обеспечивает сервер (опыт 2).
- **`<fieldset id="new-game-fields">`** вокруг всех полей и кнопки — чтобы блокировать их одной строкой.

### Собери и отправь данные

Создай `src/admin.ts`. Сначала добавь импорты и две функции. В `readNewGame` найди три поля, значения которых превращаются в числа. В `showErrors` проследи, как по имени поля строится селектор для сообщения.

```ts
import type { GameDetails, NewGame } from "./models.js";
import { fetchGenres, postGame, type PostResult } from "./api.js";
import { setText } from "./dom.js";

function readNewGame(form: HTMLFormElement): NewGame {
  const data = new FormData(form);
  const text = (name: string): string => String(data.get(name) ?? "");
  return {
    title: text("title"),
    slug: text("slug"),
    genre: text("genre"),
    developer: text("developer"),
    releaseYear: Number(text("releaseYear")),
    price: Number(text("price")),
    discountPercent: Number(text("discountPercent")),
    description: text("description"),
  };
}

// Ошибки сервера приходят по именам полей — показываем каждую у своего поля
function showErrors(form: HTMLFormElement, errors: Record<string, string[]>): void {
  for (const field of form.querySelectorAll<HTMLInputElement>("[name]")) {
    const messages = errors[field.name];
    field.setAttribute("aria-invalid", String(messages !== undefined));
    setText(`#error-${field.name}`, messages?.join(" ") ?? "");
  }
  const firstWrong = form.querySelector<HTMLElement>("[aria-invalid=true]");
  firstWrong?.focus();
}
```

Теперь добавь ниже функцию подключения формы. При чтении обработчика `submit` отметь четыре действия по порядку. Сначала он убирает прошлые ошибки, затем читает поля, блокирует их и отправляет запрос. Почему важно разблокировать поля до вызова `showErrors`?

```ts
export async function setupAdminForm(): Promise<void> {
  const form = document.querySelector<HTMLFormElement>("#new-game-form");
  const fields = document.querySelector<HTMLFieldSetElement>("#new-game-fields");
  const genreSelect = document.querySelector<HTMLSelectElement>("#new-genre");
  if (form === null || fields === null || genreSelect === null || form.dataset.ready === "true") {
    return;
  }

  genreSelect.length = 1; // при повторной попытке оставляем только приглашение
  for (const genre of await fetchGenres()) {
    const option = document.createElement("option");
    option.value = genre;
    option.textContent = genre;
    genreSelect.append(option);
  }

  form.dataset.ready = "true"; // повторная загрузка каталога не добавит обработчики второй раз
  form.addEventListener("submit", async (event) => {
    event.preventDefault();
    showErrors(form, {});
    const input = readNewGame(form); // до блокировки: поля disabled в FormData не попадают
    setText("#new-game-message", "Сохраняем…");
    fields.disabled = true; // пока ждём ответ — ни править, ни отправить второй раз

    let result: PostResult<GameDetails>;
    try {
      result = await postGame(input);
    } catch (error) {
      setText("#new-game-message", error instanceof Error ? error.message : "Не удалось сохранить игру");
      return;
    } finally {
      fields.disabled = false;
    }

    if (result.ok) {
      form.reset();
      const link = document.createElement("a");
      link.href = `game.html?id=${result.data.id}`;
      link.textContent = result.data.title;
      document.querySelector("#new-game-message")?.replaceChildren("Игра добавлена: ", link);
    } else {
      showErrors(form, result.errors);
      setText("#new-game-message", "Исправь ошибки в форме.");
    }
  });
}

export function showAdminOffline(): void {
  const form = document.querySelector<HTMLFormElement>("#new-game-form");
  const note = document.querySelector<HTMLElement>("#admin-offline");
  if (form !== null && note !== null) {
    form.hidden = true;
    note.hidden = false;
  }
}
```

- **`readNewGame`** собирает объект из полей формы. `FormData` выдаёт строки, а сервер ждёт числа для года, цены и скидки — превращаем через `Number`.
- **`showErrors`** проходит по всем полям с `name`: есть ошибка — текст под полем и `aria-invalid="true"` (стиль подсветит рамку, экранная читалка скажет «недопустимое значение»), нет — очищает. Потом переводит фокус на первое поле с ошибкой.
- **`fields.disabled = true`** блокирует **все** поля и кнопку сразу. Повторный клик невозможен, поля нельзя поменять, пока идёт отправка. Обрати внимание: данные формы читаются **до** блокировки. Почему это важно — опыт 1.
- **`finally`** возвращает полям доступность перед обработкой результата. Теперь `firstWrong?.focus()` сможет перевести курсор в первое поле с ошибкой. Заблокированное поле фокус не получит.

### Подключи форму один раз

В `src/main.ts` добавь к импортам следующую строку.

```ts
import { setupAdminForm, showAdminOffline } from "./admin.js";
```

В функции `start` внутри `try` найди блок `if (USE_API)`, который подключал переключатель игрока в №19. Замени только его кодом ниже. Сохрани вызов `setupPlayerSwitch` и последующую загрузку каталога.

```ts
    if (USE_API) {
      await setupPlayerSwitch();
      await setupAdminForm();
    } else {
      showAdminOffline();
    }
```

Сохрани файлы и открой `http://localhost:5080/admin.html`. Временно добавь второй вызов `await setupAdminForm();` сразу после первого. Обнови страницу. В списке должны остаться одно приглашение и восемь жанров. Найди в `admin.ts` проверку `form.dataset.ready` и объясни, почему второй вызов завершился раньше. Убери временную строку.

**Стили.** В `css/styles.css` перед «Узкими экранами» добавь следующий блок.

```css
/* ===== 16. Админка ===== */
.admin-form {
  max-width: 720px;
}

.admin-form fieldset {
  display: grid;
  gap: 4px;
}

.form-field {
  display: grid;
  gap: 6px;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.form-field input,
.form-field select {
  width: 100%;
}

.field-hint {
  margin: 0;
  color: var(--color-text-muted);
  font-size: 14px;
}

[aria-invalid="true"] {
  border-color: #ff8a8a;
  box-shadow: 0 0 0 2px rgba(255, 138, 138, 0.25);
}

.admin-form button {
  justify-self: start;
  margin-top: 8px;
}

fieldset:disabled {
  opacity: 0.6;
}
```

И внутрь `@media (max-width: 700px)` — `.form-row { grid-template-columns: 1fr; }`: год, цена и скидка на телефоне встанут друг под другом.

### Контрольная точка 3. Исправь одну ошибку, сохрани остальные поля

Открой `http://localhost:5080/admin.html` и **DevTools → Network → Fetch/XHR**. Возьми для формы новый пример.

| Поле | Значение |
| --- | --- |
| Название | Moon Station |
| Адрес страницы | `neon-circuit` — намеренно занятый адрес |
| Жанр | Приключения |
| Разработчик | Comet Post |
| Год | 2026 |
| Цена | 899 |
| Скидка | 10 |
| Описание | Исследуйте заброшенную станцию на обратной стороне Луны. |

1. Нажми «Сохранить». В Network выбери `POST /api/games` и открой **Payload**. Убедись, что год, цена и скидка отправлены числами.
2. Открой **Response**. Сравни `errors.slug` с сообщением под адресом. Рамка подсвечена, курсор в поле адреса, остальные значения сохранились.
3. Измени только адрес на `moon-station`. Если он уже занят после предыдущей попытки, возьми свободный вариант с числом на конце. Снова отправь форму. Ожидается один новый `POST` со статусом 201. Поля очистятся, появится ссылка «Moon Station».
4. Открой ссылку. Проверь цену 809 ₽, заглушку и надпись «Пока нет отзывов». Перезапусти сервер в первом терминале и найди Moon Station по названию на витрине. Игра должна остаться в базе.
5. Открой `admin.html` через Live Server. Вместо формы должно быть пояснение. Объясни, почему в этом режиме Moon Station отсутствует в каталоге.

![Ошибка у поля «Адрес»](/materials/mediahub/assets/screenshots/lab20-error.webp)

## 🔧 Сломай нарочно

**Опыт 1. Заблокировал раньше времени.** В `admin.ts` временно перенеси `fields.disabled = true;` перед `const input = readNewGame(form);`. Заполни форму правильно, отправь её и открой Network → Payload. Отключённые поля не входят в `FormData`. Функция `text` подставляет пустую строку, а `Number("")` даёт 0. Сравни ошибки года, цены и скидки. Нулевой год недопустим, но нулевая цена и нулевая скидка проходят проверку. Верни исходный порядок строк.

**Опыт 2. Браузер — не охранник.** Форма не даст поставить скидку 95: браузер покажет подсказку у поля. Отправь из `pixelport.http` второй запрос — с `"discountPercent": 95` и другими ошибками. Сервер вернул 400 с восемью ошибками. Проверки в HTML — для удобства человека, проверки на сервере — для защиты данных. Вспомни опыт 2 из №19.

**Опыт 3. Без предварительной проверки адреса.** Закомментируй в эндпоинте блок `if (!errors.ContainsKey("slug") && await db.Games.AnyAsync(…))`. Отправь игру с адресом `neon-circuit`. Ответ — **500**, в консоли:

```text
23505: duplicate key value violates unique constraint "ix_games_slug"
```

Данные не испорчены — индекс из №18 не пустил дубликат. Но пользователь увидел «Сервер ответил ошибкой 500» вместо понятного «адрес занят» у поля. Проверка на сервере — чтобы **объяснить**, индекс в базе — чтобы **гарантировать**. Верни проверку.

**Опыт 4. Нервный клик.** Закомментируй `fields.disabled = true;`. Включи в Network троттлинг **Slow 4G**, заполни форму с новым адресом и быстро нажми «Сохранить» три раза. Первый запрос 201, остальные — 400 «адрес занят» (а если запросы совсем «наложатся» — 500 от индекса, как в опыте 3). Повезло, что у игры есть уникальный адрес: без него Аня получила бы три одинаковые игры. Верни блокировку и выключи троттлинг.

**Опыт 5. Пропавший без следа.** Останови сервер, открой админку на Live Server — форма скрыта, пояснение. Теперь запусти сервер, открой витрину на `localhost:5080`: новая игра есть. Открой свой сайт на `github.io` — её нет. Pages показывает `catalog.json`, а игра живёт в базе на твоём компьютере. Два режима из №16 видят разные данные — и это нормально, пока витрина на Pages — только демонстрация.

## Дополнительные квесты

### ★★ Карточка-предпросмотр

Рядом с формой покажи, как будет выглядеть карточка новой игры на витрине, и обновляй её при каждом вводе. Не пиши карточку заново: собери из полей формы объект `Game` (цену со скидкой посчитай через `calculateFinalPrice`, рейтинг — `null`) и отдай его `createGameCard`. Кнопки на предпросмотре нажиматься не должны — подумай, как этого добиться без правки `render.ts`.

### ★★ Адрес из названия

Пусть адрес заполняется сам, пока админ печатает название: `Starlight Courier` → `starlight-courier`, `Тайна Маяка` → `tayna-mayaka`. Нужна транслитерация (словарь «буква → латиница»), нижний регистр, замена всего остального на дефисы, без дефисов по краям и двойных. Если админ сам поправил адрес, больше его не трогай.

### ★★★ Теги чекбоксами

Добавь в форму выбор тегов: список чекбоксов, который заполняется с сервера. Если ты делал босса №18, у тебя уже есть `GET /api/tags`; если нет — сделай. В `NewGame` появится `string[]? Tags`; сервер должен проверить, что все присланные теги существуют (иначе ошибка у поля `tags`), и привязать их к игре. Проверь, что после добавления фильтр по тегу на витрине (если есть) находит новую игру, а на странице игры теги видны.

## Вопросы к защите

1. Что приходит в `POST /api/games` и что отвечает сервер при успехе? Почему в `NewGame` нет `Id` и `FinalPrice`?
2. Какие проверки сервер делает без базы, а какие — с базой? Почему их разделили?
3. Как ошибка с сервера попадает под нужное поле формы? Что произойдёт, если переименовать поле в HTML?
4. Зачем проверять адрес до вставки, если в базе есть уникальный индекс?
5. Что делает `fields.disabled = true` и почему данные формы читаются до этой строки?
6. Зачем `required` и `min` в HTML, если сервер всё равно проверяет?
7. Как работает заглушка обложки? Зачем `{ once: true }`?
8. Что такое `PostResult<T>` и почему `postReview` стал короче?
9. Почему новой игры нет на `github.io`?

## Если не получилось

- **При отправке получаю 405.** Проверь, что `api.MapPost("/games", …)` зарегистрирован внутри `MapGameEndpoints` и открыт порт 5080.
- **Нажал «Сохранить», а в Network нет запроса.** Проверь подсказку браузера у первого незаполненного поля. Встроенная проверка HTML может остановить отправку ещё до события `submit`.
- **Ответ 400 есть, но текст под полем не появился.** Сопоставь ключ в `errors`, атрибут `name` и окончание `id="error-…"`.
- **Список жанров пуст.** Проверь ответ `GET /api/genres` и вызов `await setupAdminForm()` внутри `start`.
- **После переделки `api.ts` перестали работать отзывы.** В `reviews.ts` замени обращение к `result.review` на `result.data`.

## Сдача

Покажи, как форма сохраняет введённые значения при ошибке и очищается после успешного ответа. Верни изменения из опытов. Останови оба процесса `watch` через Ctrl+C. В первом терминале выполни `unset PGPASSWORD`. Команды ниже вводи во втором терминале из корня проекта. Если сборка завершится с ошибкой, исправь её до коммита.

```bash
npm run build
git add server src js admin.html css/styles.css
git status
git commit -m "Add new game form to admin page"
git push
```

В №21 будем изменять уже созданные игры. Сохрани номер Starlight Courier из первого ответа 201. Его можно снова найти запросом `GET /api/games?q=Starlight`.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `x is < 0 or > 100_000` | Шаблон «меньше или больше» |
| `[GeneratedRegex("…")] private static partial Regex Name();` | Регулярное выражение, собранное при компиляции |
| `Regex.IsMatch(s)`, `^…$` | Строка целиком подходит под шаблон |
| `errors.ContainsKey("поле")` | Уже есть ошибка у поля? |
| `async function f<T>(…): Promise<PostResult<T>>` | Обобщённая отправка |
| `new FormData(form).get("name")` | Значение поля (только не `disabled`) |
| `fieldset.disabled = true` | Заблокировать все поля внутри |
| `field.setAttribute("aria-invalid", "true")` | Поле с ошибкой |
| `element.focus()` | Перевести фокус |
| `img.addEventListener("error", …, { once: true })` | Картинка не загрузилась |
| `required`, `min`, `max`, `minlength`, `pattern` | Проверки в браузере — удобство, не защита |
