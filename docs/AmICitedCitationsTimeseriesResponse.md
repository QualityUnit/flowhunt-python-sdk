# AmICitedCitationsTimeseriesResponse

Response payload for the AmICited share-over-time charts.  Carries the two distinct metrics side by side, because they answer different questions and are computed over different entities:  * **share of voice** (``series`` / ``rows``) — how often each *brand* is   named in AI answers, from the LLM-extracted brand mentions; * **share of citation** (``citation_series`` / ``citation_rows``) — how   often each *host* is cited as a source, from the cited URLs.  A brand can dominate the prose while its site is barely linked, so the two must never be collapsed into one number.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**series** | **List[str]** |  | 
**rows** | [**List[AmICitedCitationsTimeseriesRow]**](AmICitedCitationsTimeseriesRow.md) |  | 
**citation_series** | **List[str]** |  | [optional] [default to []]
**citation_rows** | [**List[AmICitedCitationsTimeseriesRow]**](AmICitedCitationsTimeseriesRow.md) |  | [optional] [default to []]
**avg_positions** | **Dict[str, float]** |  | [optional] 
**citation_share_prev** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_citations_timeseries_response import AmICitedCitationsTimeseriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitationsTimeseriesResponse from a JSON string
am_i_cited_citations_timeseries_response_instance = AmICitedCitationsTimeseriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitationsTimeseriesResponse.to_json())

# convert the object into a dict
am_i_cited_citations_timeseries_response_dict = am_i_cited_citations_timeseries_response_instance.to_dict()
# create an instance of AmICitedCitationsTimeseriesResponse from a dict
am_i_cited_citations_timeseries_response_from_dict = AmICitedCitationsTimeseriesResponse.from_dict(am_i_cited_citations_timeseries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


