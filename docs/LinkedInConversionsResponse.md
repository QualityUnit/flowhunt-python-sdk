# LinkedInConversionsResponse

Carry conversion tracking state and selected-window performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**conversions_tracked** | **bool** |  | 
**leads_tracked** | **bool** |  | 
**conversion_split_tracked** | **bool** |  | 
**days** | [**List[LinkedInConversionsDayResponse]**](LinkedInConversionsDayResponse.md) |  | 
**groups** | [**List[LinkedInConversionsGroupResponse]**](LinkedInConversionsGroupResponse.md) |  | 
**totals** | [**LinkedInConversionsMetricsResponse**](LinkedInConversionsMetricsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_conversions_response import LinkedInConversionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInConversionsResponse from a JSON string
linked_in_conversions_response_instance = LinkedInConversionsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInConversionsResponse.to_json())

# convert the object into a dict
linked_in_conversions_response_dict = linked_in_conversions_response_instance.to_dict()
# create an instance of LinkedInConversionsResponse from a dict
linked_in_conversions_response_from_dict = LinkedInConversionsResponse.from_dict(linked_in_conversions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


