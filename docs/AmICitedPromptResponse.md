# AmICitedPromptResponse

Response payload representing a single AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**tag_id** | **str** |  | [optional] 
**content** | **str** |  | 
**country** | **str** |  | [optional] 
**status** | [**AmICitedPromptStatus**](AmICitedPromptStatus.md) |  | 
**status_timestamp** | **str** |  | 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | 
**semantic_map_enabled** | **bool** |  | [optional] [default to False]
**providers** | **List[str]** |  | [optional] 
**collector** | **str** | &#39;desktop&#39; when AmICited Desktop checks this prompt on the user&#39;s computer and the cloud never runs it; null for a cloud prompt. | [optional] 
**search_volume** | **int** |  | [optional] 
**freshness_sensitivity** | **int** |  | [optional] 
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] 
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 
**volume_fetched_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_response import AmICitedPromptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptResponse from a JSON string
am_i_cited_prompt_response_instance = AmICitedPromptResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_response_dict = am_i_cited_prompt_response_instance.to_dict()
# create an instance of AmICitedPromptResponse from a dict
am_i_cited_prompt_response_from_dict = AmICitedPromptResponse.from_dict(am_i_cited_prompt_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


