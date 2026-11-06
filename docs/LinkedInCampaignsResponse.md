# LinkedInCampaignsResponse

Carry ranked LinkedIn campaign delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**rows** | [**List[LinkedInCampaignRowResponse]**](LinkedInCampaignRowResponse.md) |  | 
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_campaigns_response import LinkedInCampaignsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCampaignsResponse from a JSON string
linked_in_campaigns_response_instance = LinkedInCampaignsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCampaignsResponse.to_json())

# convert the object into a dict
linked_in_campaigns_response_dict = linked_in_campaigns_response_instance.to_dict()
# create an instance of LinkedInCampaignsResponse from a dict
linked_in_campaigns_response_from_dict = LinkedInCampaignsResponse.from_dict(linked_in_campaigns_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


