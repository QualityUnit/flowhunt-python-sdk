# LinkPartnerSchema

One link partner with the links the workspace has from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partner_id** | **str** |  | 
**name** | **str** |  | 
**email** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**website** | **str** |  | [optional] 
**linkedin** | **str** |  | [optional] 
**x** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**offered_domains** | [**List[LinkPartnerOfferedDomainSchema]**](LinkPartnerOfferedDomainSchema.md) |  | [optional] 
**offered_domain_count** | **int** |  | [optional] [default to 0]
**total_links** | **int** |  | [optional] [default to 0]
**active_links** | **int** |  | [optional] [default to 0]
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) | Outreach stage; null on a public profile | [optional] 
**next_follow_up_on** | **date** |  | [optional] 
**follow_up_due** | **bool** | The follow-up date is today or has passed | [optional] [default to False]
**economics** | [**LinkPartnerEconomicsSchema**](LinkPartnerEconomicsSchema.md) |  | [optional] 
**is_public** | **bool** | A user&#39;s public profile every AmICited user sees, not the workspace&#39;s own partner | [optional] [default to False]
**owned_by_me** | **bool** | The public profile is the caller&#39;s own, so they may change it | [optional] [default to False]
**published** | **bool** | Public profiles only: whether other users can see it | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.link_partner_schema import LinkPartnerSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerSchema from a JSON string
link_partner_schema_instance = LinkPartnerSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerSchema.to_json())

# convert the object into a dict
link_partner_schema_dict = link_partner_schema_instance.to_dict()
# create an instance of LinkPartnerSchema from a dict
link_partner_schema_from_dict = LinkPartnerSchema.from_dict(link_partner_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


