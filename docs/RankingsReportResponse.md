# RankingsReportResponse

One report for one split and period, exactly as the page shows it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | [**RankingsWeekResponse**](RankingsWeekResponse.md) |  | 
**report** | **str** |  | 
**tier** | **str** |  | 
**measures** | **str** |  | 
**engine** | **str** |  | 
**category** | **str** |  | 
**intent** | **str** |  | 
**period** | **str** |  | 
**data_from** | **date** |  | [optional] 
**data_to** | **date** |  | [optional] 
**available_weeks** | **int** |  | [optional] [default to 0]
**data** | **Dict[str, object]** | The report&#39;s payload: &#x60;status&#x60; (ok, not_enough_data or collecting_data), its totals and its ranked &#x60;rows&#x60;. | 
**license** | [**RankingsLicenseResponse**](RankingsLicenseResponse.md) |  | 

## Example

```python
from flowhunt.models.rankings_report_response import RankingsReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsReportResponse from a JSON string
rankings_report_response_instance = RankingsReportResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsReportResponse.to_json())

# convert the object into a dict
rankings_report_response_dict = rankings_report_response_instance.to_dict()
# create an instance of RankingsReportResponse from a dict
rankings_report_response_from_dict = RankingsReportResponse.from_dict(rankings_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


