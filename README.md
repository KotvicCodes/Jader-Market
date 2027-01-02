# Jader-Market

A prediction market for a small closed community, inspired by Polymarket. People trade YES and NO shares in questions about their own group, and one administrator creates the markets and decides the results.

There is no blockchain, wallet or payment gateway. Credits live in a private internal ledger, and any real payment is settled offline.

![Jader-Market demo market with a sample price chart and a practice trade form](docs/screenshot.png)

**Status:** a prototype in development. Accounts, trading, payouts and administration work and are tested with fictional credits. [What is missing before real use](docs/READINESS.md) is written down.

## Try the demo

It needs no database and no account. Use Node.js 22.24.0:

```sh
git clone https://github.com/KotvicCodes/Jader-Market.git
cd Jader-Market
npx npm@11.21.3 ci
npm run dev
```

Open <http://localhost:3000/demo>. There are four made-up markets, and each gives you 1,000 practice credits. `npm run dev` also answers other devices on your network. To keep it on your computer, run `npm run dev -- --hostname 127.0.0.1`.

## How a market works

One YES share and one NO share are together always worth one credit:

1. Lock one credit and you get one YES and one NO share. Sell the one you do not believe in.
2. Others buy and sell with limit orders. A YES share at 0.62 means the market gives it about a 62% chance.
3. The administrator closes the market and records the result. Each winning share pays one credit from the locked ones. If the question turns out invalid, every share pays half.

So every payout is covered from the start, and nobody can sell shares they do not own.

## What is interesting inside

- **The database checks the accounting.** Each credit movement is a pair of ledger entries, and [PostgreSQL triggers](drizzle/0001_powerful_warpath.sql) reject a pair that does not add up to zero or a balance that does not match its history.
- **No floating point.** One credit is 10,000 whole ticks.
- **A retried trade never spends twice.** The browser saves each trade before it sends it, so retrying after a lost response returns the original result ([browser](src/components/pending-trading.ts), [database](src/db/trading.ts)). Credit adjustments and withdrawal requests are not saved this way, so check the history before you send one again.
- **Orders match by price, then by time.** Partial fills, expiry and cancellation are covered in the [trading rules](docs/TRADING_BACKEND.md).
- **It was measured.** In a local run with 20 accounts, 10 of them active at once, 95% of reads took under 30 ms and 95% of writes under 120 ms, without an unexpected error ([data](docs/acceptance/item8-local-load.json), [method](docs/PILOT_ACCEPTANCE.md)).

Built with TypeScript, Next.js, PostgreSQL and Drizzle.

## Run the whole thing

Accounts and real trading need PostgreSQL, here through Docker Compose:

```sh
cp .env.example .env
chmod 600 .env
docker compose up -d --wait db
npm run db:migrate
npm run db:seed
npm run admin:create
npm run dev
```

`admin:create` asks for the administrator's name and password. Then follow [Accounts and credits](docs/README.md#accounts-and-credits) to add people and [Create and manage a market](docs/README.md#create-and-manage-a-market) to open the first one. Run `npm run worker` too, because it expires orders and pays out results.

## Check it

```sh
npm run verify   # types, lint, unit tests and build
```

Tests against a database, in a browser and under load are described in [Verification](docs/README.md#verification). CI runs them on every pull request.

## Documentation

| Read | For |
| --- | --- |
| [Guide](docs/README.md) | Setup, accounts, markets, trading and reconciliation |
| [Trading rules and API](docs/TRADING_BACKEND.md) | How orders match and markets pay out |
| [Implementation plan](docs/IMPLEMENTATION_PLAN.md) | Scope, data model and security requirements |
| [Deployment](docs/PRODUCTION_DEPLOYMENT.md) and [backups](docs/BACKUP_RECOVERY.md) | Running it on a server |
| [Readiness](docs/READINESS.md) | What is still open |

## License

[MIT](LICENSE)
