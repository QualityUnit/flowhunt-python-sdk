# LinkPartnerSpendSchema

A partner's spend in one currency (#11252).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** |  | 
**spend** | **float** |  | 
**priced_links** | **int** |  | 
**priced_live_links** | **int** |  | 
**cost_per_live_link** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.link_partner_spend_schema import LinkPartnerSpendSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerSpendSchema from a JSON string
link_partner_spend_schema_instance = LinkPartnerSpendSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerSpendSchema.to_json())

# convert the object into a dict
link_partner_spend_schema_dict = link_partner_spend_schema_instance.to_dict()
# create an instance of LinkPartnerSpendSchema from a dict
link_partner_spend_schema_from_dict = LinkPartnerSpendSchema.from_dict(link_partner_spend_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


