# AmICitedReportDateRangeResponse

The inclusive window a report was read over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.am_i_cited_report_date_range_response import AmICitedReportDateRangeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportDateRangeResponse from a JSON string
am_i_cited_report_date_range_response_instance = AmICitedReportDateRangeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportDateRangeResponse.to_json())

# convert the object into a dict
am_i_cited_report_date_range_response_dict = am_i_cited_report_date_range_response_instance.to_dict()
# create an instance of AmICitedReportDateRangeResponse from a dict
am_i_cited_report_date_range_response_from_dict = AmICitedReportDateRangeResponse.from_dict(am_i_cited_report_date_range_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


