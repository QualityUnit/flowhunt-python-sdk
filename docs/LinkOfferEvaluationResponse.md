# LinkOfferEvaluationResponse

An offered source page and the priority pages it should point to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**source_summary** | **str** |  | [optional] 
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] 
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | 
**source_strength** | **float** | 0 weak to 1 strong | 
**suggestions** | [**List[AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema]**](AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.md) |  | 
**source_page** | [**LinkSiteSummarySchema**](LinkSiteSummarySchema.md) | Link summary of the offered page | [optional] 
**source_domain** | [**LinkSiteSummarySchema**](LinkSiteSummarySchema.md) | Link summary of the offering site | [optional] 
**insights_state** | [**SourceMetricsState**](SourceMetricsState.md) | State of the paid report: page and site summaries, content match | [optional] 
**content_read** | **bool** | The offered page&#39;s text is embedded | [optional] [default to False]
**content_complete** | **bool** | The offered page and every covered priority page are embedded | [optional] [default to False]
**content_matches** | [**List[LinkContentMatchSchema]**](LinkContentMatchSchema.md) |  | [optional] 
**source_labels** | [**LinkPageLabelsSchema**](LinkPageLabelsSchema.md) | Page type, format and intent; null until classified | [optional] 
**ai_citations** | [**LinkAiCitationsSchema**](LinkAiCitationsSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_offer_evaluation_response import LinkOfferEvaluationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkOfferEvaluationResponse from a JSON string
link_offer_evaluation_response_instance = LinkOfferEvaluationResponse.from_json(json)
# print the JSON string representation of the object
print(LinkOfferEvaluationResponse.to_json())

# convert the object into a dict
link_offer_evaluation_response_dict = link_offer_evaluation_response_instance.to_dict()
# create an instance of LinkOfferEvaluationResponse from a dict
link_offer_evaluation_response_from_dict = LinkOfferEvaluationResponse.from_dict(link_offer_evaluation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


