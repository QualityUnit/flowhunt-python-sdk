# AmICitedPromptResponseRun

One scraped answer for a (prompt, provider) at a point in time, with the sources cited and brands mentioned in that specific run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **str** |  | 
**provider** | **str** |  | 
**run_at** | **str** |  | [optional] 
**answer** | **str** |  | 
**sources** | [**List[AmICitedPromptDetailSource]**](AmICitedPromptDetailSource.md) |  | [optional] [default to []]
**brands** | [**List[AmICitedPromptDetailBrand]**](AmICitedPromptDetailBrand.md) |  | [optional] [default to []]
**ads** | [**List[AmICitedResponseAd]**](AmICitedResponseAd.md) |  | [optional] 
**products** | [**List[AmICitedResponseProduct]**](AmICitedResponseProduct.md) |  | [optional] 
**serp_features** | [**AmICitedSerpFeatures**](AmICitedSerpFeatures.md) |  | [optional] 
**collector** | **str** | Who collected this answer: &#39;desktop&#39; for AmICited Desktop on the user&#39;s computer, null for AmICited&#39;s own scrapers. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_response_run import AmICitedPromptResponseRun

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptResponseRun from a JSON string
am_i_cited_prompt_response_run_instance = AmICitedPromptResponseRun.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptResponseRun.to_json())

# convert the object into a dict
am_i_cited_prompt_response_run_dict = am_i_cited_prompt_response_run_instance.to_dict()
# create an instance of AmICitedPromptResponseRun from a dict
am_i_cited_prompt_response_run_from_dict = AmICitedPromptResponseRun.from_dict(am_i_cited_prompt_response_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


