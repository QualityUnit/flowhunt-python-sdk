# AmICitedClarityOverviewResponse

Site behaviour, its trend, its channels and the AI assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**ClarityCoverageResponse**](ClarityCoverageResponse.md) |  | 
**comparison_start_date** | **date** |  | 
**comparison_end_date** | **date** |  | 
**summary** | [**ClaritySummaryResponse**](ClaritySummaryResponse.md) |  | 
**previous** | [**ClaritySummaryResponse**](ClaritySummaryResponse.md) |  | 
**signals** | [**List[ClaritySignalResponse]**](ClaritySignalResponse.md) |  | 
**trend** | [**List[ClarityTrendPointResponse]**](ClarityTrendPointResponse.md) |  | 
**channels** | [**List[ClaritySegmentResponse]**](ClaritySegmentResponse.md) |  | 
**devices** | [**List[ClaritySegmentResponse]**](ClaritySegmentResponse.md) | Sessions, friction and scroll depth per device type | 
**ai_sources** | [**List[ClaritySegmentResponse]**](ClaritySegmentResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_clarity_overview_response import AmICitedClarityOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedClarityOverviewResponse from a JSON string
am_i_cited_clarity_overview_response_instance = AmICitedClarityOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedClarityOverviewResponse.to_json())

# convert the object into a dict
am_i_cited_clarity_overview_response_dict = am_i_cited_clarity_overview_response_instance.to_dict()
# create an instance of AmICitedClarityOverviewResponse from a dict
am_i_cited_clarity_overview_response_from_dict = AmICitedClarityOverviewResponse.from_dict(am_i_cited_clarity_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


