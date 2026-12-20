# LinkPartnerEconomicsSchema

Spend per currency and how many links lasted 90 days (#11252).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mature_links** | **int** |  | [optional] [default to 0]
**mature_live_links** | **int** |  | [optional] [default to 0]
**survival_rate** | **float** | Share of links added 90+ days ago that are live | [optional] 
**spend** | [**List[LinkPartnerSpendSchema]**](LinkPartnerSpendSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_partner_economics_schema import LinkPartnerEconomicsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerEconomicsSchema from a JSON string
link_partner_economics_schema_instance = LinkPartnerEconomicsSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerEconomicsSchema.to_json())

# convert the object into a dict
link_partner_economics_schema_dict = link_partner_economics_schema_instance.to_dict()
# create an instance of LinkPartnerEconomicsSchema from a dict
link_partner_economics_schema_from_dict = LinkPartnerEconomicsSchema.from_dict(link_partner_economics_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


