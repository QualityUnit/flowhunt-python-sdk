# AmICitedCompetitorCreateRequest

Request body to create a single AmICited competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_name** | **str** |  | 
**competitor_domain** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_create_request import AmICitedCompetitorCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorCreateRequest from a JSON string
am_i_cited_competitor_create_request_instance = AmICitedCompetitorCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorCreateRequest.to_json())

# convert the object into a dict
am_i_cited_competitor_create_request_dict = am_i_cited_competitor_create_request_instance.to_dict()
# create an instance of AmICitedCompetitorCreateRequest from a dict
am_i_cited_competitor_create_request_from_dict = AmICitedCompetitorCreateRequest.from_dict(am_i_cited_competitor_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


