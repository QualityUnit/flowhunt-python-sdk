# LinkedInConversionsGroupResponse

Carry one campaign group's LinkedIn conversion performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**conversion_value_micros** | **int** |  | 
**conversion_rate** | **float** |  | 
**cpa_micros** | **float** |  | 
**platform_roas** | **float** |  | 
**post_click_conversions** | **float** |  | 
**post_view_conversions** | **float** |  | 
**view_share** | **float** |  | 
**lead_form_opens** | **int** |  | 
**leads** | **int** |  | 
**qualified_leads** | **int** |  | 
**open_rate** | **float** |  | 
**completion_rate** | **float** |  | 
**cpl_micros** | **float** |  | 
**cost_per_qualified_lead_micros** | **float** |  | 
**qualified_share** | **float** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**conversion_share** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_conversions_group_response import LinkedInConversionsGroupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInConversionsGroupResponse from a JSON string
linked_in_conversions_group_response_instance = LinkedInConversionsGroupResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInConversionsGroupResponse.to_json())

# convert the object into a dict
linked_in_conversions_group_response_dict = linked_in_conversions_group_response_instance.to_dict()
# create an instance of LinkedInConversionsGroupResponse from a dict
linked_in_conversions_group_response_from_dict = LinkedInConversionsGroupResponse.from_dict(linked_in_conversions_group_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


