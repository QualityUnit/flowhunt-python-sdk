# CruxPromptRow

One cited URL's citation and CrUX performance data for a prompt heatmap row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**domain_name** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**providers** | **List[Dict[str, object]]** |  | [optional] 
**best_rank** | **int** |  | [optional] 
**citations** | **int** |  | [optional] [default to 0]
**coverage** | **str** |  | 
**score** | **float** |  | [optional] 
**core_web_vitals_pass** | **bool** |  | [optional] 
**metrics** | [**CruxHomepageMetrics**](CruxHomepageMetrics.md) |  | 

## Example

```python
from flowhunt.models.crux_prompt_row import CruxPromptRow

# TODO update the JSON string below
json = "{}"
# create an instance of CruxPromptRow from a JSON string
crux_prompt_row_instance = CruxPromptRow.from_json(json)
# print the JSON string representation of the object
print(CruxPromptRow.to_json())

# convert the object into a dict
crux_prompt_row_dict = crux_prompt_row_instance.to_dict()
# create an instance of CruxPromptRow from a dict
crux_prompt_row_from_dict = CruxPromptRow.from_dict(crux_prompt_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


