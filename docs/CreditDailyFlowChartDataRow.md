# CreditDailyFlowChartDataRow

One day's ChatBot-Message cost split per flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | Date in YYYY-MM-DD format | 
**flows** | **Dict[str, int]** | Dictionary of flow_id to total ChatBot Message amount that day | 

## Example

```python
from flowhunt.models.credit_daily_flow_chart_data_row import CreditDailyFlowChartDataRow

# TODO update the JSON string below
json = "{}"
# create an instance of CreditDailyFlowChartDataRow from a JSON string
credit_daily_flow_chart_data_row_instance = CreditDailyFlowChartDataRow.from_json(json)
# print the JSON string representation of the object
print(CreditDailyFlowChartDataRow.to_json())

# convert the object into a dict
credit_daily_flow_chart_data_row_dict = credit_daily_flow_chart_data_row_instance.to_dict()
# create an instance of CreditDailyFlowChartDataRow from a dict
credit_daily_flow_chart_data_row_from_dict = CreditDailyFlowChartDataRow.from_dict(credit_daily_flow_chart_data_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


