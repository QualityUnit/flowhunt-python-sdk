# AmICitedUnifiedPaidResponse

One ads network's paid-keyword contribution, in one currency.  One entry per currency and never summed across them, so a workspace running two account currencies shows two lines rather than a total in neither.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**currency_code** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**conversions** | **float** |  | 
**conversions_value** | **float** |  | 
**average_cpc_micros** | **int** |  | 
**impression_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_unified_paid_response import AmICitedUnifiedPaidResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPaidResponse from a JSON string
am_i_cited_unified_paid_response_instance = AmICitedUnifiedPaidResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPaidResponse.to_json())

# convert the object into a dict
am_i_cited_unified_paid_response_dict = am_i_cited_unified_paid_response_instance.to_dict()
# create an instance of AmICitedUnifiedPaidResponse from a dict
am_i_cited_unified_paid_response_from_dict = AmICitedUnifiedPaidResponse.from_dict(am_i_cited_unified_paid_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


