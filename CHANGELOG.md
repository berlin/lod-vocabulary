# Changelog

## Development

## [0.1.6](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.6)

_(2026-12-03)_

- Add new [Crime Vocabulary](https://berlin.github.io/lod-vocabulary/crimevoc/).
- Adjust custom ontology template to show concept schemes as a separate list and don't list concepts at all (they have been moved to the concept scheme page).
- Add events and event properties to [Berliner Allerlei vocabulary](https://berlin.github.io/lod-vocabulary/blnal/). Events should have their own vocabulary, but for the time being they go into the catch-all `blnal` vocab.

## [0.1.5](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.5)

_(2026-10-06)_

- Update [LOR Units vocabulary](https://berlin.github.io/lod-vocabulary/lorunits/) with [unit:lorRef](https://berlin.github.io/lod-vocabulary/lorunits/lorRef) -> https://github.com/berlin/lod-vocabulary/blob/main/data/lorunits/CHANGELOG.md#011

## [0.1.4](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.4)

_(2026-07-01)_

- Update [Berliner Allerlei vocabulary](https://berlin.github.io/lod-vocabulary/blnal/) with [blnal:ImprintPage](https://berlin.github.io/lod-vocabulary/blnal/ImprintPage). -> https://github.com/berlin/lod-vocabulary/blob/main/data/blnal/CHANGELOG.md#004

## [0.1.3](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.3)

_(2026-01-13)_

- Update [Berliner Allerlei vocabulary](https://berlin.github.io/lod-vocabulary/blnal/) with [blnal:egovg](https://berlin.github.io/lod-vocabulary/blnal/egovg). -> https://github.com/berlin/lod-vocabulary/blob/main/data/blnal/CHANGELOG.md#003

## [0.1.2](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.2)

_(2025-11-27)_

- Update [Berliner Allerlei vocabulary](https://berlin.github.io/lod-vocabulary/blnal/) with `blnal:includesPersonalData` and `blnal:personalDataExemption`. -> https://github.com/berlin/lod-vocabulary/blob/main/data/blnal/CHANGELOG.md#002

## [0.1.1](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.1)

_(2025-11-17)_

- Add [LOR Units vocabulary](https://berlin.github.io/lod-vocabulary/lorunits/).
- Add [Berliner Allerlei vocabulary](https://berlin.github.io/lod-vocabulary/blnal/).

## [0.1.0](https://github.com/berlin/lod-vocabulary/releases/tag/0.1.0)

_(2025-11-13)_

- Change site-generation from Jekyll to [Jinja-RDF](https://github.com/berlinonline/jinjardf).
- Add changelog.
- Fixes to roles and labels in [organization vocabulary](data/static/berorgs.ttl).
- Restructure repository: each vocabulary/ontology has its own folder under [data][data], so that we can put things like separate changelogs or stats files for each vocabulary there.
  
## [0.0.1](https://github.com/berlin/lod-vocabulary/releases/tag/0.0.1)

_(2023-09-25)_

- Initial release