# LighthouseResourceType

Transferred bytes and requests for one resource kind.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**bytes** | **int** |  | 
**requests** | **int** |  | 

## Example

```python
from flowhunt.models.lighthouse_resource_type import LighthouseResourceType

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseResourceType from a JSON string
lighthouse_resource_type_instance = LighthouseResourceType.from_json(json)
# print the JSON string representation of the object
print(LighthouseResourceType.to_json())

# convert the object into a dict
lighthouse_resource_type_dict = lighthouse_resource_type_instance.to_dict()
# create an instance of LighthouseResourceType from a dict
lighthouse_resource_type_from_dict = LighthouseResourceType.from_dict(lighthouse_resource_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


