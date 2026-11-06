# AmICitedEshopSegmentBaseline

The same segment over the comparison window.  Only the figures the plan compares. Null throughout when the reader turned comparison off, and absent for a segment nobody ordered from in that window — which is a fact about the period, not a zero.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | **int** |  | 
**repeat_customers** | **int** |  | 
**monetary_micros** | **int** |  | 
**average_gap_days** | **float** |  | 
**revenue_per_customer_micros** | **float** |  | 
**repeat_rate** | **float** |  | 
**expected_value_micros** | **float** |  | 
**reachable_customers** | **int** |  | 
**reachability_known_customers** | **int** |  | 
**reachability_rate** | **float** |  | 
**priority_value_micros** | **float** | Existing revenue-based expected value adjusted by the share of segment members with a known usable email. | 
**priority_rank** | **int** |  | 
**priority_status** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_baseline import AmICitedEshopSegmentBaseline

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentBaseline from a JSON string
am_i_cited_eshop_segment_baseline_instance = AmICitedEshopSegmentBaseline.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentBaseline.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_baseline_dict = am_i_cited_eshop_segment_baseline_instance.to_dict()
# create an instance of AmICitedEshopSegmentBaseline from a dict
am_i_cited_eshop_segment_baseline_from_dict = AmICitedEshopSegmentBaseline.from_dict(am_i_cited_eshop_segment_baseline_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


