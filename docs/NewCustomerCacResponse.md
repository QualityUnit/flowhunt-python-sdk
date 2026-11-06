# NewCustomerCacResponse

State the attribution basis and currency for new-customer cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**attribution_basis** | **str** |  | 
**summary** | [**NewCustomerAcquisitionResponse**](NewCustomerAcquisitionResponse.md) |  | 
**days** | [**List[NewCustomerCacDayResponse]**](NewCustomerCacDayResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.new_customer_cac_response import NewCustomerCacResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NewCustomerCacResponse from a JSON string
new_customer_cac_response_instance = NewCustomerCacResponse.from_json(json)
# print the JSON string representation of the object
print(NewCustomerCacResponse.to_json())

# convert the object into a dict
new_customer_cac_response_dict = new_customer_cac_response_instance.to_dict()
# create an instance of NewCustomerCacResponse from a dict
new_customer_cac_response_from_dict = NewCustomerCacResponse.from_dict(new_customer_cac_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


