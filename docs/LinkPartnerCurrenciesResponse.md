# LinkPartnerCurrenciesResponse

The currencies a domain price may be quoted in (#11375).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currencies** | **List[str]** | ISO 4217 codes, alphabetical | [optional] 
**rates** | **Dict[str, float]** | Units of each currency one euro buys; EUR is 1 | [optional] 
**rate_date** | **date** | The ECB day the rates were published | [optional] 

## Example

```python
from flowhunt.models.link_partner_currencies_response import LinkPartnerCurrenciesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerCurrenciesResponse from a JSON string
link_partner_currencies_response_instance = LinkPartnerCurrenciesResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerCurrenciesResponse.to_json())

# convert the object into a dict
link_partner_currencies_response_dict = link_partner_currencies_response_instance.to_dict()
# create an instance of LinkPartnerCurrenciesResponse from a dict
link_partner_currencies_response_from_dict = LinkPartnerCurrenciesResponse.from_dict(link_partner_currencies_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


