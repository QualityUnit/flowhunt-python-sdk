# RankingsMetaResponse

Everything a page needs before it asks for a report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | [**RankingsWeekResponse**](RankingsWeekResponse.md) |  | 
**weeks** | **List[str]** | Published weeks, newest first. | 
**engines** | [**List[RankingsEngineResponse]**](RankingsEngineResponse.md) |  | 
**periods** | **List[str]** |  | 
**default_period** | **str** |  | 
**reports** | [**List[RankingsReportInfoResponse]**](RankingsReportInfoResponse.md) |  | 
**thresholds** | **Dict[str, float]** |  | 
**license** | [**RankingsLicenseResponse**](RankingsLicenseResponse.md) |  | 

## Example

```python
from flowhunt.models.rankings_meta_response import RankingsMetaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsMetaResponse from a JSON string
rankings_meta_response_instance = RankingsMetaResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsMetaResponse.to_json())

# convert the object into a dict
rankings_meta_response_dict = rankings_meta_response_instance.to_dict()
# create an instance of RankingsMetaResponse from a dict
rankings_meta_response_from_dict = RankingsMetaResponse.from_dict(rankings_meta_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


