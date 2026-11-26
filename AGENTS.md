# AGENTS.md

Minecraft vanilla ID data repo. `data/be_*.json` and `data/je_*.json` hold localized IDs for blocks/items/mobs/etc.; published to npm as `@ojaang/be-vanilla-iddata` and `@ojaang/je-vanilla-iddata`.

## Data format

```json
{ "<category>": { "<id>": { "ko": "...", "ja": "...", "zh": "...", "en": "..." } } }
```

Categories: `item`, `effect`, `enchant`, `lootTable`, `sound`, `gamerule`, `entity`, `block`, `biome`, `entityFamily`, `entitySlot`, `structure`, `fog`, `recipe`, `particle`. BE language key order is `ko, ja, zh, en`; JE is `en, ja, ko, zh` (order is cosmetic). Data is written with `ensure_ascii=False, indent=2`.

## Upstream / update workflow

The real upstream is the Chinese Minecraft Wiki version records:

- BE: `https://zh.minecraft.wiki/w/基岩版版本记录?action=raw`
- JE: `https://zh.minecraft.wiki/w/Java版版本记录?action=raw`
- Per-version changelogs: the individual version page (e.g. `基岩版26.30?action=raw`); preview pages live on `minecraft.wiki`.

The API at `https://a.p.z.ruanhor.dpdns.org/` serves **this repo's** data — it is a downstream consumer, not a source. Never use its version list to detect upstream updates.

Rules:

1. **Only add a version if it added new content** (new block/item/entity/effect/biome/particle/gamerule/etc. IDs). Hotfixes, bugfixes, drop-rule changes, texture/UI fixes and security-only releases get no data file and no `index.json` entry.
2. Version names in this repo carry a `1.` prefix even though the wiki writes `26.30` → `1.26.30`, `26.70.24` → `1.26.70.24`. Preview/beta versions are named the same way (`1.26.70.24`).
3. For a content version, start from the nearest previous data file (the repo copies the baseline for unchanged releases) and add only the new IDs. Translations for newly added IDs are best-effort from the changelog — review them before publishing.
4. Insert the new version into `data/index.json` at the top of the matching platform list (newest first). Keep `index.json` pretty-printed, one version per line.
5. Use parallel research agents to audit changelog batches when many versions are missing; have them report CONTENT vs BUGFIX plus the exact new identifiers.

## Entry points / publishing

- `index.js`, `index.d.ts` and `package.json` point at the **currently published** version only.
- `node scripts/push.js <version> <be|je>` rewrites those three files and rewrites `package.json` name/version/files. The npm script `pnpm push` also runs `pnpm publish` — do not run it unless explicitly asked. `pnpm push <v> <platform>` mangles `"$@"` arg forwarding, so run the two steps manually instead.
- **npm versions must be strict semver** (exactly three numeric components). Data files use a `1.` prefix (`be_1.26.70.24.json`), but a four-part version like `1.26.70.24` is rejected by `pnpm publish` (`EBADSEMVER`). Publish it as `26.70.24` instead: run `push.js` with the data version, then overwrite `package.json` `version` with the prefix-free form before publishing. Two-component labels like `26.4-pre.1` also fail — expand to `26.4.0-pre.1`.
- Publish multiple versions in **ascending order** (e.g. `26.70.20` → `26.70.24`) so `latest` never moves backwards. `push.js` leaves the tree dirty, so `pnpm publish --tag latest --no-git-checks` is needed; verify only the three entry-point files changed. Registry metadata can take a couple of minutes to propagate — re-check with `npm view <pkg> version --prefer-online` before declaring failure.
- Historical commit pattern: `data: add ...` for data files + `index.json`, then `chore: publish ...` for the entry points. Plain syncs only need the data commit. Push with `git push origin main`.
