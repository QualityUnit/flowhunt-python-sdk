# LinkedInCreativesResponse

Carry ranked LinkedIn creative delivery and fatigue signals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**baseline_days** | **int** |  | 
**trailing_days** | **int** |  | 
**rows** | [**List[LinkedInCreativeRowResponse]**](LinkedInCreativeRowResponse.md) |  | 
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_creatives_response import LinkedInCreativesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCreativesResponse from a JSON string
linked_in_creatives_response_instance = LinkedInCreativesResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCreativesResponse.to_json())

# convert the object into a dict
linked_in_creatives_response_dict = linked_in_creatives_response_instance.to_dict()
# create an instance of LinkedInCreativesResponse from a dict
linked_in_creatives_response_from_dict = LinkedInCreativesResponse.from_dict(linked_in_creatives_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


