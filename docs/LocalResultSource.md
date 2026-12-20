# LocalResultSource

One link the answer cited, or one organic result on the page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Absolute URL. | 
**title** | **str** | Link title. | [optional] 
**position** | **int** | 1-based position, 1 &#x3D; first. | 

## Example

```python
from flowhunt.models.local_result_source import LocalResultSource

# TODO update the JSON string below
json = "{}"
# create an instance of LocalResultSource from a JSON string
local_result_source_instance = LocalResultSource.from_json(json)
# print the JSON string representation of the object
print(LocalResultSource.to_json())

# convert the object into a dict
local_result_source_dict = local_result_source_instance.to_dict()
# create an instance of LocalResultSource from a dict
local_result_source_from_dict = LocalResultSource.from_dict(local_result_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


