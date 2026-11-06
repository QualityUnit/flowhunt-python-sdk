# AmICitedEshopCustomCostResponse

One cost no order line explains, and the period it is spread over.  ``daily_share_micros`` is derived rather than stored, and how it is derived depends on ``recurrence`` — see :func:`~app.application.amicited.eshop_settings.custom_cost_share.daily_share_micros`. Derived here rather than in each client because it is the figure a reader checks a total against, and two clients computing it is how they disagree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_id** | **str** |  | 
**name** | **str** |  | 
**cost_type** | **str** |  | 
**recurrence** | **str** |  | 
**amount_micros** | **int** |  | 
**effective_from** | **date** |  | 
**effective_to** | **date** |  | 
**daily_share_micros** | **int** |  | 
**channel_id** | **str** | The marketing channel this cost belongs to, if any | [optional] 
**sub_label** | **str** | Detail inside the channel: an influencer, a category | [optional] 
**delivery_from** | **date** | When a one-off campaign actually ran, if not across its invoice period. Read only by the marketing mix model. | [optional] 
**delivery_to** | **date** | Exclusive end of the delivery period | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_custom_cost_response import AmICitedEshopCustomCostResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomCostResponse from a JSON string
am_i_cited_eshop_custom_cost_response_instance = AmICitedEshopCustomCostResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomCostResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_custom_cost_response_dict = am_i_cited_eshop_custom_cost_response_instance.to_dict()
# create an instance of AmICitedEshopCustomCostResponse from a dict
am_i_cited_eshop_custom_cost_response_from_dict = AmICitedEshopCustomCostResponse.from_dict(am_i_cited_eshop_custom_cost_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


