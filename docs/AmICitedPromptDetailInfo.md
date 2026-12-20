# AmICitedPromptDetailInfo

Identifying info and run count for a prompt detail view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**content** | **str** |  | 
**schedule** | **str** |  | 
**semantic_map_enabled** | **bool** |  | [optional] [default to False]
**country** | **str** |  | [optional] 
**tag_id** | **str** |  | [optional] 
**providers** | **List[str]** |  | [optional] 
**collector** | **str** | &#39;desktop&#39; when AmICited Desktop checks this prompt on the user&#39;s computer and the cloud never runs it; null for a cloud prompt. | [optional] 
**status** | **str** |  | 
**processing_status** | **str** |  | 
**runs** | **int** |  | 
**search_volume** | **int** |  | [optional] 
**freshness_sensitivity** | **int** |  | [optional] 
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] 
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_info import AmICitedPromptDetailInfo

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailInfo from a JSON string
am_i_cited_prompt_detail_info_instance = AmICitedPromptDetailInfo.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailInfo.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_info_dict = am_i_cited_prompt_detail_info_instance.to_dict()
# create an instance of AmICitedPromptDetailInfo from a dict
am_i_cited_prompt_detail_info_from_dict = AmICitedPromptDetailInfo.from_dict(am_i_cited_prompt_detail_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


