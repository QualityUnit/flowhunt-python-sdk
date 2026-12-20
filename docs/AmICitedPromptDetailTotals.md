# AmICitedPromptDetailTotals

Aggregate totals across all engine responses for one prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**visibility** | **float** |  | 
**avg_position** | **float** |  | [optional] 
**citations** | **int** |  | 
**engines_cited** | **int** |  | 
**engines_ran** | **int** |  | 
**engines_missing** | **int** |  | [optional] [default to 0]
**last_refreshed** | **str** |  | [optional] 
**ad_responses** | **int** |  | [optional] [default to 0]
**ad_runs** | **int** |  | [optional] 
**ad_response_share** | **float** |  | [optional] [default to 0.0]
**ads** | **int** |  | [optional] [default to 0]
**product_responses** | **int** |  | [optional] [default to 0]
**products** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_totals import AmICitedPromptDetailTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailTotals from a JSON string
am_i_cited_prompt_detail_totals_instance = AmICitedPromptDetailTotals.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailTotals.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_totals_dict = am_i_cited_prompt_detail_totals_instance.to_dict()
# create an instance of AmICitedPromptDetailTotals from a dict
am_i_cited_prompt_detail_totals_from_dict = AmICitedPromptDetailTotals.from_dict(am_i_cited_prompt_detail_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


