[![Monthly Downloads](https://img.shields.io/npm/dm/countries-list.svg)](https://www.npmjs.com/package/countries-list)
[![NPM](https://img.shields.io/npm/v/countries-list.svg "NPM package version")](https://www.npmjs.com/package/countries-list)
[![Packagist](https://img.shields.io/packagist/v/annexare/countries-list.svg "Packagist version")](https://packagist.org/packages/annexare/countries-list)
[![Travis CI](https://travis-ci.org/annexare/Countries.svg "Travis CI")](https://travis-ci.org/annexare/Countries)
[![Twitter](https://img.shields.io/twitter/follow/annexare.svg?label=follow+@annexare)](https://twitter.com/annexare)

Continents & countries: **ISO 3166-1 alpha-2** code, name, **ISO 639-1** languages, capital and currency, native name, calling codes.
Lists are available in JSON, CSV and SQL formats.
Also, contains separate JSON files with additional country **Emoji** flags data.

## Breaking changes

Major versions change a lot in the data structures, and placement of the files.
So, if your projects depend on the old structure — use specific versions in your package dependencies.

## Contributing

Everything is generated from files in `./data`, including SQL file.

Everything in `./dist` is generated,
so please make data related changes **ONLY** to files from `./data`
and then run `gulp` default command to commit generated files as well.

## Credits

Prepared by [Annexare Studio](https://annexare.com/) from different public sources.
Feel free to use it as you need in your apps
or send updates into [this](https://github.com/annexare/Countries) public repository.
It's under MIT license.