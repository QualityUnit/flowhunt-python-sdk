# AmICitedEshopLifecycleProxy

One inferred current lifecycle group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lifecycle** | **str** |  | 
**customers** | **int** |  | 
**orders** | **int** |  | 
**average_recency_days** | **float** |  | 
**customer_share** | **float** |  | 
**has_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_lifecycle_proxy import AmICitedEshopLifecycleProxy

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLifecycleProxy from a JSON string
am_i_cited_eshop_lifecycle_proxy_instance = AmICitedEshopLifecycleProxy.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLifecycleProxy.to_json())

# convert the object into a dict
am_i_cited_eshop_lifecycle_proxy_dict = am_i_cited_eshop_lifecycle_proxy_instance.to_dict()
# create an instance of AmICitedEshopLifecycleProxy from a dict
am_i_cited_eshop_lifecycle_proxy_from_dict = AmICitedEshopLifecycleProxy.from_dict(am_i_cited_eshop_lifecycle_proxy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


