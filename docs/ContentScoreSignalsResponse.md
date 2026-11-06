# ContentScoreSignalsResponse

One page of explained signals; source ordering matches every value array.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_id** | **str** |  | 
**domain_id** | **str** |  | 
**status** | **str** |  | 
**model_version** | **int** |  | [optional] 
**sources** | [**List[ContentScoreSignalSourceSchema]**](ContentScoreSignalSourceSchema.md) |  | [optional] 
**items** | [**List[ContentScoreSignalRowSchema]**](ContentScoreSignalRowSchema.md) |  | [optional] 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 

## Example

```python
from flowhunt.models.content_score_signals_response import ContentScoreSignalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreSignalsResponse from a JSON string
content_score_signals_response_instance = ContentScoreSignalsResponse.from_json(json)
# print the JSON string representation of the object
print(ContentScoreSignalsResponse.to_json())

# convert the object into a dict
content_score_signals_response_dict = content_score_signals_response_instance.to_dict()
# create an instance of ContentScoreSignalsResponse from a dict
content_score_signals_response_from_dict = ContentScoreSignalsResponse.from_dict(content_score_signals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


