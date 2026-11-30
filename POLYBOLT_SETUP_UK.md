# Harkoo TWAP60 — Polymarket only

## Що змінено
- Поточна ціна береться лише з автентифікованого Polymarket PolyBolt `price.crypto.twap` з `provider=chainlink` і вікном 60 секунд.
- Старий `ws-live-data.polymarket.com` та legacy RTDS-теми прибрані.
- Spot/Binance/Coinbase не використовуються як запасна ціна. Coinbase reference filter за замовчуванням вимкнений (`REF_FEED=false`).
- Open береться тільки з Polymarket Gamma / Polymarket crypto-price API. Очікування — до 30 секунд; якщо Polymarket не повернув open, бот залишає `—` і не генерує сигнал для цього вікна.
- Close та результати угод/калібрування беруться тільки з Polymarket. Якщо офіційний close не повернувся, результат залишається невизначеним — локальний TWAP не підставляється.
- У коді немає секретів.

## Обов'язкові змінні Render → Environment
PolyBolt вимагає автентифікацію. Без цих значень стрім не запуститься, ціни будуть `—`, це навмисна fail-closed поведінка.

| Variable | Що додати |
|---|---|
| `POLYMARKET_API_KEY` | CLOB API key |
| `POLYMARKET_API_SECRET` | CLOB API secret |
| `POLYMARKET_API_PASSPHRASE` | CLOB API passphrase |
| `CHAINLINK_API_KEY` | API key Chainlink для Chainlink provider |
| `REF_FEED` | `false` (необов'язково; за замовчуванням false) |

Сумісні альтернативні назви для двох останніх CLOB полів: `POLYMARKET_SECRET` та `POLYMARKET_PASSPHRASE`.

**Не вставляй приватний ключ гаманця замість CLOB API key/secret/passphrase. Не надсилай секрети в чат і не записуй їх у файли ZIP.** Створи/отримай CLOB API credentials у своєму Polymarket акаунті, а Chainlink API key — у Chainlink. Якщо не маєш цих ключів, не вмикай live trading.

## Після деплою
1. Додай змінні у Render → Environment.
2. Зроби Manual Deploy → Deploy latest commit / перезапусти сервіс.
3. У Logs шукай `POLYBOLT subscribed to Chainlink TWAP60` та `POLYBOLT first Chainlink TWAP60 BTCUSDT=...`.
4. У `/health` перевір `rtds.connected=true`, `rtds.authenticated=true`, `missing_credentials=[]`, а також `tick_age_sec`.
5. Якщо бачиш `PolyBolt authentication rejected`, перевір саме CLOB API credentials та Chainlink API key. Якщо `did not confirm authentication`, сервер не підтвердив auth; бот не переходить на інше джерело.

## Важливо
Код перевірений на синтаксис Python і базовий розбір повідомлень. У цьому середовищі немає доступу до твоїх Render credentials, тому реальне PolyBolt auth / live-з'єднання неможливо підтвердити заздалегідь. Спершу перевір у Paper Mode. Не вмикай реальні угоди, доки в Logs не побачиш свіжі TWAP60 для потрібних монет.
