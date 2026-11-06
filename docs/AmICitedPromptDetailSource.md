# AmICitedPromptDetailSource

A cited source URL for one engine, aggregated per unique URL across every run in the filter window (issue #6675).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**host** | **str** |  | [optional] 
**path** | **str** |  | 
**avg_position** | **float** |  | [optional] 
**citations** | **int** |  | 
**is_you** | **bool** |  | 
**freshness** | [**AmICitedSourceFreshness**](AmICitedSourceFreshness.md) |  | [optional] 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_source import AmICitedPromptDetailSource

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailSource from a JSON string
am_i_cited_prompt_detail_source_instance = AmICitedPromptDetailSource.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailSource.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_source_dict = am_i_cited_prompt_detail_source_instance.to_dict()
# create an instance of AmICitedPromptDetailSource from a dict
am_i_cited_prompt_detail_source_from_dict = AmICitedPromptDetailSource.from_dict(am_i_cited_prompt_detail_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


