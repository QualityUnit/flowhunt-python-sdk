# CitationReportListResponse

Previously generated Compare-any-URL reports for a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reports** | [**List[CitationReportSummary]**](CitationReportSummary.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.citation_report_list_response import CitationReportListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CitationReportListResponse from a JSON string
citation_report_list_response_instance = CitationReportListResponse.from_json(json)
# print the JSON string representation of the object
print(CitationReportListResponse.to_json())

# convert the object into a dict
citation_report_list_response_dict = citation_report_list_response_instance.to_dict()
# create an instance of CitationReportListResponse from a dict
citation_report_list_response_from_dict = CitationReportListResponse.from_dict(citation_report_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


