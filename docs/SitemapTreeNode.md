# SitemapTreeNode

One section of the sitemap, keyed by its path prefix.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **str** |  | 
**url_count** | **int** |  | 
**children** | [**List[SitemapTreeNode]**](SitemapTreeNode.md) |  | [optional] 

## Example

```python
from flowhunt.models.sitemap_tree_node import SitemapTreeNode

# TODO update the JSON string below
json = "{}"
# create an instance of SitemapTreeNode from a JSON string
sitemap_tree_node_instance = SitemapTreeNode.from_json(json)
# print the JSON string representation of the object
print(SitemapTreeNode.to_json())

# convert the object into a dict
sitemap_tree_node_dict = sitemap_tree_node_instance.to_dict()
# create an instance of SitemapTreeNode from a dict
sitemap_tree_node_from_dict = SitemapTreeNode.from_dict(sitemap_tree_node_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


