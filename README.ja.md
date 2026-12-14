# turbowarp-sb3-source-builder

[English](README.md)

`@kubohiroya/turbowarp-sb3-source-builder` は、TurboWarp SB3 application 用の deterministic な source-file map を作ります。

`turbowarp-extension-template` ベースのリポジトリで生成した extension bundle を受け取り、`sb3-toolchain` が使う `project.source.json` / `embedded-extensions.json` / `sb3-source.json` の source layout に配置するためのパッケージです。

## 役割

- 最小 Scratch project source object を作る。
- embedded extension descriptor を作る。
- `Buffer` value を持つ deterministic な source-file map を作る。
- embedded extension file は `archiveEntries` に入れない。`sb3-toolchain` は `embeddedExtensions` から読み、`project.json` のdata URLとして再構成する。
- app固有のruntime codeやblock behaviorはこのパッケージに入れない。

## 例

```ts
import {createTurboWarpSb3AppSourceFiles} from '@kubohiroya/turbowarp-sb3-source-builder';

const files = createTurboWarpSb3AppSourceFiles({
  agent: 'example-app',
  extension: {
    id: 'example3d',
    path: 'extensions/example3d.js',
    source: 'Scratch.extensions.register(...);'
  }
});
```

## オプション

`createTurboWarpSb3AppSourceFiles(options)` が受け取るオプションです。不正な値は `TypeError` になります。

| オプション | 必須 | 説明 |
| --- | --- | --- |
| `agent` | はい | `project.source.json` の `meta.agent` に書く空でない文字列。 |
| `extension.id` | はい | 拡張 ID。ASCII の識別子（`/^[A-Za-z][A-Za-z0-9_]*$/`）。`extensionURLs`（`embedded-extension:<path>`）のキーになります。 |
| `extension.path` | はい | 返る map の中での拡張ファイルの相対 POSIX パス（先頭 `/`、`\`、空・`.`・`..` の区間は不可）。 |
| `extension.source` | はい | 拡張のコード。`string`・`Buffer`・`Uint8Array`。 |
| `extension.mediaType` | いいえ | `embedded-extensions.json` に記録する media type。既定は `text/javascript`。 |
| `extension.parameters` | いいえ | `embedded-extensions.json` に記録する文字列配列。既定は `[]`。 |
| `extension.encoding` | いいえ | 指定できるのは `'base64'` のみ（既定）。 |
| `stageBackdrop.svg` | いいえ | 背景の SVG（`string`・`Buffer`・`Uint8Array`）。既定は暗色の 480x360 の無地。 |
| `stageBackdrop.name` | いいえ | 背景コスチュームの名前。既定は `Title`。 |

返る `Map<string, Buffer>` には `project.source.json`、`embedded-extensions.json`、`sb3-source.json`、`assets/<md5>.svg`（背景。内容の MD5 が名前）、`extension.path` の拡張ファイルが入ります。

## 開発

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run check
```
