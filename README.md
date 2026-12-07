# Maven

Internal TypeScript workspace. This is not a supported public library.

The workspace contains `maven-core` in `packages/core`: an experimental
collection of helpers extracted from internal UI work (provider routing, SSE line
parsing, web search clients, a fetch-backed data store, a session stage machine,
and small string/class-name utilities), plus shared lint and tsconfig presets.

## Status

`maven-core@0.1.1` was published to npm once on 2026-07-29. An audit on
2026-12-06 found no dependency or import of `maven-core` in any other
`F:\dev\repos` repository; only edutrack READMEs link to this repository.
Treat the package as unstable and unmaintained: APIs may change without notice,
and the package may stop working with newer Node versions. The published npm
artifact is kept for reference, not as a support commitment.

- There is no release path: no git tags, no `.changeset` configuration, and
  no publish scripts. `packages/core` is marked `private` so a new version
  cannot be published accidentally.
- No compatibility, security-response, or maintenance commitments are made.

## Package map

<img src="docs/package-map.svg" width="100%" alt="maven-core package map: one barrel and six subpath exports, shared workspace tooling, and a status panel listing no tags, no changesets, and no downstream consumers">

The six subpath exports and the absent release path, drawn from the current
source and `packages/core/package.json`.

## Layout

- `packages/core` — `maven-core`: `client`, `streaming`, `web-search`,
  `data-store`, and `session` subpath exports, plus utility functions.
- `tooling/eslint` and `tooling/tsconfig` — shared workspace configuration.
- `pnpm-workspace.yaml` and `turbo.json` — workspace and task graph.

## Requirements

Node.js 18 or newer (global `fetch`) and pnpm 11.3.0 (the `packageManager`
field). CI uses Node.js 22. `web-search` reads `process.env.BRAVE_API_KEY` and
is Node-only; the other modules do not require credentials.

## Install, build, test

These commands apply to this workspace only. Installing `maven-core` from npm
is not supported.

```bash
pnpm install --frozen-lockfile
pnpm build      # tsup: ESM and .d.ts into packages/core/dist
pnpm test       # vitest run
pnpm typecheck  # tsc --noEmit
pnpm lint       # eslint src
```

## Usage

The examples below reflect the current source. They are not a stable API
contract. Subpath exports are `maven-core`, `maven-core/client`,
`maven-core/streaming`, `maven-core/web-search`, `maven-core/data-store`, and
`maven-core/session`.

### Provider routing

```ts
import { pickProvider, buildChatUrl } from 'maven-core';

const provider = pickProvider(process.env); // 'anthropic' | 'deepseek' | null
if (provider === 'deepseek') {
  const url = buildChatUrl(provider, process.env);
}
```

`pickProvider` throws when `AI_PROVIDER` is set explicitly and the matching key
is missing. `buildChatUrl` supports DeepSeek only; Anthropic throws because it
is expected to be used through its SDK.

### Streaming

```ts
import { parseSourcesLine, stripDoneMarker } from 'maven-core/streaming';

const sources = parseSourcesLine('{"type":"sources","data":[{"title":"t","url":"u","snippet":"s"}]}');
const clean = stripDoneMarker('some text[DONE]');
```

`parseSourcesLine` returns `null` for malformed input or lines that are not a
sources event. It keeps only entries whose `title`, `url`, and `snippet` are
all strings. `stripDoneMarker` removes a trailing `[DONE]` and nothing else.

### Web search

```ts
import { searchWeb } from 'maven-core/web-search';

const results = await searchWeb({
  query: 'typescript monorepo',
  maxResults: 5,
  provider: 'duckduckgo', // 'brave' requires BRAVE_API_KEY in process.env
});
```

The function uses the DuckDuckGo HTML endpoint by default and returns `[]` on
network or parsing failures rather than throwing. The Brave path only activates
when `provider: 'brave'` and `BRAVE_API_KEY` are both present.

### Data store

```ts
import { createDataStore } from 'maven-core/data-store';

interface Item { id: string; name: string }

const store = createDataStore<Item>({ endpoint: 'https://example.com/items' });
const ok = await store.load(); // boolean; concurrent loads share one request
const all = store.getAll();
const one = store.findById('abc');
```

`load()` accepts `{ data: T[] }` or a bare array. Errors are retained in
`hasError()` and `getError()`; `getAll()` returns a copy.

### Session

```ts
import { createSessionMachine } from 'maven-core/session';

const machine = createSessionMachine({
  dimensions: [
    { key: 'topic', label: 'Topic', question: 'What is the topic?' },
  ],
  collectThreshold: 1,
});

machine.setValue('topic', 'astronomy');
console.log(machine.getStage()); // 'ready'
```

### Utilities

```ts
import { cn, escapeHtml, safeMarkdown } from 'maven-core';

const className = cn('base', 'override'); // clsx + tailwind-merge
const safe = safeMarkdown('**hello** & <world>');
```

`safeMarkdown` escapes HTML first, then converts `**bold**` and newlines.

## License

MIT — see [LICENSE](./LICENSE).
