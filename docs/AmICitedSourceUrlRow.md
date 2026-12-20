# AmICitedSourceUrlRow

One URL's row in the sources metrics table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**path** | **str** |  | 
**title** | **str** |  | [optional] 
**host** | **str** |  | 
**is_you** | **bool** |  | 
**source_type** | [**SourceType**](SourceType.md) |  | 
**citations** | **int** |  | 
**share** | **float** |  | 
**delta** | **float** |  | [optional] 
**prev_citations** | **int** |  | [optional] 
**engines** | [**List[AmICitedPromptEngine]**](AmICitedPromptEngine.md) |  | 
**by_provider** | **Dict[str, int]** |  | 
**last** | **str** |  | [optional] 
**trend** | **List[int]** |  | 
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] 
**freshness** | [**AmICitedSourceFreshness**](AmICitedSourceFreshness.md) |  | [optional] 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_url_row import AmICitedSourceUrlRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceUrlRow from a JSON string
am_i_cited_source_url_row_instance = AmICitedSourceUrlRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceUrlRow.to_json())

# convert the object into a dict
am_i_cited_source_url_row_dict = am_i_cited_source_url_row_instance.to_dict()
# create an instance of AmICitedSourceUrlRow from a dict
am_i_cited_source_url_row_from_dict = AmICitedSourceUrlRow.from_dict(am_i_cited_source_url_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


