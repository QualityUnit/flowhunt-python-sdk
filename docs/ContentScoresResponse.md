# ContentScoresResponse

A domain's content scores, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scores** | [**List[ContentScoreSchema]**](ContentScoreSchema.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.content_scores_response import ContentScoresResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoresResponse from a JSON string
content_scores_response_instance = ContentScoresResponse.from_json(json)
# print the JSON string representation of the object
print(ContentScoresResponse.to_json())

# convert the object into a dict
content_scores_response_dict = content_scores_response_instance.to_dict()
# create an instance of ContentScoresResponse from a dict
content_scores_response_from_dict = ContentScoresResponse.from_dict(content_scores_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


