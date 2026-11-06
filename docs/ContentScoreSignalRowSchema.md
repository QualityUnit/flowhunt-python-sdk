# ContentScoreSignalRowSchema

One model input and its value for every comparison source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**values** | **List[float]** |  | 
**expected_rank_delta** | **float** |  | [optional] 
**modeled** | **bool** |  | [optional] [default to True]
**title** | **str** | Readable title; full meaning is available through the catalogue tool. | [readonly] 

## Example

```python
from flowhunt.models.content_score_signal_row_schema import ContentScoreSignalRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreSignalRowSchema from a JSON string
content_score_signal_row_schema_instance = ContentScoreSignalRowSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreSignalRowSchema.to_json())

# convert the object into a dict
content_score_signal_row_schema_dict = content_score_signal_row_schema_instance.to_dict()
# create an instance of ContentScoreSignalRowSchema from a dict
content_score_signal_row_schema_from_dict = ContentScoreSignalRowSchema.from_dict(content_score_signal_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


