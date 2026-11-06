# LinkedInConversionsDayResponse

Carry one day's LinkedIn conversion performance.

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
**var_date** | **date** |  | 

## Example

```python
from flowhunt.models.linked_in_conversions_day_response import LinkedInConversionsDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInConversionsDayResponse from a JSON string
linked_in_conversions_day_response_instance = LinkedInConversionsDayResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInConversionsDayResponse.to_json())

# convert the object into a dict
linked_in_conversions_day_response_dict = linked_in_conversions_day_response_instance.to_dict()
# create an instance of LinkedInConversionsDayResponse from a dict
linked_in_conversions_day_response_from_dict = LinkedInConversionsDayResponse.from_dict(linked_in_conversions_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


