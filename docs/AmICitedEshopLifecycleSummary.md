# AmICitedEshopLifecycleSummary

Platform-neutral order milestone coverage, counts, and timings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**AmICitedEshopFactCoverage**](AmICitedEshopFactCoverage.md) |  | 
**paid_events** | **int** |  | 
**invoiced_events** | **int** |  | 
**fulfilled_events** | **int** |  | 
**shipped_events** | **int** |  | 
**delivered_events** | **int** |  | 
**cancelled_events** | **int** |  | 
**refunded_events** | **int** |  | 
**returned_events** | **int** |  | 
**paid_to_ship_median_seconds** | **int** |  | 
**paid_to_ship_p90_seconds** | **int** |  | 
**order_to_fulfill_median_seconds** | **int** |  | 
**order_to_fulfill_p90_seconds** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_lifecycle_summary import AmICitedEshopLifecycleSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLifecycleSummary from a JSON string
am_i_cited_eshop_lifecycle_summary_instance = AmICitedEshopLifecycleSummary.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLifecycleSummary.to_json())

# convert the object into a dict
am_i_cited_eshop_lifecycle_summary_dict = am_i_cited_eshop_lifecycle_summary_instance.to_dict()
# create an instance of AmICitedEshopLifecycleSummary from a dict
am_i_cited_eshop_lifecycle_summary_from_dict = AmICitedEshopLifecycleSummary.from_dict(am_i_cited_eshop_lifecycle_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


