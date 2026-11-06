# CreditDailyFlowChartResponse

Per-flow stacked chart data for ChatBot Message cost over time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**per_day** | [**List[CreditDailyFlowChartDataRow]**](CreditDailyFlowChartDataRow.md) | List of per-day per-flow cost rows | 
**flows** | **List[str]** | Flow IDs present in the data, ordered by total cost descending | 

## Example

```python
from flowhunt.models.credit_daily_flow_chart_response import CreditDailyFlowChartResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CreditDailyFlowChartResponse from a JSON string
credit_daily_flow_chart_response_instance = CreditDailyFlowChartResponse.from_json(json)
# print the JSON string representation of the object
print(CreditDailyFlowChartResponse.to_json())

# convert the object into a dict
credit_daily_flow_chart_response_dict = credit_daily_flow_chart_response_instance.to_dict()
# create an instance of CreditDailyFlowChartResponse from a dict
credit_daily_flow_chart_response_from_dict = CreditDailyFlowChartResponse.from_dict(credit_daily_flow_chart_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


