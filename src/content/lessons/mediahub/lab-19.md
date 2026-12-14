---
title: "Отзывы и рейтинг"
description: "Практическая работа №19 по созданию игрового магазина PixelPort. Отзывы и рейтинг."
slug: "mediahub/lab-19"
courseId: "mediahub"
number: 19
order: 190
status: "published"
demo: false
---

![Игрок выбирает себя в шапке, пишет отзыв — и рейтинг игры сразу пересчитывается](/materials/mediahub/assets/screenshots/lab19-review.gif)

> **Сегодня ты сделаешь:** у PixelPort появятся игроки и отзывы. Можно выбрать, «кем играешь», написать отзыв с оценкой 👍 или 👎 — и он сразу появится на странице игры. Рейтинг перестанет быть числом, которое мы придумали: теперь это честный процент положительных отзывов, как в Steam. Впервые клиент не только читает данные, но и **отправляет** их на сервер — а значит, сервер должен всё проверять.

## Тикет PIX-019

![Игроки оставляют светящиеся карточки-отзывы на большой доске у входа в магазин](/materials/mediahub/assets/tickets/pix-019.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Мне задали неудобный вопрос: «Откуда у Neon Circuit 95% положительных?» Честный ответ — «мы так написали в файле». Так нельзя. Пусть игроки сами ставят 👍 или 👎 и пишут, что думают, а рейтинг считается из отзывов. Входа в аккаунт у нас пока нет — сделай переключатель «Играю как…» с нашими тестовыми игроками. И одно правило: один игрок — один отзыв на игру, иначе фанаты накрутят рейтинг.

**Критерии приёмки**

- [ ] В базе таблицы игроков и отзывов; у игры больше нет хранимого поля `rating`.
- [ ] Рейтинг в API — процент положительных отзывов; у игры без отзывов рейтинга нет (`null`).
- [ ] `GET /api/players`, `GET /api/games/{id}/reviews` и `POST /api/games/{id}/reviews` работают.
- [ ] Отзыв короче 10 символов или от несуществующего игрока — 400 с объяснением по каждому полю; игры нет — 404; успех — 201.
- [ ] В базе невозможны два отзыва одного игрока на одну игру.
- [ ] В шапке — переключатель «Играю как…» с аватаром; выбор запоминается.
- [ ] На странице игры — список отзывов, новые сверху, и форма. После отправки отзыв появляется в списке, рейтинг обновляется без перезагрузки.
- [ ] На GitHub Pages страница игры работает, вместо отзывов — пояснение.

## Что понадобится

Открой проект из №18. Возьми [архив изображений](/materials/mediahub/downloads/pixelport-images.zip) и [материалы курса](/materials/mediahub/downloads/pixelport-materials.zip). Если архивы уже распакованы, используй свои копии.

| Файл | Куда |
| --- | --- |
| `img/avatars/*.png` — 6 аватаров | `img/avatars/` |
| `materials/data/reviews.json` — игроки и 60 отзывов | `server/Data/reviews.json` |

Подготовь два терминала Git Bash. В первом перейди в `server` и введи пароль своей роли по инструкции из шага 5 работы №18. Если запущен `dotnet watch`, останови его перед изменением модели. Во втором терминале оставь открытым корень проекта с `package.json`. Он понадобится для TypeScript в шаге 6.

**Откуда берутся 95%?** Найди Neon Circuit в `data/catalog.json` и посмотри на `rating`. Теперь открой `reviews.json` и найди отзывы с `neon-circuit`. Сколько из них положительные? Запиши свой прогноз рейтинга. В шаге 4 сравнишь его с ответом API.

## Шаг 1. Игроки и отзывы в модели

Отзыв связывает игру и игрока. У одной игры много отзывов, один игрок может написать о разных играх. Вспомни `game_tags` из №17. Для связи игры с тегом хватало двух номеров. У отзыва есть ещё собственные данные — текст, рекомендация и время публикации. Поэтому дадим ему отдельный класс `Review`.

Создай `server/Data/Player.cs`:

```csharp
namespace PixelPort.Api.Data;

public class Player
{
    public int Id { get; set; }
    public required string Nickname { get; set; }
    public required string AvatarUrl { get; set; }

    public List<Review> Reviews { get; set; } = [];
}
```

И `server/Data/Review.cs`:

```csharp
namespace PixelPort.Api.Data;

public class Review
{
    public int Id { get; set; }
    public bool IsRecommended { get; set; }
    public required string Text { get; set; }
    public DateTime CreatedAt { get; set; }

    public int GameId { get; set; }
    public Game Game { get; set; } = null!;

    public int PlayerId { get; set; }
    public Player Player { get; set; } = null!;
}
```

В `server/Data/Game.cs` удали свойство `Rating`. Сразу после коллекции `Tags` добавь коллекцию отзывов. До замены старых обращений к `Rating` в шагах 2 и 3 редактор может подсвечивать ошибки.

```csharp
    public List<Review> Reviews { get; set; } = [];
```

Рейтинг больше не хранится — он будет **вычисляться** из отзывов. Хранить то, что можно посчитать, опасно: добавили отзыв, а рейтинг забыли обновить — и данные противоречат друг другу.

В `Data/PixelPortDb.cs` добавь два набора после `Tags`:

```csharp
    public DbSet<Player> Players => Set<Player>();
    public DbSet<Review> Reviews => Set<Review>();
```

В этом же файле удали строку с `ck_games_rating`. Сохрани ограничения для цены и скидки. Найди конец блока `model.Entity<Game>(…)`. Сразу после его `});`, **внутри метода `OnModelCreating`**, добавь настройки двух новых сущностей.

```csharp
        model.Entity<Player>().HasIndex(player => player.Nickname).IsUnique();

        model.Entity<Review>(review =>
        {
            // Один игрок — один отзыв на игру
            review.HasIndex(r => new { r.GameId, r.PlayerId }).IsUnique();
            review.Property(r => r.Text).HasMaxLength(1000);
            review.Property(r => r.CreatedAt).HasDefaultValueSql("now()");
        });
```

### Самостоятельно. Какие отзывы можно сохранить

Пусть в пустой таблице уже есть один отзыв с `GameId = 3` и `PlayerId = 2`. Для каждого варианта реши, допустит ли его уникальный индекс. Считай, что все указанные игры и игроки существуют.

<details>
<summary>Сверить ответ для трёх пар</summary>

| Игра | Игрок | Результат |
| --- | --- | --- |
| 3 | 4 | Другой игрок может оценить ту же игру |
| 7 | 2 | Тот же игрок может оценить другую игру |
| 3 | 2 | Пара уже занята, даже если изменить текст и оценку |

У отзыва есть собственный первичный ключ `Id`. Уникальный индекс из двух столбцов отдельно проверяет правило «один игрок — один отзыв на игру».

</details>

## Шаг 2. Начальные отзывы

Скопируй `materials/data/reviews.json` в `server/Data/`, если ещё не сделал этого. В файле 6 игроков и 60 отзывов, по пять на каждую из 12 игр. Возьми один отзыв и найди по его полям `game` и `player` соответствующий `slug` в каталоге и ник в списке игроков.

Открой `server/Data/CatalogSeeder.cs`. Сохрани метод `SeedIfEmpty` из №18. После его закрывающей скобки, перед последней скобкой класса `CatalogSeeder`, добавь записи для чтения файла и новый метод.

```csharp
    private record SeedPlayer(string Nickname, string AvatarUrl);
    private record SeedReview(string Game, string Player, bool IsRecommended, string Text, DateTime CreatedAt);
    private record SeedReviews(List<SeedPlayer> Players, List<SeedReview> Reviews);

    // Игроки и отзывы для начала: если игроков нет, переносим их из reviews.json
    public static int SeedReviewsIfEmpty(PixelPortDb db, string reviewsPath)
    {
        if (db.Players.Any())
        {
            return 0;
        }

        string json = File.ReadAllText(reviewsPath);
        var seed = JsonSerializer.Deserialize<SeedReviews>(json, JsonSerializerOptions.Web)
            ?? throw new InvalidDataException($"Файл {reviewsPath} пуст");

        var players = seed.Players.ToDictionary(
            item => item.Nickname,
            item => new Player { Nickname = item.Nickname, AvatarUrl = item.AvatarUrl });
        db.Players.AddRange(players.Values);

        var games = db.Games.ToDictionary(game => game.Slug);
        foreach (SeedReview item in seed.Reviews)
        {
            db.Reviews.Add(new Review
            {
                Game = games[item.Game],
                Player = players[item.Player],
                IsRecommended = item.IsRecommended,
                Text = item.Text,
                CreatedAt = item.CreatedAt,
            });
        }

        db.SaveChanges();
        return seed.Reviews.Count;
    }
```

Проследи за одной итерацией `foreach`. По ключу `item.Game` словарь `games` возвращает существующую игру, по `item.Player` словарь `players` возвращает игрока. EF Core запишет их номера во внешние ключи отзыва.

Обрати внимание на `db.Players.Any()`. Повторный запуск пропустит загрузку, если в базе уже есть игроки. Удаление одного отзыва и перезапуск сервера не восстановят его из файла.

Из записи `CatalogItem` в начале класса удали параметр `int Rating`, а в создании `Game` — строку `Rating = item.Rating,`. Поле `rating` в `catalog.json` останется: его по-прежнему читает GitHub Pages, а сервер просто пропустит.

В `server/Program.cs` найди блок `using (var scope = app.Services.CreateScope())`. Вставь код после сообщения о количестве игр, до закрывающей скобки блока. Порядок важен. Прежде чем искать игры по `slug`, загрузчик каталога должен сохранить их в базе.

```csharp
    string reviewsPath = Path.Combine(app.Environment.ContentRootPath, "Data", "reviews.json");
    int reviews = CatalogSeeder.SeedReviewsIfEmpty(db, reviewsPath);
    app.Logger.LogInformation("Начальные данные: добавлено отзывов {Added}", reviews);
```

`ContentRootPath` — папка `server`, а не корень сайта: файл с отзывами нужен только серверу, и наружу его отдавать незачем — охранник из №14 и не отдаст.

## Шаг 3. Рейтинг — вычисляемый

### Как считать рейтинг

Сравни три игры. Для каждой сначала посчитай количество положительных отзывов, затем раздели его на общее число отзывов. Чтобы сохранить точность при целочисленном делении, умножаем на 100 **до** деления.

| Положительных | Всего | Вычисление | Что увидит покупатель |
| --- | --- | --- | --- |
| 5 | 6 | `5 * 100 / 6` | 83% |
| 0 | 5 | `0 * 100 / 5` | 0% |
| 0 | 0 | Деление пропускаем | Пока нет отзывов |

У двух последних игр нет положительных отзывов. Но одну уже оценили пять человек, а другую ещё никто не оценивал. Для второй ситуации передаём `null`.

В `server/GameDtos.cs` у `GameSummary` и `GameDetails` поменяй `int Rating` на `int? Rating`. Только в `GameDetails` сразу после `Rating` добавь `int ReviewsCount,`.

В `GameMapping.ToSummary` найди последовательность `game.FinalPrice, game.Rating,`. Оставь `game.FinalPrice,` и замени **только** аргумент `game.Rating,` следующим фрагментом.

```csharp
        // Рейтинг — процент положительных отзывов. Нет отзывов — нет рейтинга
        game.Reviews.Count == 0 ? null : game.Reviews.Count(review => review.IsRecommended) * 100 / game.Reviews.Count,
```

В `ToDetails` замени тот же аргумент двумя значениями ниже. Порядок должен совпадать с параметрами записи `GameDetails`. После них сохрани `game.CoverAlt` и оставшуюся часть выражения.

```csharp
        game.Reviews.Count == 0 ? null : game.Reviews.Count(review => review.IsRecommended) * 100 / game.Reviews.Count,
        game.Reviews.Count,
```

Деление на ноль невозможно: при нуле отзывов мы до него не доходим. EF Core переведёт всё это в SQL с подзапросами `count(*)` — посмотри в консоли сервера.

В `server/GameEndpoints.cs` найди `found = sort switch`. Замени только последнюю ветку `_ => found.OrderByDescending(game => game.Rating),`. Для сортировки игре без отзывов временно присвоим значение `-1`. Это поставит её ниже игры с 0%. В ответе API по-прежнему будет `null`.

```csharp
                // Та же формула рейтинга, что в GameMapping; игры без отзывов — в конце
                _ => found.OrderByDescending(game => game.Reviews.Count == 0
                    ? -1
                    : game.Reviews.Count(review => review.IsRecommended) * 100 / game.Reviews.Count),
```

## Шаг 4. Миграция

Останови сервер. Из папки `server` выполни `dotnet build`. Если сборка упала, проверь присваивание `Rating = item.Rating` в `CatalogSeeder`, обе проекции `GameMapping`, типы DTO и сортировку по рейтингу. Создавай миграцию только после успешной сборки.

```bash
dotnet ef migrations add AddReviews
```

Обрати внимание на предупреждение:

```text
An operation was scaffolded that may result in the loss of data. Please review the migration for accuracy.
```

EF Core честно предупреждает: миграция **удаляет** столбец `rating`, и данные в нём пропадут. Открой `…_AddReviews.cs` и найди `DropColumn(name: "rating" …)`. Здесь это то, что мы хотим: рейтинг будет считаться из отзывов. Но в настоящем проекте такое предупреждение — повод остановиться и подумать, не нужно ли сначала перенести данные.

Проверь также метод `Down`. Он восстановит столбец, но исходные значения рейтинга из него уже потеряны. Задай пароль по №18, шаг 5. Проверь через `dotnet ef dbcontext info`, что выбрана твоя `pixelport_app_<код>`. Только после этого примени миграцию.

```bash
dotnet ef database update
```

В терминале 1 из `server` запусти `dotnet run`. Дождись сообщения о загрузке отзывов.

> ✅ **Контрольная точка 1.** При первом запуске добавлено 60 отзывов. Открой `http://localhost:5080/api/games/3`. У Neon Circuit значения `rating` и `reviewsCount` равны 100 и 5. Сравни с прогнозом из начала работы. В списке `/api/games` у Skyline Strikers рейтинг 60%. Сколько из пяти игроков её рекомендуют?

Останови сервер через Ctrl+C. При следующем запуске сообщение «добавлено отзывов 0» ожидаемо. Количество в журнале показывает, сколько строк добавил именно этот запуск.

## Шаг 5. API отзывов

В `GameDtos.cs` после `GenreInfo` добавь три записи:

```csharp
public record PlayerInfo(int Id, string Nickname, string AvatarUrl);

public record ReviewInfo(int Id, string Player, string AvatarUrl, bool IsRecommended, string Text, DateTime CreatedAt);

// Что присылает клиент, когда пишет отзыв
public record NewReview(int PlayerId, bool IsRecommended, string? Text);
```

Сравни `NewReview` и `ReviewInfo`. В запросе клиент передаёт номер игрока, рекомендацию и текст. Номер игры уже указан в пути. Сервер добавляет время, база выдаёт номер отзыва, а имя и аватар берутся из найденного игрока.

Создай `server/ReviewEndpoints.cs`. Внутри `MapReviewEndpoints` найди два обработчика `MapGet` и один `MapPost`. Читая последний, отметь, при каких условиях выполнение закончится до `SaveChangesAsync`.

```csharp
using Microsoft.EntityFrameworkCore;
using PixelPort.Api.Data;

namespace PixelPort.Api;

public static class ReviewEndpoints
{
    public static void MapReviewEndpoints(this WebApplication app)
    {
        var api = app.MapGroup("/api");

        api.MapGet("/players", async (PixelPortDb db) => await db.Players
            .OrderBy(player => player.Id)
            .Select(player => new PlayerInfo(player.Id, player.Nickname, player.AvatarUrl))
            .ToListAsync());

        api.MapGet("/games/{id:int}/reviews", async (PixelPortDb db, int id) =>
        {
            if (!await db.Games.AnyAsync(game => game.Id == id))
            {
                return GameNotFound(id);
            }

            List<ReviewInfo> reviews = await db.Reviews
                .Where(review => review.GameId == id)
                .OrderByDescending(review => review.CreatedAt)
                .Select(review => new ReviewInfo(
                    review.Id, review.Player.Nickname, review.Player.AvatarUrl,
                    review.IsRecommended, review.Text, review.CreatedAt))
                .ToListAsync();
            return Results.Ok(reviews);
        });

        api.MapPost("/games/{id:int}/reviews", async (PixelPortDb db, int id, NewReview input) =>
        {
            if (!await db.Games.AnyAsync(game => game.Id == id))
            {
                return GameNotFound(id);
            }

            // Проверяем всё, что прислал клиент: ему нельзя доверять
            var errors = new Dictionary<string, string[]>();
            string text = input.Text?.Trim() ?? "";
            if (text.Length < 10)
            {
                errors["text"] = ["Напиши хотя бы 10 символов"];
            }
            else if (text.Length > 1000)
            {
                errors["text"] = ["Не больше 1000 символов"];
            }

            Player? player = await db.Players.FindAsync(input.PlayerId);
            if (player is null)
            {
                errors["playerId"] = [$"Игрока с id {input.PlayerId} нет"];
            }

            if (errors.Count > 0)
            {
                return Results.ValidationProblem(errors);
            }

            var review = new Review
            {
                GameId = id,
                Player = player!,
                IsRecommended = input.IsRecommended,
                Text = text,
                CreatedAt = DateTime.UtcNow,
            };
            db.Reviews.Add(review);
            await db.SaveChangesAsync();

            var created = new ReviewInfo(
                review.Id, player!.Nickname, player.AvatarUrl,
                review.IsRecommended, review.Text, review.CreatedAt);
            return Results.Created($"/api/games/{id}/reviews", created);
        });
    }

    private static IResult GameNotFound(int id) => Results.Problem(
        statusCode: StatusCodes.Status404NotFound,
        title: "Игра не найдена",
        detail: $"В каталоге нет игры с id {id}");
}
```

- **`MapPost`** — эндпоинт для метода POST: «прими новое».
- **`NewReview input`** — параметр сложного типа. ASP.NET Core берёт его из **тела запроса** и превращает JSON в объект — привязка, как у параметров адреса в №15, только из тела.
- **Проверки.** Клиенту нельзя доверять: ему можно прислать что угодно, не только через нашу форму (опыт 2). Поэтому проверяем всё: текст после `Trim()` от 10 до 1000 символов, игрок существует. Все ошибки собираем в словарь и отдаём одним ответом — пользователь сразу видит все проблемы, а не по одной.
- **`FindAsync`** — поиск по первичному ключу: короче, чем `Where(…).FirstOrDefault`.
- **`Results.Created`** возвращает 201 и созданный отзыв. В этом примере заголовок `Location` ведёт к списку отзывов игры. Объект в теле ответа позволит сразу добавить новый отзыв на страницу.
- **`player!`** — восклицательный знак говорит компилятору «здесь точно не `null`»: мы проверили выше, при `null` уже вернули 400.

В `server/Program.cs` после `app.MapGameEndpoints();` добавь `app.MapReviewEndpoints();` перед `app.Run();`. Запусти `dotnet watch` в терминале 1. Дождись сообщения с адресом сервера.

В `server/pixelport.http` добавь следующие запросы перед блоком про файлы сервера. Пока отправь только два `GET`. Найди номер BearPaw в первом ответе и убедись по второму, что он ещё не писал о Neon Circuit. Если номер отличается от `2`, подставь полученный номер в оба запроса с его отзывами.

```http
### Игроки для переключателя «Играю как…»
GET {{host}}/api/players

### Отзывы на Neon Circuit, новые сверху
GET {{host}}/api/games/3/reviews

### Новый отзыв → 201 (BearPaw ещё не писал о Neon Circuit)
POST {{host}}/api/games/3/reviews
Content-Type: application/json

{ "playerId": 2, "isRecommended": false, "text": "Слишком быстро для меня, укачало." }

### Тот же игрок второй раз → 500 (а в квесте ★★★ — 409)
POST {{host}}/api/games/3/reviews
Content-Type: application/json

{ "playerId": 2, "isRecommended": true, "text": "Передумал, всё-таки отличная игра!" }

### Короткий текст и несуществующий игрок → 400 с двумя ошибками
POST {{host}}/api/games/3/reviews
Content-Type: application/json

{ "playerId": 99, "isRecommended": true, "text": "ок" }

### Отзыв на несуществующую игру → 404
POST {{host}}/api/games/999/reviews
Content-Type: application/json

{ "playerId": 1, "isRecommended": true, "text": "Такой игры нет, но отзыв хочется" }
```

### Контрольная точка 2. Один отзыв меняет два ответа

1. Перед первым `POST` предскажи новый рейтинг. У Neon Circuit пять положительных отзывов. BearPaw отправляет отрицательный.
2. Отправь первый `POST` **один раз**. Ожидается 201. Запиши `id` созданного отзыва из тела ответа. Это отдельный номер, он отличается по смыслу от `playerId` и номера игры в пути.
3. Повтори `GET /api/games/3/reviews` и `GET /api/games/3`. В списке шесть отзывов, рейтинг стал 83%. Открытие списка через `GET` ничего не добавляет.
4. Отправь второй `POST` с той же парой номеров. В базовой версии получишь 500, после квеста про конфликт — 409. В списке по-прежнему шесть отзывов. Подробности разберём в опыте 1.
5. Отправь два оставшихся запроса. В ответе 400 найди оба ключа, `text` и `playerId`. Для отсутствующей игры ожидается 404.

**Если проходишь шаг повторно.** Когда отзыв BearPaw уже есть, повторный `POST` не даст 201. Для продолжения работы достаточно проверить существующий отзыв. В шаге 7 будем использовать другую пару — SirLag и Cloud Bakery.

Если нужно снова показать первое добавление, удали только свой тестовый отзыв. В `psql` сверь `SELECT current_database(), current_user;` со своей `pixelport_app_<код>` и ролью. По записанному `id` сначала найди строку в `reviews` и проверь текст и автора. Полный сброс базы для повторения этого шага не требуется.

## Шаг 6. «Играю как…»

В терминале 2 из корня проекта запусти `npm run watch`. Оставь сервер работающим в терминале 1.

**Типы.** В `src/models.ts` у `Game` поменяй `rating: number;` на `rating: number | null;`. В `GameDetails` добавь `reviewsCount?: number;`. В режиме файла это поле отсутствует. В конце файла добавь следующие типы.

```ts
export interface Player {
  id: number;
  nickname: string;
  avatarUrl: string;
}

export interface Review {
  id: number;
  player: string;
  avatarUrl: string;
  isRecommended: boolean;
  text: string;
  createdAt: string;
}

export interface NewReview {
  playerId: number;
  isRecommended: boolean;
  text: string;
}
```

Сохрани изменения и посмотри на терминал 2. TypeScript укажет на арифметику с возможным `null` в `filters.ts`. В шаблонных строках подобной ошибки не будет, хотя пользователь увидел бы «null%». Поэтому обнови все три места.

- `filters.ts`, сортировка по рейтингу: `return (b.rating ?? -1) - (a.rating ?? -1);`
- `render.ts`, строка с рейтингом на карточке:

  ```ts
  const rating = game.rating === null ? "нет отзывов" : `👍 ${game.rating}%`;
  meta.textContent = `${game.genre} · ${game.year} · ${rating}`;
  ```

- `game-page.ts` — добавь функцию перед `renderGamePage` и используй её в `setText("#game-rating", formatRatingLine(game));`:

  ```ts
  export function formatRatingLine(game: GameDetails): string {
    if (game.rating === null) {
      return "Пока нет отзывов";
    }
    const count = game.reviewsCount === undefined ? "" : ` · отзывов: ${game.reviewsCount}`;
    return `${game.rating}% положительных${count}`;
  }
  ```

**Хранилище.** Выбранного игрока будем помнить в `localStorage`. В `storage.ts` добавь две функции:

```ts
export function loadText(name: string): string | null {
  return localStorage.getItem(storageKey(name));
}

export function saveText(name: string, value: string): void {
  localStorage.setItem(storageKey(name), value);
}
```

**API.** В `api.ts` дополни импорт типов (`NewReview`, `Player`, `Review`) и добавь в конец:

```ts
// ===== Игроки и отзывы: только с сервером =====
export async function fetchPlayers(): Promise<Player[]> {
  return getJson<Player[]>(`${API_BASE}/players`);
}

export async function fetchReviews(gameId: number): Promise<Review[]> {
  return getJson<Review[]>(`${API_BASE}/games/${gameId}/reviews`);
}

interface ProblemDetails {
  title: string;
  detail?: string;
  errors?: Record<string, string[]>;
}

export type PostReviewResult =
  | { ok: true; review: Review }
  | { ok: false; message: string; errors: Record<string, string[]> };

export async function postReview(gameId: number, input: NewReview): Promise<PostReviewResult> {
  const response = await fetch(`${API_BASE}/games/${gameId}/reviews`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(input),
  });

  if (response.ok) {
    return { ok: true, review: (await response.json()) as Review };
  }
  if (response.status >= 400 && response.status < 500) {
    const problem = (await response.json()) as ProblemDetails;
    return { ok: false, message: problem.detail ?? problem.title, errors: problem.errors ?? {} };
  }
  throw new Error(`Сервер ответил ошибкой ${response.status}`);
}
```

- `fetch(url, { method, headers, body })` — второй параметр `fetch`: метод **POST**, заголовок «в теле JSON» и само тело — объект, превращённый в строку.
- **`PostReviewResult`** — тип «или успех с отзывом, или неудача с ошибками». Поле `ok` у них разное (`true` / `false`), и после проверки `if (result.ok)` TypeScript точно знает, какие ещё поля есть. Такой тип называется **размеченным объединением**.
- Ответы **4xx** — «ты прислал что-то не то» — не исключение, а нормальный результат: их покажем у формы. **5xx** и обрыв сети — исключение, как раньше.

**Переключатель.** Создай `src/player.ts`. Проследи за двумя действиями. При загрузке выбирается игрок из хранилища, при смене игрока нужно сохранить выбор и сообщить о нём форме отзыва.

```ts
import type { Player } from "./models.js";
import { fetchPlayers } from "./api.js";
import { loadText, saveText } from "./storage.js";

// «Играю как…» — учебная замена входа в аккаунт: игрок выбирается из списка
let players: Player[] = [];
let currentId: number | null = null;

export function getCurrentPlayer(): Player | undefined {
  return players.find((player) => player.id === currentId);
}

export async function setupPlayerSwitch(): Promise<void> {
  const nav = document.querySelector("header nav ul");
  if (nav === null || nav.querySelector("#player") !== null) {
    return;
  }

  players = await fetchPlayers();
  const saved = Number(loadText("player"));
  currentId = players.some((player) => player.id === saved) ? saved : (players[0]?.id ?? null);

  const avatar = document.createElement("img");
  avatar.className = "player-avatar";
  avatar.alt = "";
  avatar.width = 32;
  avatar.height = 32;

  const select = document.createElement("select");
  select.id = "player";
  select.setAttribute("aria-label", "Играю как");
  for (const player of players) {
    const option = document.createElement("option");
    option.value = String(player.id);
    option.textContent = player.nickname;
    select.append(option);
  }
  select.value = String(currentId);

  const showAvatar = (): void => {
    avatar.src = getCurrentPlayer()?.avatarUrl ?? "";
  };
  showAvatar();

  select.addEventListener("change", () => {
    currentId = Number(select.value);
    saveText("player", select.value);
    showAvatar();
    document.dispatchEvent(new CustomEvent("playerchange"));
  });

  const item = document.createElement("li");
  item.className = "player-switch";
  item.append(avatar, select);
  nav.append(item);
}
```

Переключатель создаётся скриптом и добавляется последним пунктом в меню шапки — так он появится на всех страницах без правки пяти HTML-файлов. При смене игрока модуль отправляет своё событие **`playerchange`**: кому интересно (форме отзыва), тот подпишется. `CustomEvent` — событие, придуманное нами, по тем же правилам, что `click`.

Это учебная замена входа в аккаунт: любой может выбрать любого игрока. В настоящем магазине сервер узнавал бы игрока по паролю и не верил бы `playerId` из запроса.

## Шаг 7. Отзывы на странице игры

В `game.html` после закрывающего `</div>` блока `game-layout`, перед `</article>`:

```html
      <section class="reviews" id="reviews">
        <h2>Отзывы игроков</h2>
        <p class="reviews-offline" id="reviews-offline" hidden>
          Отзывы читают и пишут, когда магазин работает со своим сервером.
        </p>

        <form class="review-form" id="review-form" hidden novalidate>
          <p class="review-author" id="review-author"></p>
          <fieldset class="review-vote">
            <legend>Твоя оценка</legend>
            <label><input type="radio" name="vote" value="yes" checked> 👍 Рекомендую</label>
            <label><input type="radio" name="vote" value="no"> 👎 Не рекомендую</label>
          </fieldset>
          <label for="review-text">Отзыв</label>
          <textarea id="review-text" name="text" rows="4" placeholder="Что понравилось, что нет?"></textarea>
          <p class="field-error" id="review-text-error" aria-live="polite"></p>
          <button type="submit">Опубликовать</button>
          <p class="form-message" id="review-message" aria-live="polite"></p>
        </form>

        <ul class="review-list" id="review-list"></ul>
      </section>
```

`novalidate` у формы отключает встроенные проверки браузера: сегодня мы хотим видеть ответы **сервера**. Почему серверная проверка обязательна, даже если браузер проверяет сам, — опыт 2.

Создай `src/reviews.ts`. Сначала найди функцию `createReviewItem`, которая показывает один отзыв. Затем перейди к `setupReviews`. Здесь `GET` загружает существующие отзывы, а обработчик `submit` отправляет только новый.

```ts
import type { Review } from "./models.js";
import { fetchGame, fetchReviews, postReview } from "./api.js";
import { getCurrentPlayer } from "./player.js";
import { formatRatingLine } from "./game-page.js";
import { setText } from "./dom.js";

function createReviewItem(review: Review): HTMLLIElement {
  const item = document.createElement("li");
  item.className = review.isRecommended ? "review review-yes" : "review review-no";

  const avatar = document.createElement("img");
  avatar.src = review.avatarUrl;
  avatar.alt = "";
  avatar.width = 48;
  avatar.height = 48;

  const header = document.createElement("p");
  header.className = "review-header";
  const name = document.createElement("strong");
  name.textContent = review.player;
  const verdict = document.createElement("span");
  verdict.textContent = review.isRecommended ? "👍 Рекомендует" : "👎 Не рекомендует";
  const date = document.createElement("time");
  date.dateTime = review.createdAt;
  date.textContent = new Date(review.createdAt).toLocaleDateString("ru-RU");
  header.append(name, verdict, date);

  const text = document.createElement("p");
  text.textContent = review.text;

  const body = document.createElement("div");
  body.append(header, text);
  item.append(avatar, body);
  return item;
}

export async function setupReviews(gameId: number): Promise<void> {
  const list = document.querySelector<HTMLUListElement>("#review-list");
  const form = document.querySelector<HTMLFormElement>("#review-form");
  const textArea = document.querySelector<HTMLTextAreaElement>("#review-text");
  const submitButton = form?.querySelector<HTMLButtonElement>("button[type=submit]");
  if (list === null || form === null || textArea === null || submitButton == null) {
    return;
  }

  const reviews = await fetchReviews(gameId);
  list.replaceChildren(...reviews.map(createReviewItem));
  form.hidden = false;

  const showAuthor = (): void => {
    setText("#review-author", `Ты пишешь как ${getCurrentPlayer()?.nickname ?? "…"}`);
  };
  showAuthor();
  document.addEventListener("playerchange", showAuthor);

  form.addEventListener("submit", async (event) => {
    event.preventDefault();
    const player = getCurrentPlayer();
    if (player === undefined) {
      return;
    }

    setText("#review-text-error", "");
    setText("#review-message", "Отправляем…");
    submitButton.disabled = true; // второй клик не отправит отзыв второй раз

    try {
      const vote = new FormData(form).get("vote");
      const result = await postReview(gameId, {
        playerId: player.id,
        isRecommended: vote === "yes",
        text: textArea.value,
      });

      if (result.ok) {
        list.prepend(createReviewItem(result.review));
        textArea.value = "";
        setText("#review-message", "Спасибо! Отзыв опубликован.");
        const game = await fetchGame(gameId);
        if (game !== undefined) {
          setText("#game-rating", formatRatingLine(game));
        }
      } else {
        setText("#review-text-error", result.errors["text"]?.join(" ") ?? "");
        setText("#review-message", result.errors["text"] === undefined ? result.message : "");
      }
    } catch (error) {
      setText("#review-message", error instanceof Error ? error.message : "Не удалось отправить отзыв");
    } finally {
      submitButton.disabled = false;
    }
  });
}
```

- **`createReviewItem`** — карточка отзыва, по образцу `createGameCard`. Дата приходит строкой ISO (`2026-10-16T14:00:00Z`), `toLocaleDateString("ru-RU")` превращает её в `16.10.2026`.
- **`new FormData(form).get("vote")`** — значение выбранного переключателя `radio` по его `name`.
- **`submitButton.disabled = true`** на время отправки — второй клик не отправит отзыв дважды (опыт 4). В `finally` кнопку возвращаем в любом случае: и при успехе, и при ошибке.
- **После успеха** ответ `POST` даёт готовый отзыв для `prepend`. Для процента и количества нужен другой объект — `GameDetails`. Поэтому за `POST` следует `GET` одной игры. Увидишь эту пару запросов в Network.

В `main.ts`:

1. Замени существующую строку импорта из `./api.js` первой строкой ниже. Следующие две добавь рядом. Остальные импорты оставь на месте.

   ```ts
   import { USE_API, fetchGame, fetchGames, fetchGenres } from "./api.js";
   import { setupPlayerSwitch } from "./player.js";
   import { setupReviews } from "./reviews.js";
   ```

2. В `renderGameSection` внутри ветки `else` после `renderGamePage(…)` добавь следующий блок. Для отсутствующей игры отзывы загружать не нужно.

   ```ts
       if (USE_API) {
         await setupReviews(game.id);
       } else {
         const offline = document.querySelector<HTMLElement>("#reviews-offline");
         if (offline !== null) {
           offline.hidden = false;
         }
       }
   ```

3. В `start` вставь фрагмент первой строкой внутри `try`, перед `games = await fetchGames(ALL_GAMES);`. К моменту создания формы выбранный игрок уже должен быть известен.

   ```ts
       if (USE_API) {
         await setupPlayerSwitch();
       }
   ```

В Network найди запрос `games?sort=rating`. Заблокируй только этот URL, оставив доступ к `/api/players`, и обнови витрину. После ошибки сними блокировку и нажми «Повторить». В шапке должен остаться один переключатель. Найди в `player.ts` проверку, которая предотвращает повторное добавление `#player`.

**Стили.** В `css/styles.css` перед разделом «Узкие экраны» (номера следующих увеличь на 1):

```css
/* ===== 15. Игроки и отзывы ===== */
nav ul {
  align-items: center;
}

.player-switch {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: 8px;
}

.player-avatar {
  border-radius: 50%;
  border: 2px solid var(--color-accent);
}

.player-switch select {
  padding: 6px 10px;
}

.reviews {
  margin-top: 40px;
}

.review-form {
  display: grid;
  gap: 8px;
  max-width: 640px;
  padding: 20px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.review-form fieldset {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 24px;
  margin: 0;
}

.review-form button {
  justify-self: start;
}

.review-author {
  margin: 0;
  color: var(--color-accent);
  font-weight: 700;
}

.field-error {
  min-height: 1.4em;
  margin: 0;
  color: #ff8a8a;
}

.review-list {
  display: grid;
  gap: 12px;
  max-width: 760px;
  margin: 24px 0 0;
  padding: 0;
  list-style: none;
}

.review {
  display: flex;
  gap: 16px;
  padding: 16px;
  background-color: var(--color-surface);
  border-left: 4px solid var(--color-accent);
  border-radius: var(--radius-md);
}

.review-no {
  border-left-color: #ff8a8a;
}

.review img {
  flex-shrink: 0;
  border-radius: 50%;
}

.review-header {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 12px;
  margin: 0 0 4px;
}

.review-header time {
  color: var(--color-text-muted);
}

.review p:last-child {
  margin: 0;
}
```

> ✅ **Контрольная точка 3.** На `localhost:5080` открой **Network → Fetch/XHR**. Для этого опыта используем Cloud Bakery, чтобы результат проверки Neon Circuit в шаге 5 не влиял на расчёт.
> - В шапке аватар и список из 6 игроков. Выбери SirLag, обнови страницу — выбор сохранился.
> - Страница Cloud Bakery: 5 отзывов, «100% положительных · отзывов: 5». SirLag о ней ещё не писал.
> - Отправь «коротко». Найди в ответе 400 поле `errors.text` и сравни его с сообщением под полем. Число отзывов должно остаться равным пяти.
> - Выбери 👎 и напиши, например, «После третьего уровня задания повторяются». Ожидается `POST` со статусом 201, затем `GET` игры со статусом 200. Без F5 новый отзыв появится сверху, а рейтинг станет «83% положительных · отзывов: 6».
> - Введи текст длиной от 10 символов ещё раз от того же игрока. Получишь ошибку повторного отзыва. Если оставить поле пустым, сработает более ранняя проверка длины текста.
> - На Live Server страница игры работает, вместо отзывов — пояснение, переключателя в шапке нет.

![Отзывы и форма на странице игры](/materials/mediahub/assets/screenshots/lab19-result.webp)

## 🔧 Сломай нарочно

**Опыт 1. Второй отзыв.** Повтори запрос «Тот же игрок второй раз» из `pixelport.http` и посмотри консоль сервера:

```text
Microsoft.EntityFrameworkCore.DbUpdateException: An error occurred while saving the entity changes. See the inner exception for details.
 ---> Npgsql.PostgresException (0x80004005): 23505: duplicate key value violates unique constraint "ix_reviews_game_id_player_id"
```

База сделала свою работу: второй отзыв не записан, накрутки нет. А сервер — нет: на обычное действие пользователя он ответил «500, я сломался», хотя ничего не сломалось. `23505` — код PostgreSQL «нарушена уникальность». Правильный ответ здесь — **409 Conflict**: «твой запрос противоречит тому, что уже есть». Это квест ★★★.

**Опыт 2. Проверка только в браузере.** Закомментируй в `ReviewEndpoints.cs` проверку длины текста (весь `if … else if`). А в `game.html` у `<textarea>` добавь `required minlength="10"` и убери у формы `novalidate`. В браузере форма теперь сама не пускает короткий текст — кажется, всё защищено. Отправь из `pixelport.http`:

```http
POST {{host}}/api/games/6/reviews
Content-Type: application/json

{ "playerId": 5, "isRecommended": true, "text": "ок" }
```

Если пара «игра — игрок» свободна, ответ 201 покажет, что короткий текст попал в базу без участия формы. Если игрок уже оставил отзыв, выбери по списку отзывов свободную пару. Запиши `id` из ответа 201. Верни серверную проверку и исходные атрибуты формы. В `psql` проверь имя базы и роль, затем удали только тестовую строку по её `id`. Не удаляй все отзывы с совпадающим текстом.

**Опыт 3. Не тот JSON.** Отправь `{ "playerId": "два", "isRecommended": true, "text": "Хорошая игра, правда" }`:

```text
HTTP/1.1 400 Bad Request
"title": "Microsoft.AspNetCore.Http.BadHttpRequestException",
"detail": "Failed to read parameter \"NewReview input\" from the request body as JSON."
```

До нашего кода запрос даже не дошёл: ASP.NET Core не смог собрать `NewReview` из строки «два» вместо числа. Сравни с опытом про `maxPrice=дёшево` в №15 — то же самое, только в теле.

**Опыт 4. Двойной клик.** Закомментируй `submitButton.disabled = true;` в `reviews.ts`. Выбери игрока, который ещё не писал об игре, напиши отзыв и **очень быстро** дважды нажми «Опубликовать» (или Enter, а затем клик). В Network два запроса POST: первый 201, второй 500. Без уникального индекса в базе было бы два одинаковых отзыва. Блокировка кнопки — первая линия защиты, индекс — последняя. Верни строку.

**Опыт 5. Игра без отзывов.** В №20 у новой игры ещё не будет отзывов. Сейчас смоделируй это состояние на уровне SQL. В `psql` в своей базе приложения выполни запрос, который для расчёта выбирает только отзывы Ember Leap с заведомо невыполнимым условием.

```sql
SELECT COUNT(*) AS reviews_count,
       COUNT(*) FILTER (WHERE is_recommended) * 100 / NULLIF(COUNT(*), 0) AS rating
FROM reviews
WHERE game_id = 11 AND FALSE;
```

Получится ноль отзывов и `NULL` в поле рейтинга. `NULLIF` возвращает `NULL`, если количество равно нулю. Убери `AND FALSE` и сравни результат с фактическими отзывами. Записи в базе не изменились. В №20 проследим путь от `rating: null` в ответе API до надписи «Пока нет отзывов» на странице новой игры.

## Дополнительные квесты

### ★★ Сколько осталось

Под полем отзыва покажи счётчик «осталось 987 символов», который обновляется при вводе и краснеет, когда меньше 50. Когда текста меньше 10 символов, кнопка «Опубликовать» пусть будет неактивной. Это удобство, а не защита: серверную проверку не трогай. Проверь опыт 2 ещё раз — сервер по-прежнему должен ответить 400.

### ★★ Мой отзыв

Если текущий игрок уже оставил отзыв на эту игру, вместо формы покажи «Твой отзыв опубликован» и выдели его карточку в списке рамкой. При смене игрока в шапке форма и выделение должны обновляться сразу, без перезагрузки страницы.

### ★★★ Понятный конфликт

Сделай так, чтобы повторный отзыв давал не 500, а **409 Conflict** в формате Problem Details: «Отзыв уже есть. Nova уже оставил отзыв на эту игру. Один игрок — один отзыв». Перехватывай не любое исключение, а только нарушение уникальности: `DbUpdateException`, у которого `InnerException` — `PostgresException` с `SqlState` равным `"23505"`. Подсказка: `catch (…) when (…)`. Проверь в `.http` и на странице: под формой должно появиться понятное сообщение. Почему фронтенд для этого менять не пришлось?

## Вопросы к защите

1. Почему рейтинг больше не хранится в таблице? Что плохого в хранении того, что можно вычислить?
2. Как устроен уникальный индекс `(game_id, player_id)`? Что он разрешает и что запрещает?
3. О чём предупредил EF Core при создании миграции и почему?
4. Чем `NewReview` отличается от `ReviewInfo`? Почему в нём нет `Id` и `CreatedAt`?
5. Откуда сервер берёт `NewReview input`? А `id`?
6. Какие коды ответа может вернуть POST отзыва и что означает каждый?
7. Зачем проверять текст на сервере, если можно поставить `minlength` в браузере?
8. Как работает переключатель «Играю как…»? Почему это не настоящая защита?
9. Что такое `PostReviewResult` и почему 400 — не исключение?

## Если не получилось

- **Сборка ссылается на удалённое свойство `Rating`.** Проверь `CatalogSeeder`, обе проекции в `GameMapping` и ветку сортировки в `GameEndpoints`.
- **После перезапуска добавлено 0 отзывов.** Запроси список по конкретной игре. Если он заполнен, загрузчик правильно пропустил повторную вставку.
- **После смены игрока под формой прежний автор.** Проверь имя события `playerchange` в `player.ts` и `reviews.ts`.
- **Отзыв появился, но процент не изменился.** Сравни значения `reviewsCount` до и после. Ещё одна положительная оценка при 100% увеличивает только количество. Проверь ответ повторного `GET`.

## Сдача

Покажи успешную отправку и объясни, почему второй отзыв той же пары отклоняется. Верни код после опытов. Останови обе команды `watch` через Ctrl+C. В терминале 1 выполни `unset PGPASSWORD`. Команды ниже выполняй в терминале 2 из корня проекта. При ошибке сборки исправь её до коммита.

```bash
npm run build
git add server src js game.html css/styles.css img/avatars
git status
git commit -m "Add player reviews with computed rating"
git push
```

Сверь изменения перед коммитом. В проект входят миграция `AddReviews`, файл `server/Data/reviews.json` и аватары. Новые отзывы из формы остаются в твоей базе. При первом запуске на чистой базе загрузчик создаст 60 исходных отзывов. В №20 используем знакомый способ отправки JSON для создания игры.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `HasIndex(r => new { r.A, r.B }).IsUnique()` | Уникальная пара столбцов |
| `HasDefaultValueSql("now()")` | Значение по умолчанию от базы |
| `int?` / `number \| null` | Значения может не быть |
| `app.MapPost("/путь", async (…, Dto input) => …)` | POST, тело запроса → объект |
| `Results.Created(location, x)` | 201 Created + заголовок `Location` |
| `db.Players.FindAsync(id)` | Поиск по первичному ключу |
| `fetch(url, { method: "POST", headers, body: JSON.stringify(x) })` | Отправить JSON |
| `{ ok: true; … } \| { ok: false; … }` | Размеченное объединение |
| `new FormData(form).get("name")` | Значение поля формы |
| `new CustomEvent("имя")`, `dispatchEvent` | Своё событие |
| `try { … } finally { … }` | `finally` выполнится всегда |
| 201 / 400 / 404 / 409 / 500 | Создано / неверный запрос / нет ресурса / конфликт / сломался сервер |
