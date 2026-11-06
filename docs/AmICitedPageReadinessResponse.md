# AmICitedPageReadinessResponse

Which AI-readiness readings already exist for this row's page.  A reference, never a recomputation. An empty ``panels`` means nothing has been collected for the page yet, which is itself the actionable state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | [optional] 
**panels** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_page_readiness_response import AmICitedPageReadinessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPageReadinessResponse from a JSON string
am_i_cited_page_readiness_response_instance = AmICitedPageReadinessResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPageReadinessResponse.to_json())

# convert the object into a dict
am_i_cited_page_readiness_response_dict = am_i_cited_page_readiness_response_instance.to_dict()
# create an instance of AmICitedPageReadinessResponse from a dict
am_i_cited_page_readiness_response_from_dict = AmICitedPageReadinessResponse.from_dict(am_i_cited_page_readiness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


