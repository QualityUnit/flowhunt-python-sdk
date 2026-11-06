# LinkedInCreativeRowResponse

Carry one creative and its decay signals.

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
**creative_id** | **str** |  | 
**creative_name** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**group_id** | **str** |  | 
**group_name** | **str** |  | 
**landing_click_share** | **float** |  | 
**spend_share** | **float** |  | 
**first_day** | **date** |  | 
**last_day** | **date** |  | 
**days_active** | **int** |  | 
**baseline_ctr** | **float** |  | 
**trailing_ctr** | **float** |  | 
**ctr_decay** | **float** |  | 
**trailing_cpc_micros** | **float** |  | 
**baseline_cpc_micros** | **float** |  | 
**cpc_change** | **float** |  | 
**fatigue** | **str** |  | 
**comparison** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_creative_row_response import LinkedInCreativeRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCreativeRowResponse from a JSON string
linked_in_creative_row_response_instance = LinkedInCreativeRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCreativeRowResponse.to_json())

# convert the object into a dict
linked_in_creative_row_response_dict = linked_in_creative_row_response_instance.to_dict()
# create an instance of LinkedInCreativeRowResponse from a dict
linked_in_creative_row_response_from_dict = LinkedInCreativeRowResponse.from_dict(linked_in_creative_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


