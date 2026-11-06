# LinkKeywordMatch

How closely a page's words must match a rule's keyword.  ``WORD_FORMS`` reaches the same words in another form, not another phrase: \"customer service\" also links \"customer services\" and \"Customer Service's\", because all three reduce to the same stems, and still does not link \"support desk\", which does not.

## Enum

* `EXACT` (value: `'exact'`)

* `WORD_FORMS` (value: `'word_forms'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


