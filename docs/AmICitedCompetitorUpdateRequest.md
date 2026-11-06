# AmICitedCompetitorUpdateRequest

Request body with the editable fields of an AmICited competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_name** | **str** |  | [optional] 
**competitor_domain** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_update_request import AmICitedCompetitorUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorUpdateRequest from a JSON string
am_i_cited_competitor_update_request_instance = AmICitedCompetitorUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_competitor_update_request_dict = am_i_cited_competitor_update_request_instance.to_dict()
# create an instance of AmICitedCompetitorUpdateRequest from a dict
am_i_cited_competitor_update_request_from_dict = AmICitedCompetitorUpdateRequest.from_dict(am_i_cited_competitor_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


