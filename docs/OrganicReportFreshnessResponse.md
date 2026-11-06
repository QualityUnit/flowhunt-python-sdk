# OrganicReportFreshnessResponse

Describe requested and published date windows for an organic report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible_cutoff** | **date** |  | [optional] 
**expected_delay_days** | **int** |  | [optional] 
**published_through** | **date** |  | [optional] 
**requested_start** | **date** |  | 
**requested_end** | **date** |  | 
**effective_start** | **date** |  | [optional] 
**effective_end** | **date** |  | [optional] 
**requested_comparison_start** | **date** |  | [optional] 
**requested_comparison_end** | **date** |  | [optional] 
**effective_comparison_start** | **date** |  | [optional] 
**effective_comparison_end** | **date** |  | [optional] 
**available** | **bool** |  | 
**truncated** | **bool** |  | 

## Example

```python
from flowhunt.models.organic_report_freshness_response import OrganicReportFreshnessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrganicReportFreshnessResponse from a JSON string
organic_report_freshness_response_instance = OrganicReportFreshnessResponse.from_json(json)
# print the JSON string representation of the object
print(OrganicReportFreshnessResponse.to_json())

# convert the object into a dict
organic_report_freshness_response_dict = organic_report_freshness_response_instance.to_dict()
# create an instance of OrganicReportFreshnessResponse from a dict
organic_report_freshness_response_from_dict = OrganicReportFreshnessResponse.from_dict(organic_report_freshness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


