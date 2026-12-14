---
title: "Похожие игры"
description: "Практическая работа №23 по созданию игрового магазина PixelPort. Похожие игры."
slug: "mediahub/lab-23"
courseId: "mediahub"
number: 23
order: 230
status: "published"
demo: false
---

![Под Hollow Bell — три игры с общими тегами, и видно, что у них общего](/materials/mediahub/assets/screenshots/lab23-similar.webp)

> **Сегодня ты сделаешь:** на странице игры появится блок «Вам может понравиться» — игры с общими тегами, самые похожие первыми, и под каждой подписано, что у них общего. Сначала ты найдёшь похожие игры руками на SQL, соединив таблицу саму с собой, потом напишешь тот же запрос на LINQ и сравнишь с SQL, который сгенерирует EF Core. По дороге увидишь, как один лишний цикл превращает 3 запроса к базе в 6.

## Тикет PIX-023

![Гоша связывает коробки игр на полке светящимися нитями, как карту созвездий](/materials/mediahub/assets/tickets/pix-023.webp)

> <img src="/materials/mediahub/assets/tickets/anya.webp" alt="" width="48" align="left"> **От:** Аня, продакт-менеджер PixelPort
>
> Смотрю аналитику: человек открыл Hollow Bell, дочитал до конца — и ушёл. Ему просто нечего было посмотреть дальше! Хочу внизу страницы игры «Вам может понравиться»: игры с похожими темами. И подпиши, чем похожи: «атмосфера, детектив» — так человек поймёт, почему мы советуем, и поверит совету. Теги у нас уже есть, а мы их только показываем.

**Критерии приёмки**

- [ ] `GET /api/games/{id}/similar` — до 4 игр, у которых есть общие теги с игрой `id`, и список этих общих тегов.
- [ ] Сама игра в список не попадает; игры без общих тегов — тоже.
- [ ] Порядок: больше общих тегов — выше; при равенстве — сначала игры того же жанра, потом по алфавиту.
- [ ] Несуществующая игра — 404.
- [ ] Каталог для карточек загружается одним запросом, а не по запросу на игру.
- [ ] На странице игры блок «Вам может понравиться»: карточки как в каталоге, с подписью «Общее: …», кнопки «В корзину» и ♡ работают.
- [ ] Нет похожих или магазин без сервера — блока нет.
- [ ] Запрос на SQL лежит в `db/04_similar.sql`.

## Что понадобится

Продолжай проект из №22. В первом терминале Git Bash из папки `server` задай `PGPASSWORD` по шагу 5 работы №18. Сервер запустим после добавления маршрута. Во втором терминале открой корень проекта. Отсюда будем запускать `psql`, а затем `npm run watch`.

**Задача на занятие.** На примере Hollow Bell пройди весь путь рекомендации. Сначала найди общие теги вручную, затем получи те же игры через SQL и API. В конце сравни первую строку результата SQL с первой карточкой на странице.

Расчёты ниже относятся к 12 исходным играм. Игры, которые ты добавил в №20–22 без тегов, на результат не влияют. Если выполнял квест про добавление тегов, в выборке могут появиться и твои игры.

## Шаг 1. Что значит «похожа»

У Hollow Bell три тега — «туман», «детектив», «атмосфера». Прикрой последний столбец таблицы и выпиши для каждой игры только те теги, которые есть и у Hollow Bell. За каждое совпадение начисли один балл.

| Игра | Теги | Общих с Hollow Bell |
| --- | --- | --- |
| Polar Signal | север, детектив, атмосфера | 2 |
| Lantern Valley | уют, атмосфера, для двоих | 1 |
| Mossbound | лес, исследование, атмосфера | 1 |
| Orbital Echo | космос, исследование, сюжет | 0 |

Polar Signal получает два балла. Lantern Valley и Mossbound получают по одному. Orbital Echo не попадает в список. Лимит в четыре карточки задаёт максимум, поэтому здесь достаточно трёх.

### Самостоятельно. Как разрешить ничью

Представь, что игра А совпала по двум тегам, но относится к другому жанру. Игра Б того же жанра, что и Hollow Bell, совпала по одному тегу. Какая будет первой? Изменится ли ответ, если у обеих игр окажется по одному общему тегу?

<details>
<summary>Сверить порядок</summary>

Сначала выше игра А. Совпадение жанра учитываем только при одинаковом числе общих тегов. Во втором случае первой станет игра Б. Если и по жанру различий нет, сравним названия по алфавиту.

</details>

## Шаг 2. Похожие игры на SQL

Во втором терминале из корня репозитория подключись к базе приложения. Подставь свои роль и имя базы из №18.

```bash
psql -X -h 127.0.0.1 -p 5432 -U is31_ivanov -d pixelport_app_is31_ivanov
```

Внутри `psql` выполни по очереди `\conninfo` и `\d game_tags`. В базе `pixelport_app_<код>` таблицу создал EF Core. Здесь столбцы называются `games_id` и `tags_id`. Если видишь `game_id` и `tag_id`, вероятно, открыл учебную базу из №17.

Сначала получи только связи Hollow Bell. Каждая строка означает, что игре присвоен один тег.

```sql
SELECT games_id, tags_id
FROM game_tags
WHERE games_id = 9;
```

**2.1. Соединяем таблицу с собой.** Выбери любой из трёх номеров тегов. Чтобы найти все игры с этим тегом, нужно ещё раз обратиться к `game_tags`. Дадим одной таблице два имени. Через `mine` возьмём теги Hollow Bell, через `theirs` найдём игры с такими же тегами.

```sql
SELECT mine.games_id, mine.tags_id, theirs.games_id AS other_game
FROM game_tags AS mine
JOIN game_tags AS theirs ON theirs.tags_id = mine.tags_id
WHERE mine.games_id = 9;
```

Найди строки, где `other_game` равно 9. Их три, по одной на каждый тег самой Hollow Bell. Ещё четыре строки относятся к другим играм. Найди среди них две строки с `other_game = 7` и сравни `tags_id`. Почему удаление повторов сейчас лишит нас полезной информации?

**2.2. Исключаем исходную игру.** В предыдущем запросе допиши второе условие в `ON` перед строкой `WHERE`. Выполни запрос снова.

```sql
SELECT mine.tags_id, theirs.games_id AS other_game
FROM game_tags AS mine
JOIN game_tags AS theirs ON theirs.tags_id = mine.tags_id
                        AND theirs.games_id <> mine.games_id
WHERE mine.games_id = 9
ORDER BY other_game, mine.tags_id;
```

> ✅ **Контрольная точка 1.** В исходном каталоге получится четыре строки с номерами 2, 6, 7 и 7. Игр всего три. Две строки игры 7 дадут Polar Signal два балла после группировки.

**2.3. Считаем и подписываем.** Создай `db/04_similar.sql`. Сохрани в нём только итоговый запрос ниже. Проследи, что дают три дополнительных соединения. `origin` нужен для жанра исходной игры, `other` — для названия и жанра кандидата, `tags` — для подписи на карточке.

```sql
-- PixelPort: игры, похожие на Hollow Bell (id 9), по общим тегам
-- Запускать в базе приложения pixelport_app_<код>: таблицы там создал EF Core,
-- поэтому столбцы связующей таблицы называются games_id и tags_id

SELECT other.title,
       COUNT(*) AS common,
       STRING_AGG(tags.name, ', ' ORDER BY tags.name) AS common_tags
FROM game_tags AS mine
JOIN games AS origin ON origin.id = mine.games_id
JOIN game_tags AS theirs ON theirs.tags_id = mine.tags_id
                        AND theirs.games_id <> mine.games_id
JOIN games AS other ON other.id = theirs.games_id
JOIN tags ON tags.id = mine.tags_id
WHERE mine.games_id = 9
GROUP BY other.id, other.title, other.genre_id, origin.genre_id
ORDER BY common DESC, (other.genre_id = origin.genre_id) DESC, other.title
LIMIT 4;
```

Сохрани файл и выполни `\i db/04_similar.sql` в `psql`. Сравни результат с ручным подсчётом из шага 1.

```text
     title      | common |     common_tags
----------------+--------+---------------------
 Polar Signal   |      2 | атмосфера, детектив
 Lantern Valley |      1 | атмосфера
 Mossbound      |      1 | атмосфера
```

До группировки две строки Polar Signal обозначали два совпадения. После `GROUP BY` значение `COUNT(*)` показывает их количество, а `STRING_AGG` собирает названия тегов в подпись. Внутренний `ORDER BY tags.name` задаёт порядок слов в подписи. Внешний `ORDER BY` определяет порядок самих игр.

Временно замени `WHERE mine.games_id = 9` на `WHERE mine.games_id = 4`, сохрани файл и повтори `\i db/04_similar.sql`. Для Iron Harbor в исходном каталоге найдётся только Cloud Bakery с тегом «строительство».

Теперь подставь номер 2 (Mossbound). У четырёх игр по одному общему тегу. Первой идёт Orbital Echo благодаря совпадению жанра. Найди в `ORDER BY` выражение, которое решает эту ничью. **Верни номер 9**, сохрани файл и выйди из `psql` через `\q`.

## Шаг 3. Тот же запрос на LINQ

В `server/GameDtos.cs` перед записью `NewOrder` добавь тип ответа. Свойство `Game` содержит уже знакомый набор полей карточки. В `CommonTags` войдут только совпавшие теги. Например, «север» есть у Polar Signal, но в рекомендации для Hollow Bell его не будет.

```csharp
// Похожая игра: карточка и теги, общие с исходной игрой
public record SimilarGame(GameSummary Game, List<string> CommonTags);
```

В `server/GameEndpoints.cs` внутри `MapGameEndpoints` перед `api.MapGet("/genres", …)` добавь маршрут ниже. Внутри него три части. Сначала узнаём, с чем сравнивать, затем выбираем подходящие игры и только после этого загружаем данные для карточек.

```csharp
        api.MapGet("/games/{id:int}/similar", async (PixelPortDb db, int id) =>
        {
            // 1. Теги исходной игры
            Game? game = await db.Games
                .Include(item => item.Tags)
                .FirstOrDefaultAsync(item => item.Id == id);
            if (game is null)
            {
                return Results.Problem(
                    statusCode: StatusCodes.Status404NotFound,
                    title: "Игра не найдена",
                    detail: $"В каталоге нет игры с id {id}");
            }
            List<int> tagIds = game.Tags.Select(tag => tag.Id).ToList();

            // 2. Другие игры с общими тегами: чем больше общих, тем выше; при равенстве — сначала тот же жанр
            var matches = await db.Games
                .Where(other => other.Id != id)
                .Select(other => new
                {
                    other.Id,
                    other.Title,
                    SameGenre = other.GenreId == game.GenreId,
                    CommonTags = other.Tags
                        .Where(tag => tagIds.Contains(tag.Id))
                        .OrderBy(tag => tag.Name)
                        .Select(tag => tag.Name)
                        .ToList(),
                })
                .Where(match => match.CommonTags.Count > 0)
                .OrderByDescending(match => match.CommonTags.Count)
                .ThenByDescending(match => match.SameGenre)
                .ThenBy(match => match.Title)
                .Take(4)
                .ToListAsync();

            // 3. Карточки найденных игр — одним запросом, потом в порядке похожести
            List<int> ids = matches.Select(match => match.Id).ToList();
            Dictionary<int, GameSummary> cards = await db.Games
                .Where(other => ids.Contains(other.Id))
                .Select(GameMapping.ToSummary)
                .ToDictionaryAsync(card => card.Id);

            List<SimilarGame> similar = matches
                .Select(match => new SimilarGame(cards[match.Id], match.CommonTags))
                .ToList();
            return Results.Ok(similar);
        });
```

Разберём по пронумерованным комментариям.

1. **Теги исходной игры.** `Include(item => item.Tags)` — загрузить игру сразу с тегами (без него `game.Tags` был бы пустым). Нам нужны только номера тегов.
2. **Похожие.** Для каждой другой игры собираем анонимный объект: номер, название, тот же ли жанр, общие теги. `other.Tags.Where(tag => tagIds.Contains(tag.Id))` — «теги этой игры, которые есть и у исходной». Дальше фильтр «хоть один общий», сортировка в три ключа и `Take(4)`. Обрати внимание: **`OrderByDescending(… .Count)`** — сортировка по числу общих тегов, как `ORDER BY common DESC` в SQL. `ThenByDescending(match => match.SameGenre)` ставит `true` выше `false`.
3. **Карточки.** В `matches` уже определён порядок рекомендаций. Для Hollow Bell это номера `7, 6, 2`. Условие `ids.Contains(…)` выбирает все три карточки за один запрос, но само по себе не задаёт порядок строк. Поэтому в конце перебираем `matches` и берём из словаря `cards` данные по каждому номеру.

Тип элементов `matches` компилятор выводит из `new { … }`. Промежуточные поля `SameGenre` и `Id` нужны для сортировки и поиска карточек. В ответ клиенту отдаём `SimilarGame`.

**Один запрос или три?** Браузер один раз обращается к `/similar`. Сервер для этого обращения выполняет несколько SQL-команд. Условие из тикета касается последней части — данные всех отобранных карточек должны прийти из базы за один запрос.

## Шаг 4. Проверяем и сравниваем SQL

Добавь в `pixelport.http` перед `### Новая игра → 201`:

```http
### Похожие на Hollow Bell → 200, три игры, Polar Signal первой
GET {{host}}/api/games/9/similar

### Похожие на Iron Harbor → 200, одна игра
GET {{host}}/api/games/4/similar

### Похожие на несуществующую игру → 404
GET {{host}}/api/games/999/similar
```

В терминале 1 из `server` запусти `dotnet watch`. Дождись адреса `http://localhost:5080` и отправь запросы по одному через REST Client.

> ✅ **Контрольная точка 2.** В первом ответе найди `game.title` и `commonTags`. У Polar Signal ожидаются «атмосфера» и «детектив». За ней идут Lantern Valley и Mossbound. Второй запрос возвращает массив из одной игры, третий — 404. Для существующей игры без тегов ожидается 200 и пустой массив `[]`.

Отправь **только первый запрос** ещё раз из REST Client. Так в журнал не попадут одновременные обращения за отзывами и данными страницы. Найди в терминале сервера три записи `Executed DbCommand`. Сопоставляй их по назначению, имена параметров и вид SQL могут отличаться.

1. игра 9 с тегами — `LEFT JOIN` на `game_tags` и `tags`;
2. отбор похожих — найди проверку наличия совпадений, подсчёт общих тегов при сортировке и ограничение `LIMIT`;
3. карточки — `WHERE g.id = ANY (@ids)`.

В файле `04_similar.sql` ты получил названия, число совпадений и подпись. Для сайта дополнительно нужны цена, рейтинг и обложка. Посмотри, в какой команде запрашиваются эти столбцы. В опыте 3 сравним число команд при загрузке каждой карточки по отдельности.

## Шаг 5. Блок на странице игры

В терминале 2 из корня проекта запусти `npm run watch`. В конец `src/models.ts` добавь интерфейс. Сравни имена его полей с JSON из шага 4.

```ts
// Похожая игра: карточка и общие с исходной игрой теги
export interface SimilarGame {
  game: Game;
  commonTags: string[];
}
```

В `api.ts` в импорт типов добавь `SimilarGame`, а в раздел «Игроки, отзывы, заказы: только с сервером» перед `fetchLibrary`:

```ts
export async function fetchSimilar(gameId: number): Promise<SimilarGame[]> {
  return getJson<SimilarGame[]>(`${API_BASE}/games/${gameId}/similar`);
}
```

В `game.html` перед секцией отзывов `<section class="reviews" id="reviews">` вставь:

```html
      <section class="similar" id="similar" hidden>
        <h2>Вам может понравиться</h2>
        <div class="catalog-grid" id="similar-games"></div>
      </section>
```

Класс `catalog-grid` — тот же, что у каталога на главной: сетка карточек уже готова.

Создай `src/similar.ts`. В `createSimilarCard` обрати внимание на `item.game` и `item.commonTags`. Первое значение передаём готовой функции создания карточки, второе используем для объяснения рекомендации.

```ts
import type { SimilarGame } from "./models.js";
import { fetchSimilar } from "./api.js";
import { createGameCard, type CardState } from "./render.js";

function createSimilarCard(item: SimilarGame, state: CardState): HTMLElement {
  const card = createGameCard(item.game, state);

  // Почему игра здесь: общие теги — над ценой
  const common = document.createElement("p");
  common.className = "common-tags";
  common.textContent = `Общее: ${item.commonTags.join(", ")}`;
  card.insertBefore(common, card.querySelector(".price"));
  return card;
}

export async function setupSimilar(gameId: number, getState: (id: number) => CardState): Promise<void> {
  const section = document.querySelector<HTMLElement>("#similar");
  const grid = document.querySelector<HTMLDivElement>("#similar-games");
  if (section === null || grid === null) {
    return;
  }

  const similar = await fetchSimilar(gameId);
  grid.replaceChildren(...similar.map((item) => createSimilarCard(item, getState(item.game.id))));
  // Похожих нет (например, у новой игры без тегов) — блок не показываем
  section.hidden = similar.length === 0;
}
```

- **`createGameCard` из №08** уже создаёт обложку, жанр, рейтинг, цену, ♡ и «В корзину». Общий обработчик кликов из №09 увидит кнопки и на новых карточках.
- **`insertBefore(новый, перед_каким)`** вставляет подпись над ценой. `card.querySelector(".price")` ищет только внутри этой карточки.
- **`getState`** вызывается для каждой рекомендации. Если открыта Hollow Bell с номером 9, а строится карточка Polar Signal, в `getState` должен попасть номер 7. Иначе каждая карточка повторит состояние кнопок исходной игры.

В `src/main.ts` добавь `import { setupSimilar } from "./similar.js";`. Внутри `renderGameSection` найди вызов `await setupReviews(game.id);`. Вставь перед ним строку с `await setupSimilar(…)`. В примере показано окружение этой строки. Оставь существующую ветку `else` с пояснением для режима файла.

```ts
    if (USE_API) {
      await setupSimilar(game.id, (id) => ({ inCart: cart.has(id), wished: wishlist.has(id) }));
      await setupReviews(game.id);
    } else {
```

В `css/styles.css` перед правилом `.buy-box` добавь:

```css
.similar {
  margin-top: 48px;
}

.common-tags {
  color: var(--color-text-muted);
  font-size: 14px;
}
```

Дождись сборки во втором терминале. Открой `http://localhost:5080/game.html?id=9` и найди в Network запрос `/api/games/9/similar`. Сравни первую карточку с ответом API и первой строкой отчёта SQL.

> ✅ **Контрольная точка 3.**
> - Hollow Bell (`game.html?id=9`): «Вам может понравиться» — Polar Signal («Общее: атмосфера, детектив»), Lantern Valley, Mossbound.
> - Если Polar Signal ещё нет в корзине, добавь её и проверь, что счётчик вырос на один. Нажми ♡ и обнови страницу. Изменилась отметка на карточке Polar Signal, а состояние самой Hollow Bell осталось прежним.
> - Для Mossbound (`?id=2`) все четыре рекомендации имеют по одному общему тегу. Объясни, почему Orbital Echo опередила Hollow Bell, хотя по алфавиту Hollow Bell идёт раньше.
> - Открой существующую игру без тегов, например пробную из №22. Если такой нет, добавь отдельную игру через админку. В Network ожидается 200 и `[]`, на странице блок рекомендаций скрыт.
> - Через Live Server `game.html?id=9` — блока нет, отзывов тоже.

## 🔧 Сломай нарочно

**Опыт 1. Похожа сама на себя.** В шаге 2 эндпоинта убери строку `.Where(other => other.Id != id)`. Перезапусти, запроси похожие на Hollow Bell — первой стоит сама Hollow Bell с тремя общими тегами: самая похожая игра на свете. То же, что в psql в шаге 2.1. Верни строку.

**Опыт 2. Без фильтра.** Временно убери `.Where(match => match.CommonTags.Count > 0)`. Открой Iron Harbor. Кроме Cloud Bakery могут появиться игры с пустым `commonTags` и подписью «Общее: » без слов. Конкретные названия зависят от добавленных игр. Объясни, почему `Take(4)` не гарантирует наличие хотя бы одного совпадения. Верни фильтр.

**Опыт 3. Запрос в цикле.** Шаг 3 эндпоинта (от `List<int> ids` до `.ToList();`) замени на:

```csharp
            var similar = new List<SimilarGame>();
            foreach (var match in matches)
            {
                GameSummary card = await db.Games
                    .Where(other => other.Id == match.Id)
                    .Select(GameMapping.ToSummary)
                    .FirstAsync();
                similar.Add(new SimilarGame(card, match.CommonTags));
            }
```

Выполни через REST Client запрос для Hollow Bell. На исходных данных вместо трёх SQL-команд получится пять. Первые две команды остались прежними, а вместо одной общей команды для карточек появились три отдельных. Для четырёх рекомендаций получится шесть команд. Это пример проблемы **N+1** — после получения списка выполняется отдельный запрос для каждого элемента. Верни вариант со словарём и повтори подсчёт.

**Опыт 4. Тег пропал.** Открой отдельный терминал с `psql` и сверь `\conninfo`. В своей базе приложения начни транзакцию. Временно убери связь Polar Signal с тегом «детектив» и выполни запрос из шага 2 в **этом же сеансе**.

```sql
BEGIN;
DELETE FROM game_tags
WHERE games_id = 7 AND tags_id = (SELECT id FROM tags WHERE name = 'детектив');
\i db/04_similar.sql
```

У Polar Signal остался один общий тег — «атмосфера». В исходном каталоге теперь три игры с одним совпадением, поэтому их порядок определяют жанр и название. В браузере изменение пока не видно. Сервер обращается к базе через другое подключение. Отмени изменение и повтори запрос в `psql`.

```sql
ROLLBACK;
\i db/04_similar.sql
```

Polar Signal снова на первом месте с двумя общими тегами. Выйди из `psql` командой `\q`.

## Дополнительные квесты

### ★ Сколько показывать

Добавь в эндпоинт параметр запроса `limit` (по умолчанию 4, вместо `Take(4)` — `Take(limit)`). `limit` меньше 1 или больше 12 — 400 с ошибкой у поля `limit`, как неизвестная сортировка в №15. Проверь `?limit=2` и `?limit=0` в `.http`.

### ★★ Если похожих мало

У Iron Harbor и Crimson Keep похожая только одна игра — блок выглядит пустовато. Если по тегам нашлось меньше 4, добери играми **того же жанра** (по алфавиту, без исходной и без уже найденных). На карточке такой игры вместо «Общее: …» — «Тот же жанр». Подумай, что в этом случае вернуть в `commonTags`, чтобы фронтенд понял, какую подпись ставить.

### ★★★ Не советуй купленное

Зачем советовать Nova игру, которая уже в её библиотеке? Добавь параметр `playerId`: если он передан, купленные игроком игры в похожие не попадают. Подсказка: «нет строки заказа этого игрока с этой игрой» — `!db.OrderLines.Any(…)` внутри `Where`. Фронтенд передаёт текущего игрока и перерисовывает блок, когда игрока сменили (`playerchange`). Проверь: Nova покупает Polar Signal — у Hollow Bell для неё остаются Lantern Valley и Mossbound, а для BearPaw Polar Signal на месте.

## Вопросы к защите

1. Зачем в шаге 2.1 таблице `game_tags` два псевдонима? Что такое соединение таблицы с собой?
2. Почему без `theirs.games_id <> mine.games_id` первой в списке будет сама игра?
3. Что делает `STRING_AGG`? Что в LINQ сыграло его роль?
4. Покажи в консоли сервера, во что превратились `Where(… Count > 0)` и `OrderByDescending(… Count)`.
5. Зачем загружать карточки в словарь, а потом раскладывать по `matches`? Почему нельзя просто отсортировать словарь?
6. Что такое проблема N+1? Как увидеть её в логах (опыт 3)?
7. Почему у Mossbound Orbital Echo стоит выше Hollow Bell, хотя общих тегов у них поровну?
8. Как кнопка «В корзину» на похожей карточке работает, если в `similar.ts` нет ни одного обработчика клика?
9. В опыте 4 рекомендации изменились без изменения кода. Почему это хорошо?

## Если не получилось

- **В SQL неизвестен столбец `games_id`.** Сверь имя базы и вывод `\d game_tags`. Для этой работы нужны таблицы EF Core из №18.
- **Hollow Bell советует саму себя.** Проверь исключение исходного номера и в `JOIN`, и в `Where`.
- **Порядок в SQL правильный, а в API отличается.** Проверь цепочку `OrderByDescending` и `ThenBy`, затем убедись, что итоговый список собирается перебором `matches`.
- **В Network есть игры, а блок скрыт.** Проверь имена `#similar` и `#similar-games` и присваивание `section.hidden` после загрузки.

## Сдача

Покажи одну рекомендацию и объясни, из каких строк `game_tags` она получилась. Верни изменения из опытов. Останови обе команды `watch` через Ctrl+C. В первом терминале выполни `unset PGPASSWORD`. Команды ниже вводи во втором терминале из корня репозитория. Если сборка завершилась с ошибкой, исправь её до коммита.

```bash
npm run build
git add db/04_similar.sql server src js game.html css/styles.css
git status
git commit -m "Add similar games by shared tags to game page"
git push
```

В №24 будем искать ошибки в отдельной учебной копии. Сохрани рабочую версию PixelPort — к ней вернёмся в №25.

## Шпаргалка

| Конструкция | Что делает |
| --- | --- |
| `FROM t AS a JOIN t AS b ON …` | Соединить таблицу саму с собой |
| `STRING_AGG(name, ', ' ORDER BY name)` | Склеить значения группы в строку |
| `Include(game => game.Tags)` | Загрузить связанные записи вместе с основной |
| `list.Where(x => ids.Contains(x.Id))` | `WHERE id = ANY (…)` |
| `new { other.Id, … }` | Анонимный объект — тип без имени, только через `var` |
| `OrderByDescending(…).ThenByDescending(…).ThenBy(…)` | Сортировка по нескольким ключам |
| `ToDictionaryAsync(card => card.Id)` | Результат запроса — словарь по ключу |
| `parent.insertBefore(новый, существующий)` | Вставить элемент перед другим |
| N+1 | Запрос в цикле: 1 + N походов в базу вместо одного-двух |
