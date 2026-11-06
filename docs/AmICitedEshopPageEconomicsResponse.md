# AmICitedEshopPageEconomicsResponse

Pages and directories for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pages** | [**List[AmICitedEshopPageEconomics]**](AmICitedEshopPageEconomics.md) |  | 
**directories** | [**List[AmICitedEshopPageEconomics]**](AmICitedEshopPageEconomics.md) |  | 
**has_paid_data** | **bool** | False means no paid platform reported this domain at all — which is not the same as having advertised and spent nothing. | 
**currency_code** | **str** |  | 
**attributed_revenue_micros** | **int** | Revenue the pages below account for. Lower than the total whenever a product sold without a catalogue URL to place it on. | 
**total_revenue_micros** | **int** | All product revenue in the window, so a reader can see what share of the shop this report can speak for. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_page_economics_response import AmICitedEshopPageEconomicsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPageEconomicsResponse from a JSON string
am_i_cited_eshop_page_economics_response_instance = AmICitedEshopPageEconomicsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPageEconomicsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_page_economics_response_dict = am_i_cited_eshop_page_economics_response_instance.to_dict()
# create an instance of AmICitedEshopPageEconomicsResponse from a dict
am_i_cited_eshop_page_economics_response_from_dict = AmICitedEshopPageEconomicsResponse.from_dict(am_i_cited_eshop_page_economics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


