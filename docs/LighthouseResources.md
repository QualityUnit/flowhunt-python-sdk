# LighthouseResources

Total and per-kind resources loaded by the page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_bytes** | **int** |  | [optional] 
**total_requests** | **int** |  | [optional] 
**by_type** | [**List[LighthouseResourceType]**](LighthouseResourceType.md) |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_resources import LighthouseResources

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseResources from a JSON string
lighthouse_resources_instance = LighthouseResources.from_json(json)
# print the JSON string representation of the object
print(LighthouseResources.to_json())

# convert the object into a dict
lighthouse_resources_dict = lighthouse_resources_instance.to_dict()
# create an instance of LighthouseResources from a dict
lighthouse_resources_from_dict = LighthouseResources.from_dict(lighthouse_resources_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


