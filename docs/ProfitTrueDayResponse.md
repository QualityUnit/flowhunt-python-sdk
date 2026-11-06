# ProfitTrueDayResponse

Report one day's spend returns against revenue, CM2, and CM3.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**meta_observed** | **bool** |  | 
**meta_spend_micros** | **int** |  | 
**realized_net_revenue_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**cm3_micros** | **int** |  | 
**revenue_roas** | **float** |  | 
**cm2_roas** | **float** |  | 
**cm3_roas** | **float** |  | 
**contribution_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.profit_true_day_response import ProfitTrueDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProfitTrueDayResponse from a JSON string
profit_true_day_response_instance = ProfitTrueDayResponse.from_json(json)
# print the JSON string representation of the object
print(ProfitTrueDayResponse.to_json())

# convert the object into a dict
profit_true_day_response_dict = profit_true_day_response_instance.to_dict()
# create an instance of ProfitTrueDayResponse from a dict
profit_true_day_response_from_dict = ProfitTrueDayResponse.from_dict(profit_true_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


