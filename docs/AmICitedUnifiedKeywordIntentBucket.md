# AmICitedUnifiedKeywordIntentBucket

One search intent's share of the filtered keyword set.  `intent` is one of the closed set or `unlabelled`, which is a real bucket rather than a dropped row: those keywords are part of the domain's demand and a split that omitted them would not add up to the table's own total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**intent** | **str** |  | 
**keywords** | **int** |  | [optional] [default to 0]
**clicks** | **int** |  | [optional] [default to 0]
**impressions** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_intent_bucket import AmICitedUnifiedKeywordIntentBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordIntentBucket from a JSON string
am_i_cited_unified_keyword_intent_bucket_instance = AmICitedUnifiedKeywordIntentBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordIntentBucket.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_intent_bucket_dict = am_i_cited_unified_keyword_intent_bucket_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordIntentBucket from a dict
am_i_cited_unified_keyword_intent_bucket_from_dict = AmICitedUnifiedKeywordIntentBucket.from_dict(am_i_cited_unified_keyword_intent_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


