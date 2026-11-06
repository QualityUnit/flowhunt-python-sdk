# AmICitedPromptStat

Per-prompt run/citation summary for the dashboard prompts panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**content** | **str** |  | 
**schedule** | **str** |  | 
**semantic_map_enabled** | **bool** |  | [optional] [default to False]
**country** | **str** |  | [optional] 
**tag_id** | **str** |  | [optional] 
**status** | **str** |  | 
**runs** | **int** |  | 
**citations** | **int** |  | 
**rank** | **int** |  | [optional] 
**search_volume** | **int** |  | [optional] 
**freshness_sensitivity** | **int** |  | [optional] 
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] 
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 
**competitors** | [**List[AmICitedPromptCompetitorRank]**](AmICitedPromptCompetitorRank.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_prompt_stat import AmICitedPromptStat

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptStat from a JSON string
am_i_cited_prompt_stat_instance = AmICitedPromptStat.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptStat.to_json())

# convert the object into a dict
am_i_cited_prompt_stat_dict = am_i_cited_prompt_stat_instance.to_dict()
# create an instance of AmICitedPromptStat from a dict
am_i_cited_prompt_stat_from_dict = AmICitedPromptStat.from_dict(am_i_cited_prompt_stat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


