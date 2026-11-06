# RankingsLicenseResponse

The licence every rankings figure is published under.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**url** | **str** |  | 
**attribution** | **str** |  | 

## Example

```python
from flowhunt.models.rankings_license_response import RankingsLicenseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsLicenseResponse from a JSON string
rankings_license_response_instance = RankingsLicenseResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsLicenseResponse.to_json())

# convert the object into a dict
rankings_license_response_dict = rankings_license_response_instance.to_dict()
# create an instance of RankingsLicenseResponse from a dict
rankings_license_response_from_dict = RankingsLicenseResponse.from_dict(rankings_license_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


