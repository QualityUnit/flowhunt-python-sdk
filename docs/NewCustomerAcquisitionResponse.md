# NewCustomerAcquisitionResponse

Measure Meta spend against customers first observed by the shop.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meta_spend_micros** | **int** |  | 
**new_customers** | **int** |  | 
**cac_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.new_customer_acquisition_response import NewCustomerAcquisitionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NewCustomerAcquisitionResponse from a JSON string
new_customer_acquisition_response_instance = NewCustomerAcquisitionResponse.from_json(json)
# print the JSON string representation of the object
print(NewCustomerAcquisitionResponse.to_json())

# convert the object into a dict
new_customer_acquisition_response_dict = new_customer_acquisition_response_instance.to_dict()
# create an instance of NewCustomerAcquisitionResponse from a dict
new_customer_acquisition_response_from_dict = NewCustomerAcquisitionResponse.from_dict(new_customer_acquisition_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


