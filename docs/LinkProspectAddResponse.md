# LinkProspectAddResponse

The partner a prospect belongs to and whether it was just created.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | **bool** |  | 
**partner** | [**LinkPartnerSchema**](LinkPartnerSchema.md) |  | 

## Example

```python
from flowhunt.models.link_prospect_add_response import LinkProspectAddResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkProspectAddResponse from a JSON string
link_prospect_add_response_instance = LinkProspectAddResponse.from_json(json)
# print the JSON string representation of the object
print(LinkProspectAddResponse.to_json())

# convert the object into a dict
link_prospect_add_response_dict = link_prospect_add_response_instance.to_dict()
# create an instance of LinkProspectAddResponse from a dict
link_prospect_add_response_from_dict = LinkProspectAddResponse.from_dict(link_prospect_add_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


