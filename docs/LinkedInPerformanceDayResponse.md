# LinkedInPerformanceDayResponse

Carry one day's LinkedIn spend and delivery.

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
**var_date** | **date** |  | 

## Example

```python
from flowhunt.models.linked_in_performance_day_response import LinkedInPerformanceDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInPerformanceDayResponse from a JSON string
linked_in_performance_day_response_instance = LinkedInPerformanceDayResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInPerformanceDayResponse.to_json())

# convert the object into a dict
linked_in_performance_day_response_dict = linked_in_performance_day_response_instance.to_dict()
# create an instance of LinkedInPerformanceDayResponse from a dict
linked_in_performance_day_response_from_dict = LinkedInPerformanceDayResponse.from_dict(linked_in_performance_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


