# NewCustomerCacDayResponse

Report daily spend and first-purchase customers without causal attribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**meta_observed** | **bool** |  | 
**meta_spend_micros** | **int** |  | 
**new_customers** | **int** |  | 
**cac_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.new_customer_cac_day_response import NewCustomerCacDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NewCustomerCacDayResponse from a JSON string
new_customer_cac_day_response_instance = NewCustomerCacDayResponse.from_json(json)
# print the JSON string representation of the object
print(NewCustomerCacDayResponse.to_json())

# convert the object into a dict
new_customer_cac_day_response_dict = new_customer_cac_day_response_instance.to_dict()
# create an instance of NewCustomerCacDayResponse from a dict
new_customer_cac_day_response_from_dict = NewCustomerCacDayResponse.from_dict(new_customer_cac_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


