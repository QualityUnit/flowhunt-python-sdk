# LinkedInCampaignGroupRowResponse

Carry one ranked LinkedIn campaign group's delivery totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**conversions** | **float** |  | 
**conversion_value_micros** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**spend_share** | **float** |  | 
**first_day** | **date** |  | 
**last_day** | **date** |  | 
**comparison** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_campaign_group_row_response import LinkedInCampaignGroupRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCampaignGroupRowResponse from a JSON string
linked_in_campaign_group_row_response_instance = LinkedInCampaignGroupRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCampaignGroupRowResponse.to_json())

# convert the object into a dict
linked_in_campaign_group_row_response_dict = linked_in_campaign_group_row_response_instance.to_dict()
# create an instance of LinkedInCampaignGroupRowResponse from a dict
linked_in_campaign_group_row_response_from_dict = LinkedInCampaignGroupRowResponse.from_dict(linked_in_campaign_group_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


