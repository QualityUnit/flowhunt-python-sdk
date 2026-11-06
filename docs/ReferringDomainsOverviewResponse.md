# ReferringDomainsOverviewResponse

Serialize authority totals and monthly history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**current** | **int** |  | [optional] 
**previous** | **int** |  | [optional] 
**delta_percent** | **float** |  | [optional] 
**monthly** | [**List[DailyValueResponse]**](DailyValueResponse.md) |  | [optional] 
**authority_score** | **int** |  | [optional] 
**authority_snapshot_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.referring_domains_overview_response import ReferringDomainsOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReferringDomainsOverviewResponse from a JSON string
referring_domains_overview_response_instance = ReferringDomainsOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(ReferringDomainsOverviewResponse.to_json())

# convert the object into a dict
referring_domains_overview_response_dict = referring_domains_overview_response_instance.to_dict()
# create an instance of ReferringDomainsOverviewResponse from a dict
referring_domains_overview_response_from_dict = ReferringDomainsOverviewResponse.from_dict(referring_domains_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


