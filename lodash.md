
## <sub>v4.0.0</sub>
#### _Jan. 12, 2016_ — [Diff](https://github.com/lodash/lodash/compare/3.10.1...4.0.0) — [Docs](https://github.com/lodash/lodash/blob/4.0.0/doc/README.md)

##### Compatibility Warnings

 * Removed Bower & Component package support in favor of npm

 * Dropped [IE 6-8 support](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support)
  - Use [es5-shim](https://github.com/es-shims/es5-shim), & optionally [es6-shim](https://github.com/es-shims/es6-shim), to enable support

 * Made `_#times`, `_#forEach`, `_#forIn`, `_#forOwn`, & their right-forms implicitly end chain sequences
  ```js
  var wrapped = _([1, 2, 3]);

  // in 3.10.1
  wrapped.forEach(function(n) { console.log(n); });
  // ➜ returns the lodash wrapper without logging until `value` is called
  wrapped.forEach(function(n) { console.log(n); }).value();
  // ➜ logs each value from left to right and returns the array

  // in 4.0.0
  wrapped.forEach(function(n) { console.log(n); });
  // ➜ logs each value from left to right and returns the array
  ```
 * Removed category names from module paths
 ```js
  // in 3.10.1
  var chunk = require('lodash/array/chunk');

  // in 4.0.0
  var chunk = require('lodash/chunk');
  ```
 * Removed `_.pluck` in favor of `_.map` with iteratee shorthand
  ```js
  var objects = [{ 'a': 1 }, { 'a': 2 }];

  // in 3.10.1
  _.pluck(objects, 'a'); // ➜ [1, 2]
  _.map(objects, 'a'); // ➜ [1, 2]

  // in 4.0.0
  _.map(objects, 'a'); // ➜ [1, 2]
  ```
 * Removed `thisArg` params from most methods because they were largely unused,
   complicated implementations, & can be tackled with `_.bind`, `Function#bind`,
   or arrow functions
 ```js
  var objects = [{ 'a': 1 }, { 'a': 2 }];
  var context = { 'b': 5 };

  function callback(item) {
    return item.a + this.b;
  }

  // in 3.10.1
  _.map(objects, callback, context);

  // in 4.0.0
  _.map(objects, _.bind(callback, context));
 ```
 * Split `_.max` & `_.min` into [_.maxBy](https://lodash.com/docs#maxBy) & [_.minBy](https://lodash.com/docs#minBy)
  ```js
  var array = [1, 2, 3],
      objects = [{ 'a': 1 }, { 'a': 2 }];

  // in 3.10.1
  _.max(array); // ➜ 3
  _.max(objects, 'a'); // ➜ { 'a': 2 }

  _.min(array); // ➜ 1
  _.min(objects, 'a'); // ➜ { 'a': 1 }

  // in 4.0.0
  _.max(array); // ➜ 3
  _.maxBy(objects, 'a'); // ➜ { 'a': 2 }

  _.min(array); // ➜ 1
  _.minBy(objects, 'a'); // ➜ { 'a': 1 }
  ```
 * Method removals
   - Removed `_.support`
   - Removed `_.findWhere` in favor of `_.find` with iteratee shorthand
   - Removed `_.where` in favor of `_.filter` with iteratee shorthand
   - Removed `_.pluck` in favor of `_.map` with iteratee shorthand
 * Method renames
   - Renamed `_.first` to `_.head`
   - Renamed `_.indexBy` to `_.keyBy`
   - Renamed `_.invoke` to `_.invokeMap`
   - Renamed `_.modArgs` to `_.overArgs`
   - Renamed `_.padLeft` & `_.padRight` to `_.padStart` & `_.padEnd`
   - Renamed `_.pairs` to `_.toPairs`
   - Renamed `_.rest` to `_.tail`
   - Renamed `_.restParam` to `_.rest`
   - Renamed `_.sortByOrder` to `_.orderBy`
   - Renamed `_.trimLeft` & `_.trimRight` to `_.trimStart` & `_.trimEnd`
   - Renamed `_.trunc` to `_.truncate`
 * Split out methods
   - Split `_.assign` & `_.assignIn` into `_.assignWith` & `_.assignInWith`
   - Split `_.clone` & `_.cloneDeep` into `_.cloneWith` & `_.cloneDeepWith`
   - Split `_.indexOf` & `_.lastIndexOf` into `_.sortedIndexOf` & `_.sortedLastIndexOf`
   - Split `_.invert` into `_.invertBy` (see [v4.1.0](#v410))
   - Split `_.isEqual` into `_.isEqualWith`
   - Split `_.isMatch` into `_.isMatchWith`
   - Split `_.max` & `_.min` into `_.maxBy` & `_.minBy`
   - Split `_.merge` into `_.mergeWith`
   - Split `_.omit` & `_.pick` into `_.omitBy` & `_.pickBy`
   - Split `_.sample` into `_.sampleSize`
   - Split `_.sortedIndex` into `_.sortedIndexBy`
   - Split `_.sortedLastIndex` into `_.sortedLastIndexBy`
   - Split `_.sum` into `_.sumBy`
   - Split `_.uniq` into `_.sortedUniq`, `_.sortedUniqBy`, & `_.uniqBy`
   - Split `_.zipObject` into `_.fromPairs`
 * Absorbed `_.sortByAll` into `_.sortBy`
 * Changed the category of `_.at` to “Object”
 * Changed the category of `_.bindAll` to “Util”
 * Changed `_.matchesProperty` shorthand to an array of `[path, srcValue]`
 * Enabled `_.merge` to assign `undefined` if the destination property doesn’t exist
 * Made “By” methods like `_.groupBy` & `_.sortBy` provide a single param to iteratees
 * Made `_.add`, `_.max`, `_.min`, & `_.sum` no longer coerce values to numbers
 * Made `_.capitalize` uppercase the first character & lowercase the rest (see [_.upperFirst](https://lodash.com/docs#upperFirst))
 * Made `_.eq` its own method instead of an alias for `_.isEqual`
 * Made `_.functions` return only own method names
 * Made `_.max` & `_.min` return `undefined` when passed an empty array
 * Made `_.words` chainable by default
 * Moved `./lodash.js` to `./dist/lodash.js` in the `master` branch
 * Moved `./index.js` to `./lodash.js` in the `npm` branch
 * Removed `isDeep` params from `_.clone` & `_.flatten`
 * Removed `multiValue` param from `_.invert`
 * Removed support for binding all methods by default from `_.bindAll`
 * Removed `func`-first param signature from `_.before` & `_.after`

##### Low Risk Compatibility Warnings

 * Dropped boolean `options` param support in `_.debounce`, `_.mixin`, & `_.throttle`
 * Dropped support for boolean `orders` param in `_.orderBy`
 * Made `_.escapeRegExp` align to the defunct ES7 proposal
 * Made `_.max`, `_.min`, & `_.sum` support arrays only
 * Removed legacy `options` param signature from `_.template`

##### Notable Changes

 * Core build
  - 4 kB (gzipped) core build (64 methods; Backbone ≥ v1.3.0 compatible)<br>
    `_.assignIn`, `_.before`, `_.bind`, `_.chain`, `_.clone`, `_.compact`, `_.concat`,
    `_.create`, `_.defaults`, `_.defer`, `_.delay`, `_.each`, `_.escape`, `_.every`,
    `_.filter`, `_.find`, `_.first`, `_.flatten`, `_.flattenDeep`, `_.forEach`,
    `_.has`, `_.head`, `_.identity`, `_.indexOf`, `_.isArguments`, `_.isArray`,
    `_.isBoolean`, `_.isDate`, `_.isEmpty`, `_.isEqual`, `_.isFinite`, `_.isFunction`,
    `_.isNaN`, `_.isNull`, `_.isNumber`, `_.isObject`, `_.isRegExp`, `_.isString`,
    `_.isUndefined`, `_.iteratee`, `_.keys`, `_.last`, `_.map`, `_.matches`, `_max`,
    `_.min`, `_.mixin`, `_.negate`, `_.noConflict`, `_.noop`, `_.once`, `_.pick`,
    `_.reduce`, `_.result`, `_.size`, `_.slice`, `_.some`, `_.sortBy`, `_.tap`,
    `_.thru`, `_.toArray`, `_.uniqueId`, `_#value`, & `_.values`
  - Reduced functionality:
    - Cloning only supports arrays & `Object` objects
    - Iteratee shorthand for `_.matchesProperty` is removed
    - Lazy evaluation is removed
    - Placeholder support is removed
    - Support for deep property paths is removed
    - Support for maps, sets, & typed arrays is removed

 * Added 80 methods
  - 22 array methods:<br>
   [_.concat](https://lodash.com/docs#concat), [_.differenceBy](https://lodash.com/docs#differenceBy),
   [_.differenceWith](https://lodash.com/docs#differenceWith), [_.fromPairs](https://lodash.com/docs#fromPairs),
   [_.intersectionBy](https://lodash.com/docs#intersectionBy), [_.intersectionWith](https://lodash.com/docs#intersectionWith),
   [_.join](https://lodash.com/docs#join), [_.pullAll](https://lodash.com/docs#pullAll),
   [_.pullAllBy](https://lodash.com/docs#pullAllBy), [_.reverse](https://lodash.com/docs#reverse),
   [_.sortedIndexBy](https://lodash.com/docs#sortedIndexBy), [_.sortedIndexOf](https://lodash.com/docs#sortedIndexOf),
   [_.sortedLastIndexBy](https://lodash.com/docs#sortedLastIndexBy), [_.sortedLastIndexOf](https://lodash.com/docs#sortedLastIndexOf),
   [_.sortedUniq](https://lodash.com/docs#sortedUniq), [_.sortedUniqBy](https://lodash.com/docs#sortedUniqBy),
   [_.unionBy](https://lodash.com/docs#unionBy), [_.unionWith](https://lodash.com/docs#unionWith),
   [_.uniqBy](https://lodash.com/docs#uniqBy), [_.uniqWith](https://lodash.com/docs#uniqWith),
   [_.xorBy](https://lodash.com/docs#xorBy), & [_.xorWith](https://lodash.com/docs#xorWith)

  - 18 lang methods:<br>
   [_.cloneDeepWith](https://lodash.com/docs#cloneDeepWith), [_.cloneWith](https://lodash.com/docs#cloneWith),
   [_.eq](https://lodash.com/docs#eq), [_.isArrayLike](https://lodash.com/docs#isArrayLike),
   [_.isArrayLikeObject](https://lodash.com/docs#isArrayLikeObject), [_.isEqualWith](https://lodash.com/docs#isEqualWith),
   [_.isInteger](https://lodash.com/docs#isInteger), [_.isLength](https://lodash.com/docs#isLength),
   [_.isMatchWith](https://lodash.com/docs#isMatchWith), [_.isNil](https://lodash.com/docs#isNil),
   [_.isObjectLike](https://lodash.com/docs#isObjectLike), [_.isSafeInteger](https://lodash.com/docs#isSafeInteger),
   [_.isSymbol](https://lodash.com/docs#isSymbol), [_.toInteger](https://lodash.com/docs#toInteger),
   [_.toLength](https://lodash.com/docs#toLength), [_.toNumber](https://lodash.com/docs#toNumber),
   [_.toSafeInteger](https://lodash.com/docs#toSafeInteger), & [_.toString](https://lodash.com/docs#toString)

  - 13 object methods:<br>
   [_.assignIn](https://lodash.com/docs#assignIn), [_.assignInWith](https://lodash.com/docs#assignInWith),
   [_.assignWith](https://lodash.com/docs#assignWith), [_.functionsIn](https://lodash.com/docs#functionsIn),
   [_.hasIn](https://lodash.com/docs#hasIn), [_.invoke](https://lodash.com/docs#invoke),
   [_.mergeWith](https://lodash.com/docs#mergeWith), [_.omitBy](https://lodash.com/docs#omitBy),
   [_.pickBy](https://lodash.com/docs#pickBy), [_.setWith](https://lodash.com/docs#setWith),
   [_.toPairs](https://lodash.com/docs#toPairs), [_.toPairsIn](https://lodash.com/docs#toPairsIn), &
   [_.unset](https://lodash.com/docs#unset)

  - 8 string methods:<br>
   [_.lowerCase](https://lodash.com/docs#lowerCase), [_.lowerFirst](https://lodash.com/docs#lowerFirst),
   [_.replace](https://lodash.com/docs#replace), [_.split](https://lodash.com/docs#split),
   [_.upperCase](https://lodash.com/docs#upperCase), [_.upperFirst](https://lodash.com/docs#upperFirst),
   [_.toLower](https://lodash.com/docs#toLower), & [_.toUpper](https://lodash.com/docs#toUpper)

  - 8 utility methods:<br>
   [_.cond](https://lodash.com/docs#cond), [_.conforms](https://lodash.com/docs#conforms),
   [_.nthArg](https://lodash.com/docs#nthArg), [_.over](https://lodash.com/docs#over),
   [_.overEvery](https://lodash.com/docs#overEvery), [_.overSome](https://lodash.com/docs#overSome),
   [_.rangeRight](https://lodash.com/docs#rangeRight), & [_.toPath](https://lodash.com/docs#toPath)

  - 4 math methods:<br>
   [_.maxBy](https://lodash.com/docs#maxBy), [_.mean](https://lodash.com/docs#mean),
   [_.minBy](https://lodash.com/docs#minBy), & [_.sumBy](https://lodash.com/docs#sumBy)

  - 2 collection methods:<br>
   [_.flatMap](https://lodash.com/docs#flatMap) (see [v4.2.0](#v420)) & [_.sampleSize](https://lodash.com/docs#sampleSize)

  - 2 function methods:<br>
   [_.flip](https://lodash.com/docs#flip) & [_.unary](https://lodash.com/docs#unary)

  - 2 number methods:<br>
   [_.clamp](https://lodash.com/docs#clamp) & [_.subtract](https://lodash.com/docs#subtract)

  - 1 chain method:<br>
   [_#next](https://lodash.com/docs#prototype-next)

 * Added 3 aliases
  - Added `_.extend` as an alias of `_.assignIn`
  - Added `_.extendWith` as an alias of `_.assignInWith`
  - Added `_.first` as an alias of `_.head`

 * Removed 17 aliases
  - Removed `_.all` in favor of `_.every`
  - Removed `_.any` in favor of `_.some`
  - Removed `_.backflow` in favor of `_.flowRight`
  - Removed `_.callback` in favor of `_.iteratee`
  - Removed `_.collect` in favor of `_.map`
  - Removed `_.compose` in favor of `_.flowRight`
  - Removed `_.contains` in favor of `_.includes`
  - Removed `_.detect` in favor of `_.find`
  - Removed `_.foldl` in favor of `_.reduce`
  - Removed `_.foldr` in favor of `_.reduceRight`
  - Removed `_.include` in favor of `_.includes`
  - Removed `_.inject` in favor of `_.reduce`
  - Removed `_.methods` in favor of `_.functions`
  - Removed `_.object` in favor of `_.fromPairs` or `_.zipObject`
  - Removed `_#run` in favor of `_#value`
  - Removed `_.select` in favor of `_.filter`
  - Removed `_.unique` in favor of `_.uniq` instead

 * Performance improvements
  - Enabled shortcut fusion for `_.at`, `_.find` & `_.findLast`
  - Optimized match methods to avoid deep crawling if `object` & `source` identical
  - Optimized circular reference searches
  - Optimized `_.isEqual` to avoid stack crawls when arrays or objects are different sizes

 * Emoji support
  - Added support for astral symbols, combining diacritical marks, dingbats,
    regional indicator symbols, unicode modifiers, variation selectors, &
    zero-width-joiners to string methods

 * Functional goodies
  - Added [_.cond](https://lodash.com/docs#cond), [_.conforms](https://lodash.com/docs#conforms),
    [_.flip](https://lodash.com/docs#flip), [_.nthArg](https://lodash.com/docs#nthArg),
    [_.over](https://lodash.com/docs#over), [_.overEvery](https://lodash.com/docs#overEvery),
    [_.overSome](https://lodash.com/docs#overSome), & [_.unary](https://lodash.com/docs#unary)
  - Moved `lodash-fp` into `lodash` as `require('lodash/fp')` for immutable auto-curried iteratee-first data-last methods

##### Other Changes

 * Added `clear` method to `_.memoize.Cache`
 * Added `flush` method to debounced & throttled functions
 * Added support for maps, sets, & symbols to `_.clone`, `_.isEqual`, & `_.toArray`
 * Added support for array buffers to `_.isEqual`
 * Added support for converting iterators to `_.toArray`
 * Added support for deep paths to `_.zipObject`
 * Changed UMD to export to `window` or `self` when available regardless of other exports
 * Enabled `_.flow` & `_.flowRight` to accept an array of functions
 * Ensured “Collection” methods treat functions as objects
 * Ensured debounce `cancel` clears `args` & `thisArg` references
 * Ensured `_.add` & `_.sum` don’t skip `NaN` values
 * Ensured `_.assign`, `_.defaults`, & `_.merge` coerce `object` values to objects
 * Ensured `_.bindKey` bound functions call `object[key]` when called with the `new` operator
 * Ensured `_.clone` treats generators like functions
 * Ensured `_.clone` produces clones with the source’s `[[Prototype]]`
 * Ensured `_.defaults` assigns properties that shadow `Object.prototype`
 * Ensured `_.defaultsDeep` doesn’t merge a string into an array
 * Ensured `_.defaultsDeep` & `_.merge` don’t modify sources
 * Ensured `_.defaultsDeep` works with circular references
 * Ensured `_.isFunction` returns `true` for generator functions
 * Ensured `_.keys` skips “length” on strict mode `arguments` objects in Safari 9
 * Ensured `_.merge` assigns typed arrays directly
 * Ensured `_.merge` doesn’t convert strings to arrays
 * Ensured `_.merge` merges plain-objects onto non plain-objects
 * Ensured `_#plant` resets iterator data of cloned sequences
 * Ensured `_.random` swaps `min` & `max` if `min` is greater than `max`
 * Ensured `_.range` preserves the sign of `start` of `-0`
 * Ensured `_.reduce` & `_.reduceRight` use `getIteratee` in their array branch
 * Fixed rounding issue with the `precision` param of `_.floor`
 * Made `_(...)` an iterator & iterable
 * Made `_.drop`, `_.take`, & right forms coerce `n` of `undefined` to `0`

