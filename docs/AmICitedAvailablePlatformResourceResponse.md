# AmICitedAvailablePlatformResourceResponse

One selectable resource returned by a live platform client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**integration_id** | **str** |  | 
**external_account_id** | **str** |  | [optional] 
**external_property** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**group** | **str** |  | [optional] 
**spend_micros_30d** | **int** |  | [optional] 
**currency_code** | **str** |  | [optional] 
**export_available** | **bool** |  | [optional] 
**export_error** | **str** |  | [optional] 
**hosting_available** | **bool** |  | [optional] 
**hosting_service_account** | **str** |  | [optional] 
**ga4_account_id** | **str** |  | [optional] 
**connected_domains** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_available_platform_resource_response import AmICitedAvailablePlatformResourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAvailablePlatformResourceResponse from a JSON string
am_i_cited_available_platform_resource_response_instance = AmICitedAvailablePlatformResourceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAvailablePlatformResourceResponse.to_json())

# convert the object into a dict
am_i_cited_available_platform_resource_response_dict = am_i_cited_available_platform_resource_response_instance.to_dict()
# create an instance of AmICitedAvailablePlatformResourceResponse from a dict
am_i_cited_available_platform_resource_response_from_dict = AmICitedAvailablePlatformResourceResponse.from_dict(am_i_cited_available_platform_resource_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


