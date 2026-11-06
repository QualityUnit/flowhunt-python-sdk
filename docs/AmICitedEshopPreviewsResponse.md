# AmICitedEshopPreviewsResponse

Every thumbnail the report directory draws.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**List[AmICitedEshopMarketPreview]**](AmICitedEshopMarketPreview.md) |  | 
**hours** | [**List[AmICitedEshopHourPreview]**](AmICitedEshopHourPreview.md) |  | 
**products** | [**List[AmICitedEshopNamedCount]**](AmICitedEshopNamedCount.md) |  | 
**segments** | [**List[AmICitedEshopNamedCount]**](AmICitedEshopNamedCount.md) |  | 
**entry_products** | [**List[AmICitedEshopEntryProductPreview]**](AmICitedEshopEntryProductPreview.md) |  | 
**customers** | [**AmICitedEshopCustomerPreview**](AmICitedEshopCustomerPreview.md) |  | 
**cross_source** | [**List[AmICitedEshopPaidOrganicPreview]**](AmICitedEshopPaidOrganicPreview.md) |  | 
**replenishment_gaps** | [**List[AmICitedEshopReplenishmentGapPreview]**](AmICitedEshopReplenishmentGapPreview.md) |  | 
**cost_coverage** | [**AmICitedEshopCostCoveragePreview**](AmICitedEshopCostCoveragePreview.md) |  | 
**top_bundle** | [**AmICitedEshopBundlePreview**](AmICitedEshopBundlePreview.md) | Absent when no pairing clears the report&#39;s support floor, which is the common case for a shop with a wide catalogue and few orders. | [optional] 
**preview_rows** | **int** | How many rows each ranked preview carries, stated so a truncated thumbnail is visible as one. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_previews_response import AmICitedEshopPreviewsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPreviewsResponse from a JSON string
am_i_cited_eshop_previews_response_instance = AmICitedEshopPreviewsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPreviewsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_previews_response_dict = am_i_cited_eshop_previews_response_instance.to_dict()
# create an instance of AmICitedEshopPreviewsResponse from a dict
am_i_cited_eshop_previews_response_from_dict = AmICitedEshopPreviewsResponse.from_dict(am_i_cited_eshop_previews_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


