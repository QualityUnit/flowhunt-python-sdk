# AmICitedEshopProductBundleResponse

The bundles report: basket sizes, measured sets, and anchors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sizes** | [**List[AmICitedEshopBasketSizeBand]**](AmICitedEshopBasketSizeBand.md) |  | 
**comparison_sizes** | [**List[AmICitedEshopBasketSizeBand]**](AmICitedEshopBasketSizeBand.md) | The same distribution over the baseline window, empty when the reader turned comparison off. Only the sizes are read twice: the other four statements self-join the order lines, and a baseline nobody asked to rank would double the page&#39;s cost for one chart. | [optional] 
**itemsets** | [**List[AmICitedEshopProductItemset]**](AmICitedEshopProductItemset.md) | Every qualifying combination, strongest lift first. | 
**substitutes** | [**List[AmICitedEshopProductItemset]**](AmICitedEshopProductItemset.md) | Sets bought together less often than chance: alternatives rather than bundles, which should not be merchandised side by side. | 
**untapped** | [**List[AmICitedEshopProductItemset]**](AmICitedEshopProductItemset.md) | Strong pairings hardly any basket holds yet. | 
**anchors** | [**List[AmICitedEshopAnchorProduct]**](AmICitedEshopAnchorProduct.md) |  | 
**product_names** | **Dict[str, str]** | Product name by key, so a set can be labelled without a second read. Falls back to the key where the shop reported no name. | 
**total_baskets** | **int** | Realized orders holding at least one identified product. Cancelled and unrealized orders are not baskets: a cancelled order holding two products is not evidence they are bought together. | 
**min_baskets** | **int** | Baskets a set had to reach to appear here. Rendered rather than implied, because a reader who does not know the floor cannot tell a missing pairing from a filtered one. | 
**strongest_pairing_baskets** | **int** | Baskets the strongest pairing reached, whether or not it cleared the floor. What lets an empty report say whether the shop has no repeated pairing or the window is simply too short. Null when the window holds no pairing at all. | [optional] 
**itemsets_truncated** | **bool** | True when the cap bound. The sets dropped are the least-supported ones that still qualified. | 
**currency_code** | **str** |  | 
**itemset_limit** | **int** | How many sets each pass was capped at, so a truncated list is never mistaken for the whole. | 
**untapped_min_lift** | **float** | Shown in the UI, so the untapped and substitute bars are stated rather than implied. | 
**untapped_max_support** | **float** |  | 
**substitute_max_lift** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_bundle_response import AmICitedEshopProductBundleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductBundleResponse from a JSON string
am_i_cited_eshop_product_bundle_response_instance = AmICitedEshopProductBundleResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductBundleResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_bundle_response_dict = am_i_cited_eshop_product_bundle_response_instance.to_dict()
# create an instance of AmICitedEshopProductBundleResponse from a dict
am_i_cited_eshop_product_bundle_response_from_dict = AmICitedEshopProductBundleResponse.from_dict(am_i_cited_eshop_product_bundle_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


