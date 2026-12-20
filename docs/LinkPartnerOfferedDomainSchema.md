# LinkPartnerOfferedDomainSchema

One offered domain with its latest canonical DataForSEO snapshot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | 
**domain_rank** | **int** |  | [optional] 
**spam_score** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 
**new_referring_domains** | **int** |  | [optional] 
**lost_referring_domains** | **int** |  | [optional] 
**snapshot_date** | **date** |  | [optional] 
**outgoing_links** | **int** |  | [optional] 
**incoming_links** | **int** |  | [optional] 
**risk** | [**LinkRiskSchema**](LinkRiskSchema.md) |  | [optional] 
**organic_traffic** | **float** | Estimated monthly organic visits | [optional] 
**referring_main_domains** | **int** |  | [optional] 
**referring_subnets** | **int** |  | [optional] 
**price_amount** | **float** | What the partner asks for one link here | [optional] 
**price_currency** | **str** | ISO 4217 code of the price | [optional] 

## Example

```python
from flowhunt.models.link_partner_offered_domain_schema import LinkPartnerOfferedDomainSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerOfferedDomainSchema from a JSON string
link_partner_offered_domain_schema_instance = LinkPartnerOfferedDomainSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerOfferedDomainSchema.to_json())

# convert the object into a dict
link_partner_offered_domain_schema_dict = link_partner_offered_domain_schema_instance.to_dict()
# create an instance of LinkPartnerOfferedDomainSchema from a dict
link_partner_offered_domain_schema_from_dict = LinkPartnerOfferedDomainSchema.from_dict(link_partner_offered_domain_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


