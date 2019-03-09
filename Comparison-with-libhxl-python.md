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

## Dataset properties

libhxl-python | libhxl-js | Notes
-- | -- | --
columns | columns | 
columns\_hash | -- |
data\_hash | -- |
display_tags | displayTags |
has\_headers | -- |
headers | headers |
rows | rows | 
tags | tags |
values | -- | c.f. _getRawData()_ method for libhxl-js


## Dataset methods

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
-- | getRawData() | See _values_ property for libhxl-python
-- | getMatchingColumns() |
max() | getMax() |
min() | getMin() |
get\_value\_set() | getValues() |
-- | hasColumn() |
-- | index() |
-- | isNumbery() |
jsonpath() | -- |
merge\_data() | -- |
recipe() | -- |
rename\_columns() | rename() |
replace\_data() | -- |
replace\_data\_map() | -- |
sort() | -- |
validate() | -- | libhxl-js has no validation support
with\_columns() | withColumns() |
with\_rows() | withRows() |
without\_columns() | withoutColumns() |
without\_rows() | withoutRows() |