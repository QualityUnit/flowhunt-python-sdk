# AmICitedEshopSegmentPlan

One segment: what it is worth, and when to contact it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segment** | **str** |  | 
**customers** | **int** |  | 
**repeat_customers** | **int** |  | 
**orders** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**average_gap_days** | **float** | Median days between orders over this segment&#39;s repeat visits in the window, each measured back to the visit before it wherever that fell. Orders on one day are one visit. Null where no customer in the segment placed a repeat order in the window. | 
**revenue_per_customer_micros** | **float** |  | 
**repeat_rate** | **float** |  | 
**timing_rule_days** | **int** | Null when the segment has no repeat buyers to learn from. | 
**expected_value_micros** | **float** |  | 
**reachable_customers** | **int** |  | 
**reachability_known_customers** | **int** |  | 
**reachability_rate** | **float** |  | 
**priority_value_micros** | **float** | Existing revenue-based expected value adjusted by the share of segment members with a known usable email. | 
**priority_rank** | **int** |  | 
**priority_status** | **str** |  | 
**previous** | [**AmICitedEshopSegmentBaseline**](AmICitedEshopSegmentBaseline.md) | The same segment over the comparison window, or null when comparison is off or nobody in it ordered then. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_plan import AmICitedEshopSegmentPlan

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentPlan from a JSON string
am_i_cited_eshop_segment_plan_instance = AmICitedEshopSegmentPlan.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentPlan.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_plan_dict = am_i_cited_eshop_segment_plan_instance.to_dict()
# create an instance of AmICitedEshopSegmentPlan from a dict
am_i_cited_eshop_segment_plan_from_dict = AmICitedEshopSegmentPlan.from_dict(am_i_cited_eshop_segment_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


