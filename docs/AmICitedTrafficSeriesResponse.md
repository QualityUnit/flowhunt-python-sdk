# AmICitedTrafficSeriesResponse

Every daily figure the traffic reports are counted in.  One series per report rather than one shared line: a card showing clicks above a report about how many keywords rank says nothing about what that report is for, and nine such cards read as nine copies of one number.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct keywords that ranked that day. | 
**striking_distance** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Keywords inside the striking-distance band, counted with the same bounds the report itself uses. | 
**top_3** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Keywords ranking at position 3 or better. Cumulative, so a keyword at 2 is counted here and in every wider band -- disjoint bands would dip when a keyword improved out of one into the next. | 
**top_10** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**top_20** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**top_100** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**clicks** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**impressions** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**ai_search_impressions** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Impressions of the searches carrying a &#x60;site:&#x60; operator, which is how an assistant&#39;s fan-out reaches Search Console. The AI searches card&#39;s own figure: impressions rather than a keyword count, because a model reads those results instead of clicking them. Empty on a page-scoped read, which cannot answer it. | 
**pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that ranked that day. The mart holds a page because an engine showed it, so this is the pages that took impressions. | 
**click_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one organic click that day. The subset of &#x60;pages&#x60; a reader means by traffic, and much the smaller of the two. | 
**directories** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct directories that ranked that day. Organic only: a directory is derived from the page on the organic write path and no paid row carries one. | 
**paid_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct pages the ads platforms served an impression for that day. | 
**paid_click_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one paid click that day, the paid counterpart of &#x60;click_pages&#x60;. | 
**paid_keywords** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**paid_clicks** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**sources** | [**List[AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries]**](AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.md) | What each connected source reported, figure by figure, so the report directory can give every one of a source&#39;s cards the figure its own report is about. A keyword the site both ranks for and bids on counts once per source, which is what the question means. | 
**scopes** | [**List[AmICitedTrafficScopeSeries]**](AmICitedTrafficScopeSeries.md) | One entry per URL in &#x60;scope_values&#x60;, in the order asked; the figures above are empty on such a read. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_traffic_series_response import AmICitedTrafficSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficSeriesResponse from a JSON string
am_i_cited_traffic_series_response_instance = AmICitedTrafficSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_traffic_series_response_dict = am_i_cited_traffic_series_response_instance.to_dict()
# create an instance of AmICitedTrafficSeriesResponse from a dict
am_i_cited_traffic_series_response_from_dict = AmICitedTrafficSeriesResponse.from_dict(am_i_cited_traffic_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


