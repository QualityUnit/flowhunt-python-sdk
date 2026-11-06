# AmICitedEshopMaturationResponse

How long each trading day took to pay for itself.  An attribution lens rather than extra money: a repeat order is already booked inside the calendar day it arrived on, so these totals and the ledger's must never be added together.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | [**List[AmICitedEshopMaturedDay]**](AmICitedEshopMaturedDay.md) |  | 
**curve** | [**List[AmICitedEshopPaybackPoint]**](AmICitedEshopPaybackPoint.md) |  | 
**summary** | [**AmICitedEshopMaturationSummary**](AmICitedEshopMaturationSummary.md) |  | 
**currency_code** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_maturation_response import AmICitedEshopMaturationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMaturationResponse from a JSON string
am_i_cited_eshop_maturation_response_instance = AmICitedEshopMaturationResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMaturationResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_maturation_response_dict = am_i_cited_eshop_maturation_response_instance.to_dict()
# create an instance of AmICitedEshopMaturationResponse from a dict
am_i_cited_eshop_maturation_response_from_dict = AmICitedEshopMaturationResponse.from_dict(am_i_cited_eshop_maturation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


