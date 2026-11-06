# AmICitedEshopBundlePreview

The one pairing the bundles card leads with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_names** | **List[str]** |  | 
**baskets** | **int** | Orders holding both products. The figure the card states, because &#39;these two are bought together&#39; invites &#39;how often&#39;. | 
**lift** | **float** | How much more often than independence predicts. Picked on this rather than on volume: the most-bought pairing in a shop is usually two best-sellers coinciding, which is not a bundle. | 
**total_baskets** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_bundle_preview import AmICitedEshopBundlePreview

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopBundlePreview from a JSON string
am_i_cited_eshop_bundle_preview_instance = AmICitedEshopBundlePreview.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopBundlePreview.to_json())

# convert the object into a dict
am_i_cited_eshop_bundle_preview_dict = am_i_cited_eshop_bundle_preview_instance.to_dict()
# create an instance of AmICitedEshopBundlePreview from a dict
am_i_cited_eshop_bundle_preview_from_dict = AmICitedEshopBundlePreview.from_dict(am_i_cited_eshop_bundle_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


