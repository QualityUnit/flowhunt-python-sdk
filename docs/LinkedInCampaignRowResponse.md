# LinkedInCampaignRowResponse

Carry one LinkedIn campaign and its group.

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
**group_id** | **str** |  | 
**group_name** | **str** |  | 
**landing_click_share** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_campaign_row_response import LinkedInCampaignRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCampaignRowResponse from a JSON string
linked_in_campaign_row_response_instance = LinkedInCampaignRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCampaignRowResponse.to_json())

# convert the object into a dict
linked_in_campaign_row_response_dict = linked_in_campaign_row_response_instance.to_dict()
# create an instance of LinkedInCampaignRowResponse from a dict
linked_in_campaign_row_response_from_dict = LinkedInCampaignRowResponse.from_dict(linked_in_campaign_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


