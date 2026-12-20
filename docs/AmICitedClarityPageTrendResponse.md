# AmICitedClarityPageTrendResponse

One page's stored days; days the page had no visitors are absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**trend** | [**List[ClarityTrendPointResponse]**](ClarityTrendPointResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_clarity_page_trend_response import AmICitedClarityPageTrendResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedClarityPageTrendResponse from a JSON string
am_i_cited_clarity_page_trend_response_instance = AmICitedClarityPageTrendResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedClarityPageTrendResponse.to_json())

# convert the object into a dict
am_i_cited_clarity_page_trend_response_dict = am_i_cited_clarity_page_trend_response_instance.to_dict()
# create an instance of AmICitedClarityPageTrendResponse from a dict
am_i_cited_clarity_page_trend_response_from_dict = AmICitedClarityPageTrendResponse.from_dict(am_i_cited_clarity_page_trend_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


