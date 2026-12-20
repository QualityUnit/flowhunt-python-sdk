# AmICitedPromptMetricRow

One prompt's metrics row for the prompts metrics table.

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
**error_message** | **str** |  | [optional] 
**runs** | **int** |  | 
**citations** | **int** |  | 
**share** | **float** |  | 
**rank** | **int** |  | [optional] 
**engines** | [**List[AmICitedPromptEngine]**](AmICitedPromptEngine.md) |  | 
**brands** | [**List[AmICitedPromptBrand]**](AmICitedPromptBrand.md) |  | [optional] [default to []]
**more_brands** | **int** |  | [optional] [default to 0]
**search_volume** | **int** |  | [optional] 
**freshness_sensitivity** | **int** |  | [optional] 
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] 
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_metric_row import AmICitedPromptMetricRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptMetricRow from a JSON string
am_i_cited_prompt_metric_row_instance = AmICitedPromptMetricRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptMetricRow.to_json())

# convert the object into a dict
am_i_cited_prompt_metric_row_dict = am_i_cited_prompt_metric_row_instance.to_dict()
# create an instance of AmICitedPromptMetricRow from a dict
am_i_cited_prompt_metric_row_from_dict = AmICitedPromptMetricRow.from_dict(am_i_cited_prompt_metric_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


