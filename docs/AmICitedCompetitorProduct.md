# AmICitedCompetitorProduct

One product line folded into a detected competitor row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**mentions** | **int** |  | 
**share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_competitor_product import AmICitedCompetitorProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorProduct from a JSON string
am_i_cited_competitor_product_instance = AmICitedCompetitorProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorProduct.to_json())

# convert the object into a dict
am_i_cited_competitor_product_dict = am_i_cited_competitor_product_instance.to_dict()
# create an instance of AmICitedCompetitorProduct from a dict
am_i_cited_competitor_product_from_dict = AmICitedCompetitorProduct.from_dict(am_i_cited_competitor_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


