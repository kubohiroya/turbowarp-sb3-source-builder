# turbowarp-sb3-source-builder

[日本語](README.ja.md)

`@kubohiroya/turbowarp-sb3-source-builder` builds deterministic source-file maps for TurboWarp SB3 applications.

It is designed to consume extension bundles produced by repositories based on `turbowarp-extension-template` and place them into the `project.source.json` / `embedded-extensions.json` / `sb3-source.json` source layout used by `sb3-toolchain`.

## Scope

- Create minimal Scratch project source objects.
- Create embedded extension descriptors.
- Build deterministic source-file maps with `Buffer` values.
- Keep embedded extension files out of `archiveEntries`; `sb3-toolchain` reads them through `embeddedExtensions` and rebuilds data URLs into `project.json`.
- Keep app-specific runtime code and block behavior outside this package.

## Example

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

## Options

`createTurboWarpSb3AppSourceFiles(options)` accepts the following options. Invalid values throw a `TypeError`.

| Option | Required | Description |
| --- | --- | --- |
| `agent` | yes | Non-empty string written to `meta.agent` of `project.source.json`. |
| `extension.id` | yes | Extension ID. Must be an ASCII identifier (`/^[A-Za-z][A-Za-z0-9_]*$/`). It becomes the key of `extensionURLs` (`embedded-extension:<path>`). |
| `extension.path` | yes | Safe relative POSIX path of the extension file in the returned map (no leading `/`, no `\`, no empty, `.` or `..` segments). |
| `extension.source` | yes | Extension code as `string`, `Buffer` or `Uint8Array`. |
| `extension.mediaType` | no | Media type recorded in `embedded-extensions.json`. Defaults to `text/javascript`. |
| `extension.parameters` | no | String array recorded in `embedded-extensions.json`. Defaults to `[]`. |
| `extension.encoding` | no | Only `'base64'` is accepted (the default). |
| `stageBackdrop.svg` | no | Backdrop SVG as `string`, `Buffer` or `Uint8Array`. Defaults to a plain dark 480x360 rectangle. |
| `stageBackdrop.name` | no | Backdrop costume name. Defaults to `Title`. |

The returned `Map<string, Buffer>` contains `project.source.json`, `embedded-extensions.json`, `sb3-source.json`, `assets/<md5>.svg` (the backdrop, named by the MD5 of its bytes) and the extension file at `extension.path`.

## Development

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run check
```
