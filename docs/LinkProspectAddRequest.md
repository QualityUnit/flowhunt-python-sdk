# LinkProspectAddRequest

A site to keep as a link prospect.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | 

## Example

```python
from flowhunt.models.link_prospect_add_request import LinkProspectAddRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkProspectAddRequest from a JSON string
link_prospect_add_request_instance = LinkProspectAddRequest.from_json(json)
# print the JSON string representation of the object
print(LinkProspectAddRequest.to_json())

# convert the object into a dict
link_prospect_add_request_dict = link_prospect_add_request_instance.to_dict()
# create an instance of LinkProspectAddRequest from a dict
link_prospect_add_request_from_dict = LinkProspectAddRequest.from_dict(link_prospect_add_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


