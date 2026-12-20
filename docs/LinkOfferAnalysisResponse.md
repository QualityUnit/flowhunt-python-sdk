# LinkOfferAnalysisResponse

The state of the offered page's ranking lookup and report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] 
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | 
**insights_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_offer_analysis_response import LinkOfferAnalysisResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkOfferAnalysisResponse from a JSON string
link_offer_analysis_response_instance = LinkOfferAnalysisResponse.from_json(json)
# print the JSON string representation of the object
print(LinkOfferAnalysisResponse.to_json())

# convert the object into a dict
link_offer_analysis_response_dict = link_offer_analysis_response_instance.to_dict()
# create an instance of LinkOfferAnalysisResponse from a dict
link_offer_analysis_response_from_dict = LinkOfferAnalysisResponse.from_dict(link_offer_analysis_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


