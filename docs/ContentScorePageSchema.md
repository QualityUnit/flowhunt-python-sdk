# ContentScorePageSchema

The scored page as the model read it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**title** | **str** |  | [optional] [default to '']
**word_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.content_score_page_schema import ContentScorePageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScorePageSchema from a JSON string
content_score_page_schema_instance = ContentScorePageSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScorePageSchema.to_json())

# convert the object into a dict
content_score_page_schema_dict = content_score_page_schema_instance.to_dict()
# create an instance of ContentScorePageSchema from a dict
content_score_page_schema_from_dict = ContentScorePageSchema.from_dict(content_score_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


