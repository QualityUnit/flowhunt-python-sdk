# AmICitedUnifiedPagePaidResponse

One ads network's measured page contribution with per-currency spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**spend** | [**List[AmICitedUnifiedPageMoneyResponse]**](AmICitedUnifiedPageMoneyResponse.md) |  | [optional] 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**conversions** | **float** |  | 
**average_cpc_micros** | **int** |  | [optional] 
**ad_groups** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_page_paid_response import AmICitedUnifiedPagePaidResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPagePaidResponse from a JSON string
am_i_cited_unified_page_paid_response_instance = AmICitedUnifiedPagePaidResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPagePaidResponse.to_json())

# convert the object into a dict
am_i_cited_unified_page_paid_response_dict = am_i_cited_unified_page_paid_response_instance.to_dict()
# create an instance of AmICitedUnifiedPagePaidResponse from a dict
am_i_cited_unified_page_paid_response_from_dict = AmICitedUnifiedPagePaidResponse.from_dict(am_i_cited_unified_page_paid_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


