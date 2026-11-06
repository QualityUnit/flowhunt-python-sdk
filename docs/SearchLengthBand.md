# SearchLengthBand

How many words a search had once its operators were removed.  Bands rather than a raw count: the distribution is what carries the reading (\"these are sentences, not keywords\"), and a histogram with one column per integer word count is noise at the tail. ``w0`` is a real case rather than a rounding of one, a search that was nothing but a site scope.

## Enum

* `W0` (value: `'w0'`)

* `W1_2` (value: `'w1_2'`)

* `W3_4` (value: `'w3_4'`)

* `W5_6` (value: `'w5_6'`)

* `W7_9` (value: `'w7_9'`)

* `W10_14` (value: `'w10_14'`)

* `W15_PLUS` (value: `'w15_plus'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


