# ContentScoreSignalComparisonSchema

All model inputs for the scored page and its ranking competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**List[ContentScoreSignalSourceSchema]**](ContentScoreSignalSourceSchema.md) |  | 
**rows** | [**List[ContentScoreSignalRowSchema]**](ContentScoreSignalRowSchema.md) |  | 

## Example

```python
from flowhunt.models.content_score_signal_comparison_schema import ContentScoreSignalComparisonSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreSignalComparisonSchema from a JSON string
content_score_signal_comparison_schema_instance = ContentScoreSignalComparisonSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreSignalComparisonSchema.to_json())

# convert the object into a dict
content_score_signal_comparison_schema_dict = content_score_signal_comparison_schema_instance.to_dict()
# create an instance of ContentScoreSignalComparisonSchema from a dict
content_score_signal_comparison_schema_from_dict = ContentScoreSignalComparisonSchema.from_dict(content_score_signal_comparison_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


