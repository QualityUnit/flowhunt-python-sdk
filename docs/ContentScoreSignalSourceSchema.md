# ContentScoreSignalSourceSchema

One page whose model inputs are included in the comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**title** | **str** |  | [optional] [default to '']
**rank** | **int** |  | [optional] 
**is_page** | **bool** |  | 
**analysis_language** | **str** |  | [optional] 
**analysis_method** | **str** |  | [optional] 
**text_analysis_eligible_word_count** | **int** |  | [optional] 
**text_signal_unavailable_reasons** | **Dict[str, str]** |  | [optional] 

## Example

```python
from flowhunt.models.content_score_signal_source_schema import ContentScoreSignalSourceSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreSignalSourceSchema from a JSON string
content_score_signal_source_schema_instance = ContentScoreSignalSourceSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreSignalSourceSchema.to_json())

# convert the object into a dict
content_score_signal_source_schema_dict = content_score_signal_source_schema_instance.to_dict()
# create an instance of ContentScoreSignalSourceSchema from a dict
content_score_signal_source_schema_from_dict = ContentScoreSignalSourceSchema.from_dict(content_score_signal_source_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


