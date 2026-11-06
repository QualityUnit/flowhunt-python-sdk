# AmICitedEshopMetricResponse

One value, its baseline, what it means, and its owning report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**name** | **str** |  | 
**value** | [**Value**](Value.md) |  | 
**previous_value** | [**PreviousValue**](PreviousValue.md) |  | 
**format_type** | **str** |  | 
**source_report** | **str** |  | 
**source_route** | **str** |  | 
**definition** | **str** |  | 
**formula** | **str** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_metric_response import AmICitedEshopMetricResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMetricResponse from a JSON string
am_i_cited_eshop_metric_response_instance = AmICitedEshopMetricResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMetricResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_metric_response_dict = am_i_cited_eshop_metric_response_instance.to_dict()
# create an instance of AmICitedEshopMetricResponse from a dict
am_i_cited_eshop_metric_response_from_dict = AmICitedEshopMetricResponse.from_dict(am_i_cited_eshop_metric_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


