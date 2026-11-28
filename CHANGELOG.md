# Release Notes
All notable changes to this package will be documented in this file.

## 0.9.1
- Corrected the MIT license copyright holder and year

## 0.9.0
- Added `normalizeQueryDate` for loose query/form inputs (sentinels, unix s/ms, Jalali vs Gregorian auto-detect by year band; default year band `1…1899`, overridable via `jalaliYearMin` / `jalaliYearMax`)
- `fromPersian` also converts Arabic-Indic digits (`٠-٩`) via new `arabicNumbers`
- `parseJalali` accepts `.` as a date separator

## 0.8.0
- Instant-preserving IANA timezone support via `Intl` (`getTimezone` / `setTimezone`, `create(..., { timezone })`)
- Wall-clock Jalali/Gregorian display and `format` / `toISODate` use the active zone (no `navigator`)
- Aliases: `default` / `local` / `system` -> host IANA; `utc` / `gmt` -> `UTC`; invalid zones throw

## 0.7.0
- Added `parseJalali`, `fromPersian`, `toISODate`, and `format(..., { calendar, persianDigits })`
- Fixed default import interop and `setFullYear` with Farvardin (`month = 0`)
- Updated README, package metadata, and TypeScript 6+ tsconfig

## 0.6.2
- Added Persian numerals option to `format` function (third parameter)
- Added comprehensive **README** with documentation and examples

## 0.6.1
- Fixed `format` token replacement conflict bug

## 0.6.0
- Added Gregorian calendar support to `format` function via optional second parameter
- Added JSDoc comments to all functions including parameters and return types
- Updated package dependencies

## 0.5.1
- Created `setTime`, `setMilliseconds`, `setSeconds`, `setMinutes`, `setHours` functions
- Upgraded to **typescript** 5.9.2

## 0.5.0
- Created **start** and **end** functions

## 0.4.8
- Created `normalizeTimezone` function

## 0.4.7
- Added `string` type for **create** function

## 0.4.6
- Added `options` for **create** function

## 0.4.5
- Created `create` function

## 0.4.4
- Created `compare` function
- Created `getTimezone` and `setTimezone` functions

## 0.4.3
- Created `clone` function

## 0.4.2
- Created `getMeridiem` function
- Created `getDayOfYear` function

## 0.4.1
- Changed return of add functions

## 0.4.0
- Added more options to `format` function
- Created `addDays` function
- Created `addMonths` and `addYears` function

## 0.3.1
- Created `format` function for custom date string

## 0.3.0
- Overriding `setMonth` function
- Overriding `setFullYear` function
- Changed `am` and `pm` string

## 0.2.0
- Overriding basic functions of date class

## 0.1.0
- Initial commit
