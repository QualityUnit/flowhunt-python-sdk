# CruxDashboardSummaryResponse

Response for the dashboard CrUX summary endpoint; homepage is null when no data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**homepage** | [**CruxHomepageSummary**](CruxHomepageSummary.md) |  | [optional] 

## Example

```python
from flowhunt.models.crux_dashboard_summary_response import CruxDashboardSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxDashboardSummaryResponse from a JSON string
crux_dashboard_summary_response_instance = CruxDashboardSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(CruxDashboardSummaryResponse.to_json())

# convert the object into a dict
crux_dashboard_summary_response_dict = crux_dashboard_summary_response_instance.to_dict()
# create an instance of CruxDashboardSummaryResponse from a dict
crux_dashboard_summary_response_from_dict = CruxDashboardSummaryResponse.from_dict(crux_dashboard_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


