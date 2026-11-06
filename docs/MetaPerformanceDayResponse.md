# MetaPerformanceDayResponse

Carry one day of Meta delivery.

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
from flowhunt.models.meta_performance_day_response import MetaPerformanceDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaPerformanceDayResponse from a JSON string
meta_performance_day_response_instance = MetaPerformanceDayResponse.from_json(json)
# print the JSON string representation of the object
print(MetaPerformanceDayResponse.to_json())

# convert the object into a dict
meta_performance_day_response_dict = meta_performance_day_response_instance.to_dict()
# create an instance of MetaPerformanceDayResponse from a dict
meta_performance_day_response_from_dict = MetaPerformanceDayResponse.from_dict(meta_performance_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


