## Input formats

Also note that, due to browser-security policies, libhxl-js cannot directly read a dataset from a _different domain_ unless it includes an HTTP [CORS header](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing). As a work-around, the library can read datasets through the [HXL Proxy](https://proxy.hxlstandard.org), which will add CORS headers and also supports more input formats.

Format | libhxl-python | libhxl-js | Notes
-- | -- | -- | --
CSV | yes | yes |
Google Sheets | yes | no |
JSON (lists) | yes | yes |
JSON (objects) | yes | no |
MS Excel | yes | no |
Zipped CSV | yes | no |

## Filters

libhxl-python | libhxl-js | Notes
-- | -- | --
add\_columns() | -- |
append() | -- |
append\_external\_list() | -- |
cache() | cache() |
clean\_data() | -- |
count() | count() |
dedup() | -- |
explode() | -- |
fill\_data() | -- |
-- | index() |
jsonpath() | -- |
merge\_data() | -- |
rename\_columns() | rename() |
replace\_data() | -- |
replace\_data\_map() | -- |
sort() | -- |
with\_columns() | withColumns() |
with\_rows() | withRows() |
without\_columns() | withoutColumns() |
without\_rows() | withoutRows() |