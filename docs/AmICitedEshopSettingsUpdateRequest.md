# AmICitedEshopSettingsUpdateRequest

A domain's reporting currency, clock, and the rates that reach it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reporting_currency_code** | **str** | ISO 4217 code every stored amount is denominated in. Chosen once: changing it would make totals spanning the change meaningless. | 
**reporting_timezone** | **str** | IANA zone name the shop&#39;s own hours are read in, for example Europe/Bratislava. Every stored timestamp stays UTC; this decides the hour the day-and-hour reports group on, so a shop sees the clock its staffing and campaigns run on. Defaults to UTC. | [optional] [default to 'UTC']
**store_customer_identity** | **bool** | Whether this shop&#39;s customers may be stored as themselves. False -- the default -- keeps the importer&#39;s standing behaviour: an HMAC of the email and no personal data at all. | [optional] [default to False]
**fx_rates** | **Dict[str, float]** | Optional manual overrides, shop currency to reporting currency. Rates otherwise come from the ECB&#39;s published series, at the rate that applied on each order&#39;s own day; supply one here only for a currency the ECB does not quote. The rate applied to an order is stamped on its row at import, so edits only affect later imports. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_settings_update_request import AmICitedEshopSettingsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSettingsUpdateRequest from a JSON string
am_i_cited_eshop_settings_update_request_instance = AmICitedEshopSettingsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSettingsUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_settings_update_request_dict = am_i_cited_eshop_settings_update_request_instance.to_dict()
# create an instance of AmICitedEshopSettingsUpdateRequest from a dict
am_i_cited_eshop_settings_update_request_from_dict = AmICitedEshopSettingsUpdateRequest.from_dict(am_i_cited_eshop_settings_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


