# LinkPartnerUpdateRequest

Changes to a partner; send an empty string to clear an optional field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**website** | **str** |  | [optional] 
**linkedin** | **str** |  | [optional] 
**x** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**offered_domains** | **List[str]** | Replacement list of domains this partner can offer | [optional] 
**domain_prices** | [**Dict[str, LinkDomainPriceInput]**](LinkDomainPriceInput.md) | Price of a link per offered domain; null clears a domain&#39;s price. Domains left out keep their price. | [optional] 
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) | Outreach stage: prospect, contacted, negotiating, live, declined | [optional] 
**next_follow_up_on** | **date** | When to follow up next; send null to clear | [optional] 
**published** | **bool** | Public profiles only: false hides the profile from other users without deleting it | [optional] 

## Example

```python
from flowhunt.models.link_partner_update_request import LinkPartnerUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerUpdateRequest from a JSON string
link_partner_update_request_instance = LinkPartnerUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerUpdateRequest.to_json())

# convert the object into a dict
link_partner_update_request_dict = link_partner_update_request_instance.to_dict()
# create an instance of LinkPartnerUpdateRequest from a dict
link_partner_update_request_from_dict = LinkPartnerUpdateRequest.from_dict(link_partner_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


