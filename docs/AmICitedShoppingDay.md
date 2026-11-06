# AmICitedShoppingDay

Product cards shown on one day through one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**channel** | **str** |  | 
**appearances** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_shopping_day import AmICitedShoppingDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingDay from a JSON string
am_i_cited_shopping_day_instance = AmICitedShoppingDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingDay.to_json())

# convert the object into a dict
am_i_cited_shopping_day_dict = am_i_cited_shopping_day_instance.to_dict()
# create an instance of AmICitedShoppingDay from a dict
am_i_cited_shopping_day_from_dict = AmICitedShoppingDay.from_dict(am_i_cited_shopping_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


