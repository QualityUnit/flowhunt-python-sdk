# LinkedInCampaignGroupsResponse

Carry ranked campaign groups and their selected-window totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**rows** | [**List[LinkedInCampaignGroupRowResponse]**](LinkedInCampaignGroupRowResponse.md) |  | 
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_campaign_groups_response import LinkedInCampaignGroupsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCampaignGroupsResponse from a JSON string
linked_in_campaign_groups_response_instance = LinkedInCampaignGroupsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCampaignGroupsResponse.to_json())

# convert the object into a dict
linked_in_campaign_groups_response_dict = linked_in_campaign_groups_response_instance.to_dict()
# create an instance of LinkedInCampaignGroupsResponse from a dict
linked_in_campaign_groups_response_from_dict = LinkedInCampaignGroupsResponse.from_dict(linked_in_campaign_groups_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


