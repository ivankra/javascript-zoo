# Ant

Lightweight JavaScript runtime built from scratch on its own engine, Ant Silver, with a JIT compiler, Node-compatible APIs and WebAssembly support in a single small binary.

* Homepage:     [antjs.org](https://antjs.org/)
* Repository:   [theMackabu/ant](https://github.com/theMackabu/ant.git) <span class="shields"><img src="https://img.shields.io/github/stars/theMackabu/ant?label=&style=flat-square" alt="Stars" title="Stars"><img src="https://img.shields.io/github/last-commit/theMackabu/ant?label=&style=flat-square" alt="Last commit" title="Last commit"></span>
* LOC:          [280693](# "cloc src")
* Language:     C
* License:      MIT
* Standard:     ESnext
* Years:        2025-
* Features:     WebAssembly engine (WAMR), hidden classes, inline caches
* Parser:       recursive descent
* Interpreter:  stack-based VM
* JIT:          2-tier JIT (baseline on [MIR](https://github.com/theMackabu/mir) + optimizing), x64/arm64
* GC:           generational mark-sweep, parallel marking
* Regex engine: PCRE2, JIT-enabled

## Links

* [antjs.org](https://antjs.org/)
* [Benchmarks](https://antjs.org/benchmarks)
* [Discord](https://discord.gg/CH7YSjWGzY)
* [GitHub](https://github.com/theMackabu/ant)

## Conformance

<details><summary>ES1-ES5: 100%</summary><ul>
<li>Tested version: 17.2.8a948fce.0 (<a href="https://github.com/theMackabu/ant/commit/8a948fce6b7dce502dd86262f147074e71979922">2026-12-09</a>, <a href="https://github.com/ivankra/javascript-zoo-data/blob/data/es1-5/ant.json">json</a>)</li>
<li>ES1: 100% (198/198)</li>
<li>ES3: 100% (148/148)</li>
<li>ES5: 100% (74/74)</li>
</ul></details>

<details><summary>compat-table: ES6 99%, ES2016+ 100%, Next 82%, Intl 100%</summary><ul>
<li>Tested version: 17.2.8a948fce.0 (<a href="https://github.com/theMackabu/ant/commit/8a948fce6b7dce502dd86262f147074e71979922">2026-12-09</a>, <a href="https://github.com/ivankra/javascript-zoo-data/blob/data/compat-table/ant.json">json</a>)</li>
<li>ES5: 100%</li>
<li>ES6: 99.1%<pre>
<a href="../../conformance/compat-table/es6/tail-calls.mutual.js">tail-calls.mutual.js</a>: RangeError: Maximum call stack size exceeded
</pre></li>
<li>ES2016: 100%</li>
<li>ES2017: 100%</li>
<li>ES2018: 100%</li>
<li>ES2019: 100%</li>
<li>ES2020: 100%</li>
<li>ES2021: 100%</li>
<li>ES2022: 100%</li>
<li>ES2023: 100%</li>
<li>ES2024: 100%</li>
<li>ES2025: 100%</li>
<li>Next: 81.8%<pre>
<a href="../../conformance/compat-table/next/ShadowRealm.js">ShadowRealm.js</a>: FAIL
<a href="../../conformance/compat-table/next/class-decorators.js">class-decorators.js</a>: SyntaxError: Unexpected token '@'
<a href="../../conformance/compat-table/next/function.sent.js">function.sent.js</a>: SyntaxError: Unexpected token '.'
</pre></li>
<li>Intl: 100%</li>
</ul></details>

<details><summary>test262: 92.3%, main 92.7%, staging 80.8%, annexB 76.2%, Next 93.7%, Intl 95.7%</summary>
<ul>
<li>Tested version: 17.2.8a948fce.0 (<a href="https://github.com/theMackabu/ant/commit/8a948fce6b7dce502dd86262f147074e71979922">2026-12-09</a>, <a href="https://github.com/ivankra/javascript-zoo-data/blob/data/test262/ant.json">json</a>)</li>
<li>Overall: 92.3% (49053/53167)</li>
<li>Excluding staging, annexB, Next and Intl: 92.7% (38531/41549)</li>
<li>Results per edition/feature (note: figure for each feature is across tests for all editions, not just the introducing one):</li>
<li>ES5: 98.3% (8056/8197)<pre>
caller: 91.3% (21/23)
</pre></li>
<li>ES6: 91.1% (10075/11054)<pre>
__proto__: 100% (18/18)
Array.prototype.values: 100% (4/4)
ArrayBuffer: 84.7% (227/268)
DataView: 84.2% (160/190)
DataView.prototype.getFloat32: 100% (7/7)
DataView.prototype.getFloat64: 100% (5/5)
DataView.prototype.getInt16: 100% (7/7)
DataView.prototype.getInt32: 100% (7/7)
DataView.prototype.getInt8: 100% (5/5)
DataView.prototype.getUint16: 100% (7/7)
DataView.prototype.getUint32: 100% (7/7)
DataView.prototype.setUint8: 100% (56/56)
Float32Array: 85.7% (6/7)
Float64Array: 85.7% (6/7)
Int16Array: 100% (2/2)
Int32Array: 100% (4/4)
Int8Array: 91.4% (32/35)
Map: 100% (40/40)
Object.is: 100% (2/2)
Promise: 75% (3/4)
Proxy: 86.5% (405/468)
Reflect: 76.5% (358/468)
Reflect.construct: 97% (675/696)
Reflect.set: 95.7% (44/46)
Reflect.setPrototypeOf: 91.3% (21/23)
Set: 100% (38/38)
String.fromCodePoint: 81.8% (18/22)
String.prototype.endsWith: 100% (27/27)
String.prototype.includes: 100% (26/26)
Symbol: 88.9% (1328/1494)
Symbol.hasInstance: 88.2% (15/17)
Symbol.isConcatSpreadable: 91.2% (31/34)
Symbol.iterator: 87.6% (1633/1865)
Symbol.match: 93.2% (82/88)
Symbol.replace: 77.6% (76/98)
Symbol.search: 86.5% (32/37)
Symbol.species: 51.4% (142/276)
Symbol.split: 77.6% (45/58)
Symbol.toPrimitive: 80.3% (187/233)
Symbol.toStringTag: 93.9% (123/131)
Symbol.unscopables: 88.6% (39/44)
TypedArray: 73.6% (1850/2513)
Uint16Array: 100% (6/6)
Uint32Array: 100% (2/2)
Uint8Array: 100% (11/11)
Uint8ClampedArray: 100% (6/6)
WeakMap: 100% (79/79)
WeakSet: 100% (34/34)
arrow-function: 91.5% (868/949)
class: 97.9% (4668/4768)
computed-property-names: 95% (454/478)
const: 100% (15/15)
cross-realm: 1% (2/201)
default-parameters: 89.2% (2025/2269)
destructuring-assignment: 95.7% (135/141)
destructuring-binding: 93.8% (6227/6637)
for-of: 100% (5/5)
generators: 88.2% (3602/4085)
let: 93.5% (72/77)
new.target: 98.4% (60/61)
proxy-missing-checks: 100% (3/3)
rest-parameters: 100% (96/96)
super: 100% (19/19)
tail-call-optimization: 82.9% (29/35)
template: 100% (1/1)
</pre></li>
<li>ES2016: 93.1% (121/130)<pre>
Array.prototype.includes: 85.5% (59/69)
exponentiation: 96.1% (99/103)
u180e: 100% (25/25)
</pre></li>
<li>ES2017: 86.2% (658/763)<pre>
__getter__: 100% (27/27)
__setter__: 100% (27/27)
Atomics: 51.9% (196/378)
Intl.DateTimeFormat-dayPeriod: 100% (12/12)
SharedArrayBuffer: 59.3% (275/464)
async-functions: 91.1% (642/705)
intl-normative-optional: 100% (4/4)
</pre></li>
<li>ES2018: 87.8% (4261/4855)<pre>
IsHTMLDDA: 0% (0/42)
Promise.prototype.finally: 48.3% (14/29)
Symbol.asyncIterator: 97.4% (524/538)
async-iteration: 90% (4473/4968)
object-rest: 100% (355/355)
object-spread: 100% (135/135)
regexp-dotall: 94.1% (16/17)
regexp-lookbehind: 36.8% (7/19)
regexp-named-groups: 96% (96/100)
regexp-unicode-property-escapes: 87.1% (593/681)
</pre></li>
<li>ES2019: 94.2% (129/137)<pre>
Array.prototype.flat: 93.3% (14/15)
Array.prototype.flatMap: 95.2% (20/21)
Object.fromEntries: 72% (18/25)
String.prototype.trimEnd: 100% (24/24)
String.prototype.trimStart: 100% (23/23)
Symbol.prototype.description: 100% (8/8)
json-superset: 100% (4/4)
optional-catch-binding: 100% (5/5)
stable-array-sort: 100% (4/4)
stable-typedarray-sort: 100% (1/1)
string-trimming: 100% (54/54)
well-formed-json-stringify: 100% (1/1)
</pre></li>
<li>ES2020: 80.4% (1734/2156)<pre>
BigInt: 79.6% (1195/1501)
Intl.NumberFormat-unified: 58.2% (39/67)
Intl.RelativeTimeFormat: 89.9% (71/79)
Promise.allSettled: 91.2% (93/102)
String.prototype.matchAll: 68.8% (11/16)
Symbol.matchAll: 87.3% (55/63)
coalesce-expression: 80.8% (21/26)
dynamic-import: 84.7% (801/946)
export-star-as-namespace-from-module: 89.5% (17/19)
for-in-order: 100% (9/9)
globalThis: 64.2% (95/148)
import.meta: 73.9% (17/23)
optional-chaining: 100% (56/56)
</pre></li>
<li>ES2021: 89.1% (820/920)<pre>
AggregateError: 96.8% (30/31)
FinalizationRegistry: 98% (48/49)
Intl.DateTimeFormat-datetimestyle: 56.2% (9/16)
Intl.DateTimeFormat-formatRange: 97.3% (36/37)
Intl.DateTimeFormat-fractionalSecondDigits: 100% (10/10)
Intl.DisplayNames: 97.9% (46/47)
Intl.ListFormat: 92.6% (75/81)
Intl.Locale: 99.4% (155/156)
Promise.any: 92.4% (85/92)
String.prototype.replaceAll: 97.6% (40/41)
WeakRef: 97.3% (36/37)
align-detached-buffer-semantics-with-web-reality: 52.5% (83/158)
logical-assignment-operators: 97.2% (105/108)
numeric-separator-literal: 99.4% (158/159)
</pre></li>
<li>ES2022: 98.6% (5387/5465)<pre>
Array.prototype.at: 100% (11/11)
Intl.DateTimeFormat-extend-timezonename: 100% (2/2)
Intl.DisplayNames-v2: 100% (12/12)
Intl.Segmenter: 94.9% (75/79)
Object.hasOwn: 100% (62/62)
String.prototype.at: 100% (11/11)
TypedArray.prototype.at: 76.9% (10/13)
arbitrary-module-namespace-names: 68.8% (11/16)
class-fields-private: 98.4% (1116/1134)
class-fields-private-in: 100% (19/19)
class-fields-public: 99.5% (2047/2058)
class-methods-private: 98.8% (1689/1709)
class-static-block: 100% (65/65)
class-static-fields-private: 98.6% (340/345)
class-static-fields-public: 99.5% (212/213)
class-static-methods-private: 98.9% (1496/1513)
error-cause: 100% (5/5)
regexp-match-indices: 87.1% (27/31)
top-level-await: 94.8% (257/271)
</pre></li>
<li>ES2023: 91.5% (375/410)<pre>
Intl-enumeration: 85.7% (30/35)
Intl.NumberFormat-v3: 90.2% (92/102)
array-find-from-last: 91.7% (100/109)
change-array-by-copy: 87.9% (116/132)
hashbang: 89.7% (26/29)
symbols-as-weakmap-keys: 100% (29/29)
</pre></li>
<li>ES2024: 74.4% (625/840)<pre>
Atomics.waitAsync: 20.8% (21/101)
String.prototype.isWellFormed: 100% (8/8)
String.prototype.toWellFormed: 100% (8/8)
array-grouping: 100% (28/28)
arraybuffer-transfer: 79.7% (47/59)
promise-with-resolvers: 55.6% (5/9)
regexp-v-flag: 80.7% (151/187)
resizable-arraybuffer: 81% (375/463)
</pre></li>
<li>ES2025: 91.5% (1158/1266)<pre>
Float16Array: 80.4% (41/51)
Intl.DurationFormat: 98.2% (110/112)
RegExp.escape: 81% (17/21)
import-attributes: 85% (85/100)
iterator-helpers: 84.7% (480/567)
json-modules: 92.3% (12/13)
promise-try: 100% (12/12)
regexp-modifiers: 99.6% (229/230)
set-methods: 100% (192/192)
</pre></li>
<li>ES2026: 92% (332/361)<pre>
Array.fromAsync: 98.9% (94/95)
Error.isError: 84.6% (11/13)
Intl.Era-monthcode: 99% (1528/1543)
Intl.Locale-info: 100% (43/43)
Math.sumPrecise: 0% (0/10)
iterator-sequencing: 96.9% (31/32)
json-parse-with-source: 68.2% (15/22)
uint8array-base64: 94.2% (65/69)
upsert: 100% (72/72)
</pre></li>
<li>Next: 93.7% (7400/7895)<pre>
Atomics.pause: 83.3% (5/6)
ShadowRealm: 0% (0/64)
Temporal: 99.2% (6618/6671)
await-dictionary: 5.4% (2/37)
canonical-tz: 42.1% (8/19)
decorators: 11.1% (3/27)
explicit-resource-management: 96.2% (459/477)
immutable-arraybuffer: 0% (0/20)
import-bytes: 0% (0/5)
import-defer: 32.3% (74/229)
import-text: 0% (0/6)
joint-iteration: 6.4% (5/78)
legacy-regexp: 3.8% (1/26)
nonextensible-applies-to-private: 0% (0/4)
regexp-duplicate-named-groups: 52.6% (10/19)
source-phase-imports: 96.5% (220/228)
source-phase-imports-module-source: 100% (84/84)
</pre></li>
<li>N/A: 90.9% (7922/8718)</li>
</ul>
</details>
