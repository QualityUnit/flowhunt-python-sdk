# AmICitedEshopSegmentDefinitionCustomersResponse

One page of a definition's matches, and how many it matched overall.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | [**List[AmICitedEshopSegmentDefinitionMatch]**](AmICitedEshopSegmentDefinitionMatch.md) |  | 
**total** | **int** | Customers the predicate matches, not the page -- so the caller can say &#39;412 customers match&#39; without paging through all of them. | 
**offset** | **int** |  | 
**limit** | **int** |  | 
**max_page_size** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_definition_customers_response import AmICitedEshopSegmentDefinitionCustomersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentDefinitionCustomersResponse from a JSON string
am_i_cited_eshop_segment_definition_customers_response_instance = AmICitedEshopSegmentDefinitionCustomersResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentDefinitionCustomersResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_definition_customers_response_dict = am_i_cited_eshop_segment_definition_customers_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentDefinitionCustomersResponse from a dict
am_i_cited_eshop_segment_definition_customers_response_from_dict = AmICitedEshopSegmentDefinitionCustomersResponse.from_dict(am_i_cited_eshop_segment_definition_customers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


