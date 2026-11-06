# AmICitedSiteOperatorsResponse

The domains the window's ``site:`` searches name, and what from.  Deliberately does not echo the window back: the request carried it, and a field nothing renders is a field nothing keeps honest. ``domain_name`` is the exception, because the report states which host its own-domain rows were matched against.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**searches_analysed** | **int** |  | 
**truncated** | **bool** |  | 
**domain_name** | **str** |  | 
**lengths** | [**AmICitedSearchLengthResponse**](AmICitedSearchLengthResponse.md) |  | 
**rows** | [**List[AmICitedSiteOperatorRowResponse]**](AmICitedSiteOperatorRowResponse.md) |  | [optional] 
**include_total** | **int** |  | 
**exclude_total** | **int** |  | 
**timelines** | [**List[AmICitedSiteOperatorTimelineResponse]**](AmICitedSiteOperatorTimelineResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_site_operators_response import AmICitedSiteOperatorsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteOperatorsResponse from a JSON string
am_i_cited_site_operators_response_instance = AmICitedSiteOperatorsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteOperatorsResponse.to_json())

# convert the object into a dict
am_i_cited_site_operators_response_dict = am_i_cited_site_operators_response_instance.to_dict()
# create an instance of AmICitedSiteOperatorsResponse from a dict
am_i_cited_site_operators_response_from_dict = AmICitedSiteOperatorsResponse.from_dict(am_i_cited_site_operators_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


