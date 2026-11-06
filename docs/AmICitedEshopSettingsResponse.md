# AmICitedEshopSettingsResponse

A domain's reporting currency, clock and rate map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reporting_currency_code** | **str** |  | 
**reporting_timezone** | **str** | IANA zone the shop&#39;s day-and-hour reports are read in. Stored timestamps stay UTC; this decides only the hour a mart groups on, so changing it rebuilds partitions rather than re-importing. | [optional] [default to 'UTC']
**store_customer_identity** | **bool** | False means the importer stores no email, name or address for this shop -- a customer is an HMAC and nothing else. Stored as a decision rather than inferred from whether personal data exists, because &#39;we have none&#39; and &#39;we agreed to collect none&#39; look identical in the data and are not the same fact. | [optional] [default to False]
**fx_rates** | **Dict[str, float]** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_settings_response import AmICitedEshopSettingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSettingsResponse from a JSON string
am_i_cited_eshop_settings_response_instance = AmICitedEshopSettingsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSettingsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_settings_response_dict = am_i_cited_eshop_settings_response_instance.to_dict()
# create an instance of AmICitedEshopSettingsResponse from a dict
am_i_cited_eshop_settings_response_from_dict = AmICitedEshopSettingsResponse.from_dict(am_i_cited_eshop_settings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


