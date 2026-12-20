# PublicBrandingResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**branding_logo_url** | **str** |  | [optional] 
**project_name** | **str** |  | [optional] 
**dashboard_primary_color** | **str** |  | [optional] 
**dashboard_secondary_color** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.public_branding_response import PublicBrandingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PublicBrandingResponse from a JSON string
public_branding_response_instance = PublicBrandingResponse.from_json(json)
# print the JSON string representation of the object
print(PublicBrandingResponse.to_json())

# convert the object into a dict
public_branding_response_dict = public_branding_response_instance.to_dict()
# create an instance of PublicBrandingResponse from a dict
public_branding_response_from_dict = PublicBrandingResponse.from_dict(public_branding_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


