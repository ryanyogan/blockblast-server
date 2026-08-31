# Blast leaderboard server ⚡

The backend for [Blast](https://github.com/ryanyogan/omarchy-blockblast), the Block Blast game for Omarchy. One Cloudflare Worker, one D1 database, and the smallest possible idea of an account: a gamer tag plus a random token, stored only as a hash. No email, no logging, no analytics.

The reference instance runs at [blockblast.yogan.dev](https://blockblast.yogan.dev), which is also the public scoreboard page.

## API

| Route | |
|---|---|
| `GET /` | scoreboard page |
| `POST /v1/players` `{tag}` | claim a tag, returns a token |
| `POST /v1/players/verify` `{token}` | your stats |
| `DELETE /v1/players` `{token}` | leave, taking your scores with you |
| `GET /v1/players/:tag` | profile |
| `POST /v1/scores` `{token, score, lines, maxCombo, moves, durationS}` | post a finished run |
| `GET /v1/leaderboard?period=all\|week\|day&limit=25` | the board |

Scores pass a plausibility bound (a move places at most 9 blocks; combos cannot exceed moves), tags are 2-16 chars of `[A-Za-z0-9_-]`, unique case-insensitively.

## Run it yourself

```bash
npm install
npx wrangler login
./deploy.sh          # creates the D1 database, migrates, deploys
```

Then point the plugin at your instance from inside the game: `:api https://your-worker-url`.

Local development:

```bash
npm run db:local && npm run dev    # http://localhost:8787
npm test                           # 18 end-to-end API tests against it
npm run typecheck
```

## License

MIT
