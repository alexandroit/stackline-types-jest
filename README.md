# @stackline/types-jest

> TypeScript definitions for jest.

[![npm version](https://img.shields.io/npm/v/@stackline/types-jest.svg?style=flat-square)](https://www.npmjs.com/package/@stackline/types-jest)
[![license](https://img.shields.io/npm/l/@stackline/types-jest.svg?style=flat-square)](https://github.com/alexandroit/stackline-types-jest)
[![GitHub repository](https://img.shields.io/badge/GitHub-repository-181717?style=flat-square&logo=github)](https://github.com/alexandroit/stackline-types-jest)
[![Docs](https://img.shields.io/badge/docs-alexandro.net-0f766e?style=flat-square)](https://alexandro.net/docs/vanilla/types-jest/)
[![Reddit community](https://img.shields.io/badge/community-r%2FStackline-ff4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/Stackline/)

**[Documentation](https://alexandro.net/docs/vanilla/types-jest/)** | **[npm](https://www.npmjs.com/package/@stackline/types-jest)** | **[Issues](https://github.com/alexandroit/stackline-types-jest/issues)** | **[Repository](https://github.com/alexandroit/stackline-types-jest)**

**Current package version:** `1.0.3`

---

## What's new in 1.0.3

Security maintenance release. The published runtime code and public API are unchanged.

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## Why this package?

`@stackline/types-jest` is the Stackline-maintained distribution of `@types/jest@30.0.0`. It is an independent continuation of [@types/jest](https://github.com/DefinitelyTyped/DefinitelyTyped); original authors and licenses remain credited below.

## Compatibility

| Item | Value |
| :--- | :--- |
| Package | `@stackline/types-jest@1.0.3` |
| API target | `@types/jest@30.0.0` |
| Supported Node.js | `See supported framework requirements` |
| License | `MIT` |
| Types | `index.d.ts` |
| Runtime dependencies | `expect, pretty-format` |

## Installation

```bash
npm install --save-dev @stackline/types-jest
```

Preserve existing imports and plugin resolution with an npm alias:

```bash
npm install --save-dev @types/jest@npm:@stackline/types-jest
```

Use the original `@types/*` alias for automatic TypeScript type discovery and existing `compilerOptions.types` settings. A scoped-only installation does not automatically expose the original type-package name.

## Usage and API reference

### Installation
> `npm install --save @stackline/types-jest`

### Summary
This package contains type definitions for jest (https://jestjs.io/).

### Details
Files were exported from https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/jest.

### Additional Details
 * Last updated: Mon, 16 Jun 2025 07:35:37 GMT
 * Dependencies: [expect](https://npmjs.com/package/expect), [pretty-format](https://npmjs.com/package/pretty-format)

### Credits
These definitions were written by [Asana (https://asana.com)
//                 Ivo Stratev](https://github.com/NoHomey), [jwbay](https://github.com/jwbay), [Alexey Svetliakov](https://github.com/asvetliakov), [Alex Jover Morales](https://github.com/alexjoverm), [Allan Lukwago](https://github.com/epicallan), [Ika](https://github.com/ikatyang), [Waseem Dahman](https://github.com/wsmd), [Jamie Mason](https://github.com/JamieMason), [Douglas Duteil](https://github.com/douglasduteil), [Ahn](https://github.com/ahnpnl), [Jeff Lau](https://github.com/UselessPickles), [Andrew Makarov](https://github.com/r3nya), [Martin Hochel](https://github.com/hotell), [Sebastian Sebald](https://github.com/sebald), [Andy](https://github.com/andys8), [Antoine Brault](https://github.com/antoinebrault), [Gregor Stamać](https://github.com/gstamac), [ExE Boss](https://github.com/ExE-Boss), [Alex Bolenok](https://github.com/quassnoi), [Mario Beltrán Alarcón](https://github.com/Belco90), [Tony Hallett](https://github.com/tonyhallett), [Jason Yu](https://github.com/ycmjason), [Pawel Fajfer](https://github.com/pawfa), [Alexandre Germain](https://github.com/gerkindev), and [Adam Jones](https://github.com/domdomegg).

## Credits and original authors

- Original project: [@types/jest](https://github.com/DefinitelyTyped/DefinitelyTyped).
- Asana.
- jwbay.
- Alexey Svetliakov.
- Alex Jover Morales.
- Allan Lukwago.
- Ika.
- Waseem Dahman.
- Jamie Mason.
- Douglas Duteil.
- Ahn.
- Jeff Lau.
- Andrew Makarov.
- Martin Hochel.
- Sebastian Sebald.
- Andy.
- Antoine Brault.
- Gregor Stamać.
- ExE Boss.
- Alex Bolenok.
- Mario Beltrán Alarcón.
- Tony Hallett.
- Jason Yu.
- Pawel Fajfer.
- Alexandre Germain.
- Adam Jones.
- Stackline maintenance: [Alexandro Paixao Marques](https://www.linkedin.com/in/aleinfo/) and [Stackline contributors](https://github.com/alexandroit).

Original copyright, license notices and contributor acknowledgements remain part of this distribution. Stackline maintenance does not replace authorship of the original work.

## License

`MIT`. See the license and notice files in the [repository](https://github.com/alexandroit/stackline-types-jest).

## Community and Links

- [Stackline website](https://alexandro.net/)
- [GitHub projects](https://github.com/alexandroit)
- [npm packages](https://www.npmjs.com/~alex360qc)
- [Reddit community — r/Stackline](https://www.reddit.com/r/Stackline/)
- [Maintainer LinkedIn](https://www.linkedin.com/in/aleinfo/)

Use this repository's issue tracker for reproducible bugs and feature requests. Join r/Stackline for examples, usage questions and release discussions.
