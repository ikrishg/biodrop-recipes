<div align="center">
  <img height="100px" width="100px" src="https://raw.githubusercontent.com/EddieHubCommunity/LinkFree/main/public/logo512.png" alt="LinkFree logo" />
  <br />
  <h1>biodrop-recipes</h1>
  <p>Validate LinkFree/BioDrop profile and event JSON files against their schemas.</p>
</div>

> **Status: archived.** The code still builds and validates, but it is not published and the services it was written for are gone. LinkFree was renamed BioDrop and then shut down, and upstream [EddieHubCommunity/BioDrop](https://github.com/EddieHubCommunity/BioDrop) is archived. The npm package `linkfree-recipes` was unpublished on 2024-02-08, so `npm install linkfree-recipes` no longer works. Nothing here is maintained.

## What it is

A small TypeScript library that wraps [Ajv](https://ajv.js.org) with JSON schemas copied from LinkFree (`src/data/`): `profile`, `event` and `testimonial`. For each there are three functions:

| Function | Input | Returns |
| --- | --- | --- |
| `validateProfileData(data)` | a parsed object | `[valid, errors]` |
| `validateProfileOne(path)` | one JSON file path | `[valid, errors]` |
| `validateProfileMany(paths)` | list of paths | `{ allValid, files: [{ path, valid, errors }] }` |

`validateEvent*` and `validateTestimonial*` have the same three functions. **The testimonial ones are wrong:** `src/data/testimonial.json` has always been a copy of the event schema, so they check event fields such as `date` and `url`.

## What it depended on that is gone

- The `linkfree-recipes` package on npm (unpublished).
- LinkFree/BioDrop itself, whose schemas this copies. The schemas are a snapshot and will not change.

## Use it from source

The package is marked `private`, so it cannot be published by accident.

```bash
git clone https://github.com/ikrishg/biodrop-recipes.git
cd biodrop-recipes
npm install
npm run build
```

```js
const recipes = require('./dist')

async function main () {
  const [valid, errors] = await recipes.validateProfileData({ name: 'Ada' })
  console.log(valid, errors)
}

main()
```

I checked that a build from a clean install works and that an incomplete profile is rejected with Ajv errors. There are no automated tests.

## License

MIT. See [LICENSE](LICENSE).
