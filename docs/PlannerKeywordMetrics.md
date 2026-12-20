# PlannerKeywordMetrics

Google's demand estimate for one keyword in one market.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**close_variants** | **List[str]** |  | [optional] 
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | 
**avg_monthly_searches** | **int** |  | [optional] 
**monthly_searches** | [**List[PlannerMonth]**](PlannerMonth.md) |  | [optional] 
**competition** | **str** |  | [optional] 
**competition_index** | **int** |  | [optional] 
**low_top_of_page_bid_micros** | **int** |  | [optional] 
**high_top_of_page_bid_micros** | **int** |  | [optional] 
**average_cpc_micros** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.planner_keyword_metrics import PlannerKeywordMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of PlannerKeywordMetrics from a JSON string
planner_keyword_metrics_instance = PlannerKeywordMetrics.from_json(json)
# print the JSON string representation of the object
print(PlannerKeywordMetrics.to_json())

# convert the object into a dict
planner_keyword_metrics_dict = planner_keyword_metrics_instance.to_dict()
# create an instance of PlannerKeywordMetrics from a dict
planner_keyword_metrics_from_dict = PlannerKeywordMetrics.from_dict(planner_keyword_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


