# LinkPublicProfileCreateRequest

The caller's public link exchange profile (#11378).  Every AmICited user sees a published profile beside their own partners and contacts its owner through these details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**email** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**website** | **str** |  | [optional] 
**linkedin** | **str** |  | [optional] 
**x** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**note** | **str** | What links you look for and what you offer | [optional] 
**offered_domains** | **List[str]** | Domains you offer links on, one item per domain | [optional] 
**published** | **bool** | False keeps the profile hidden from others | [optional] [default to True]

## Example

```python
from flowhunt.models.link_public_profile_create_request import LinkPublicProfileCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPublicProfileCreateRequest from a JSON string
link_public_profile_create_request_instance = LinkPublicProfileCreateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkPublicProfileCreateRequest.to_json())

# convert the object into a dict
link_public_profile_create_request_dict = link_public_profile_create_request_instance.to_dict()
# create an instance of LinkPublicProfileCreateRequest from a dict
link_public_profile_create_request_from_dict = LinkPublicProfileCreateRequest.from_dict(link_public_profile_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


