# AmICitedPromptDetailResponseEntry

One engine's full answer and extracted mentions for a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 
**ran** | **bool** |  | 
**cited** | **bool** |  | 
**position** | **int** |  | [optional] 
**run_at** | **str** |  | [optional] 
**answer** | **str** |  | 
**brands** | [**List[AmICitedPromptDetailBrand]**](AmICitedPromptDetailBrand.md) |  | 
**sources** | [**List[AmICitedPromptDetailSource]**](AmICitedPromptDetailSource.md) |  | 
**ads** | [**List[AmICitedResponseAd]**](AmICitedResponseAd.md) |  | [optional] 
**products** | [**List[AmICitedResponseProduct]**](AmICitedResponseProduct.md) |  | [optional] 
**serp_features** | [**AmICitedSerpFeatures**](AmICitedSerpFeatures.md) |  | [optional] 
**collector** | **str** | Who collected this answer: &#39;desktop&#39; for AmICited Desktop on the user&#39;s computer, null for AmICited&#39;s own scrapers. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_response_entry import AmICitedPromptDetailResponseEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailResponseEntry from a JSON string
am_i_cited_prompt_detail_response_entry_instance = AmICitedPromptDetailResponseEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailResponseEntry.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_response_entry_dict = am_i_cited_prompt_detail_response_entry_instance.to_dict()
# create an instance of AmICitedPromptDetailResponseEntry from a dict
am_i_cited_prompt_detail_response_entry_from_dict = AmICitedPromptDetailResponseEntry.from_dict(am_i_cited_prompt_detail_response_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


