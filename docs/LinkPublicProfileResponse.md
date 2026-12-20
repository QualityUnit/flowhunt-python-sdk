# LinkPublicProfileResponse

The caller's own public profile, or null before they create one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profile** | [**LinkPartnerSchema**](LinkPartnerSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_public_profile_response import LinkPublicProfileResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPublicProfileResponse from a JSON string
link_public_profile_response_instance = LinkPublicProfileResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPublicProfileResponse.to_json())

# convert the object into a dict
link_public_profile_response_dict = link_public_profile_response_instance.to_dict()
# create an instance of LinkPublicProfileResponse from a dict
link_public_profile_response_from_dict = LinkPublicProfileResponse.from_dict(link_public_profile_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


