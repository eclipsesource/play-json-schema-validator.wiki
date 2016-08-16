#ChangeLog

## v0.8.2
* Add issues test-suite of [ajv](https://github.com/epoberezkin/ajv) and implemented necessary fixes
* Improvements for Reads/Writes, e.g. now respect `description` fields
* Add `resolutionScope` property to error format if resolution scope has been altered during validation
* Fixed issue [#65](https://github.com/eclipsesource/play-json-schema-validator/issues/65)

## v0.8.1
* Minor fix involving custom references

## v0.8.0
* Support for custom references
* Fixed issue [#54](https://github.com/eclipsesource/play-json-schema-validator/issues/40)

## v0.7.0
* Removed Unified validation library dependency
* Play 2.5 compatibility
* BigNum support for type 'integer'

## v0.6.5
* Fixed error where valid arrays were returned with each element duplicated ([#40](https://github.com/eclipsesource/play-json-schema-validator/issues/40))
* Improved error reporting if custom `Reads` fail during validation ([#39](https://github.com/eclipsesource/play-json-schema-validator/issues/39))
* Fixed composed error paths within `errors` property 

## v0.6.4
* Update to Scalaz 7.2
* Fixed incorrect length computation of unicode string ([#34](https://github.com/eclipsesource/play-json-schema-validator/issues/34))

## v0.6.3
* Removed obsolete dependencies
* Enabled cross-version build for Scala 2.10
* Fixed error message in case format validation failed

## v0.6.2
* Support for formats (#24)

## v0.6.1
* Sub-errors contain correct schema path information
* $refs are not resolved eagerly anymore

## v0.6.0

* Fixed [issue 15](https://github.com/eclipsesource/play-json-schema-validator/issues/15), which didn't allow relative refs and the alternation of the resolution scope
* Added simple form of caching for already fetched schemas
* Added `SchemaValidator#validate` signatures which take a URL that points to the schema to be validated with