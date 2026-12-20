# AmICitedClarityPagesResponse

One page of the ranked page list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**ClarityCoverageResponse**](ClarityCoverageResponse.md) |  | 
**total** | **int** |  | 
**site_friction_rate** | **float** |  | 
**items** | [**List[ClarityPageResponse]**](ClarityPageResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_clarity_pages_response import AmICitedClarityPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedClarityPagesResponse from a JSON string
am_i_cited_clarity_pages_response_instance = AmICitedClarityPagesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedClarityPagesResponse.to_json())

# convert the object into a dict
am_i_cited_clarity_pages_response_dict = am_i_cited_clarity_pages_response_instance.to_dict()
# create an instance of AmICitedClarityPagesResponse from a dict
am_i_cited_clarity_pages_response_from_dict = AmICitedClarityPagesResponse.from_dict(am_i_cited_clarity_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


