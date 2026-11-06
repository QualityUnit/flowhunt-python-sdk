# CitationReportSummary

One previously generated report in the list (without the full payload).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**ok** | **bool** |  | 
**citation_readiness** | **float** |  | [optional] 
**updated_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.citation_report_summary import CitationReportSummary

# TODO update the JSON string below
json = "{}"
# create an instance of CitationReportSummary from a JSON string
citation_report_summary_instance = CitationReportSummary.from_json(json)
# print the JSON string representation of the object
print(CitationReportSummary.to_json())

# convert the object into a dict
citation_report_summary_dict = citation_report_summary_instance.to_dict()
# create an instance of CitationReportSummary from a dict
citation_report_summary_from_dict = CitationReportSummary.from_dict(citation_report_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


