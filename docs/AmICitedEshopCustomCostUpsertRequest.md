# AmICitedEshopCustomCostUpsertRequest

One cost no order line explains, and the period it is spread over.  Both ends are required, unlike the effective-dated tables: this answers \"spread this amount across these days\", and a range with no end has no day count to divide by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_id** | **str** | Omit to create; supply to edit an existing cost | [optional] 
**name** | **str** |  | 
**cost_type** | [**CustomCostType**](CustomCostType.md) |  | 
**recurrence** | [**CostRecurrence**](CostRecurrence.md) |  | [optional] 
**amount_micros** | **int** | Integer micros, so a cent survives the round trip | 
**currency_code** | **str** | Currency of amount_micros; converted into the reporting currency at effective_from. Omit when the amount is already reporting currency. | [optional] 
**effective_from** | **date** |  | 
**effective_to** | **date** |  | 
**channel_id** | **str** | Marketing channel of the domain; marketing costs only | [optional] 
**sub_label** | **str** | Detail inside the channel, e.g. an influencer or a category | [optional] 
**delivery_from** | **date** | When a one-off marketing cost actually ran; both ends or none | [optional] 
**delivery_to** | **date** | Exclusive end of the delivery period | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_custom_cost_upsert_request import AmICitedEshopCustomCostUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomCostUpsertRequest from a JSON string
am_i_cited_eshop_custom_cost_upsert_request_instance = AmICitedEshopCustomCostUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomCostUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_custom_cost_upsert_request_dict = am_i_cited_eshop_custom_cost_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopCustomCostUpsertRequest from a dict
am_i_cited_eshop_custom_cost_upsert_request_from_dict = AmICitedEshopCustomCostUpsertRequest.from_dict(am_i_cited_eshop_custom_cost_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


