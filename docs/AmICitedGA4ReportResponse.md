# AmICitedGA4ReportResponse

Common report state plus one report's typed row payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**has_data** | **bool** |  | 
**metadata** | [**AmICitedGA4ReportMetadataResponse**](AmICitedGA4ReportMetadataResponse.md) |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | 
**items** | [**List[AmICitedGA4ReportResponseItemsInner]**](AmICitedGA4ReportResponseItemsInner.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_report_response import AmICitedGA4ReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4ReportResponse from a JSON string
am_i_cited_ga4_report_response_instance = AmICitedGA4ReportResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4ReportResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_report_response_dict = am_i_cited_ga4_report_response_instance.to_dict()
# create an instance of AmICitedGA4ReportResponse from a dict
am_i_cited_ga4_report_response_from_dict = AmICitedGA4ReportResponse.from_dict(am_i_cited_ga4_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


