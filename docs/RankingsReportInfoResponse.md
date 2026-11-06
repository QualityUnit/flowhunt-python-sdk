# RankingsReportInfoResponse

What one report measures and how it can be split.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report** | **str** |  | 
**tier** | **str** | corpus: all tracked answers. | 
**splits** | **List[str]** |  | 
**measures** | **str** |  | 
**periods** | **List[str]** |  | 

## Example

```python
from flowhunt.models.rankings_report_info_response import RankingsReportInfoResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsReportInfoResponse from a JSON string
rankings_report_info_response_instance = RankingsReportInfoResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsReportInfoResponse.to_json())

# convert the object into a dict
rankings_report_info_response_dict = rankings_report_info_response_instance.to_dict()
# create an instance of RankingsReportInfoResponse from a dict
rankings_report_info_response_from_dict = RankingsReportInfoResponse.from_dict(rankings_report_info_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


