# AmICitedEshopPromotionsReport

Compact promotion results and explicit allocation coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**promotions** | [**List[AmICitedEshopPromotion]**](AmICitedEshopPromotion.md) |  | 
**coverage** | [**AmICitedEshopFactCoverage**](AmICitedEshopFactCoverage.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_promotions_report import AmICitedEshopPromotionsReport

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPromotionsReport from a JSON string
am_i_cited_eshop_promotions_report_instance = AmICitedEshopPromotionsReport.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPromotionsReport.to_json())

# convert the object into a dict
am_i_cited_eshop_promotions_report_dict = am_i_cited_eshop_promotions_report_instance.to_dict()
# create an instance of AmICitedEshopPromotionsReport from a dict
am_i_cited_eshop_promotions_report_from_dict = AmICitedEshopPromotionsReport.from_dict(am_i_cited_eshop_promotions_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


