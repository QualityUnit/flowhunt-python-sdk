# AmICitedCompetitorBulkCreateRequest

Request body to create multiple AmICited competitors at once.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_names** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_competitor_bulk_create_request import AmICitedCompetitorBulkCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorBulkCreateRequest from a JSON string
am_i_cited_competitor_bulk_create_request_instance = AmICitedCompetitorBulkCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorBulkCreateRequest.to_json())

# convert the object into a dict
am_i_cited_competitor_bulk_create_request_dict = am_i_cited_competitor_bulk_create_request_instance.to_dict()
# create an instance of AmICitedCompetitorBulkCreateRequest from a dict
am_i_cited_competitor_bulk_create_request_from_dict = AmICitedCompetitorBulkCreateRequest.from_dict(am_i_cited_competitor_bulk_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


