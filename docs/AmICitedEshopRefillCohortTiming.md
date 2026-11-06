# AmICitedEshopRefillCohortTiming

Refill timing and second-order value for the acquired cohort.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entry_customers** | **int** |  | 
**refill_by_window** | [**Dict[str, AmICitedEshopRefillWindow]**](AmICitedEshopRefillWindow.md) |  | 
**average_days_to_second_order** | **float** |  | 
**second_order_value_micros** | **float** |  | 
**dominant_bucket** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_refill_cohort_timing import AmICitedEshopRefillCohortTiming

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRefillCohortTiming from a JSON string
am_i_cited_eshop_refill_cohort_timing_instance = AmICitedEshopRefillCohortTiming.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRefillCohortTiming.to_json())

# convert the object into a dict
am_i_cited_eshop_refill_cohort_timing_dict = am_i_cited_eshop_refill_cohort_timing_instance.to_dict()
# create an instance of AmICitedEshopRefillCohortTiming from a dict
am_i_cited_eshop_refill_cohort_timing_from_dict = AmICitedEshopRefillCohortTiming.from_dict(am_i_cited_eshop_refill_cohort_timing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


