# ContentScoreFixSchema

One page pattern associated with stronger ranking peers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature** | **str** |  | 
**fix** | **str** |  | 
**current** | **float** |  | 
**top3_median** | **float** |  | 
**positions_gained** | **float** |  | 

## Example

```python
from flowhunt.models.content_score_fix_schema import ContentScoreFixSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreFixSchema from a JSON string
content_score_fix_schema_instance = ContentScoreFixSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreFixSchema.to_json())

# convert the object into a dict
content_score_fix_schema_dict = content_score_fix_schema_instance.to_dict()
# create an instance of ContentScoreFixSchema from a dict
content_score_fix_schema_from_dict = ContentScoreFixSchema.from_dict(content_score_fix_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


