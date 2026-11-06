# AmICitedGA4ReportMetadataResponse

Displayable provenance for every GA4 report header.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** |  | 
**lookback_days** | **int** |  | 
**rule_generation_id** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_report_metadata_response import AmICitedGA4ReportMetadataResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4ReportMetadataResponse from a JSON string
am_i_cited_ga4_report_metadata_response_instance = AmICitedGA4ReportMetadataResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4ReportMetadataResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_report_metadata_response_dict = am_i_cited_ga4_report_metadata_response_instance.to_dict()
# create an instance of AmICitedGA4ReportMetadataResponse from a dict
am_i_cited_ga4_report_metadata_response_from_dict = AmICitedGA4ReportMetadataResponse.from_dict(am_i_cited_ga4_report_metadata_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


