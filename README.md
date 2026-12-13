[![Test](https://github.com/wasm-fmt/yamlfmt/actions/workflows/test.yml/badge.svg)](https://github.com/wasm-fmt/yamlfmt/actions/workflows/test.yml)

# YAML formatter for WebAssembly

Format YAML with `pretty_yaml`.
Use the JavaScript API or [load the component](#component-hosts) in a host such as Wasmtime.

## Install

[![npm](https://img.shields.io/npm/v/@wasm-fmt/yamlfmt?color=cb171e)](https://www.npmjs.com/package/@wasm-fmt/yamlfmt)

```bash
npm install @wasm-fmt/yamlfmt
```

[![jsr.io](https://jsr.io/badges/@fmt/yamlfmt?color=cb171e)](https://jsr.io/@fmt/yamlfmt)

```bash
npx jsr add @fmt/yamlfmt
```

## Usage

### Node.js, Deno and Bun

```javascript
import { format } from "@wasm-fmt/yamlfmt";

const input = `- a
- b
`;

const formatted = format(input);
console.log(formatted);
```

### Web

Call `init()` once before formatting. It fetches `yamlfmt_bg.wasm` relative to the web module.

```javascript
import init, { format } from "@wasm-fmt/yamlfmt/web";

await init();

const input = `- a
- b
`;

const formatted = format(input);
console.log(formatted);
```

### Vite

```javascript
import init, { format } from "@wasm-fmt/yamlfmt/vite";

await init();
console.log(format("answer:   42\n"));
```

## npm entry points

- `.` selects `./node` for Node.js and Bun, `./bundler` for Deno and Webpack, and `./esm` by default.
- `./node` loads the core from disk on import.
- `./esm` and `./bundler` require support for Wasm source phase imports (`import source`).
- `./web` and `./vite` expose `init()` and `initSync(bytesOrModule)`.
- `./factory` exports `createFormatter(bytesOrModule)` to create an independent instance from the core Wasm.
- `./wasm` resolves to `yamlfmt_bg.wasm`, the core used by the JavaScript bindings.
- `./component` resolves to `yamlfmt.component.wasm` for Component Model hosts.

JSR exposes `@fmt/yamlfmt` and its `/node`, `/esm`, `/bundler`, `/web` and `/factory` subpaths.

## Component hosts

Choose a [GitHub release](https://github.com/wasm-fmt/yamlfmt/releases) that includes `yamlfmt.component.wasm`
or extract `package/yamlfmt.component.wasm` from the npm tarball.
Load this file directly in Wasmtime. It embeds `yamlfmt_bg.wasm` and runs without Node.js.

The component implements the [Bridge `plugin` world](https://github.com/wasm-fmt/bridge/blob/v0.2.1/wit/bridge.wit)
from `wasm-fmt:bridge@0.2.0` and requires no host imports.

Call `formatter.format` with `ranges` set to `none` for a whole file. Set `config` to `none` for defaults
or encode a JSON object such as `{"indent_width":2}` as UTF-8 bytes for the `inline` variant.

## Build from source

Install Rust with rustup, Node.js (see `.node-version`) and [just](https://just.systems/).
Run these commands from the repository root to build both Wasm files and the JS bindings in `pkg/`.

```sh
npm install --ignore-scripts --no-package-lock
version=$(node -p 'require("./package.json").devDependencies["@wasm-fmt/bindgen"]')
cargo install wasm-fmt-component --locked --version "$version"
just build
just test-node
```

## Credits

[pretty_yaml](https://github.com/g-plane/pretty_yaml) provides the YAML formatter.
