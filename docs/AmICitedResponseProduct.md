# AmICitedResponseProduct

A shopping offer an engine returned alongside its answer.  Mirrors one DataForSEO ``chat_gpt_products_element`` (issue #7202).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**product_id** | **str** |  | [optional] 
**merchants** | **str** |  | [optional] 
**price** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**tag** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**rating_value** | **float** |  | [optional] 
**rating_votes_count** | **int** |  | [optional] 
**rating_max** | **int** |  | [optional] 
**rank_group** | **int** |  | [optional] 
**rank_absolute** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_response_product import AmICitedResponseProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedResponseProduct from a JSON string
am_i_cited_response_product_instance = AmICitedResponseProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedResponseProduct.to_json())

# convert the object into a dict
am_i_cited_response_product_dict = am_i_cited_response_product_instance.to_dict()
# create an instance of AmICitedResponseProduct from a dict
am_i_cited_response_product_from_dict = AmICitedResponseProduct.from_dict(am_i_cited_response_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


