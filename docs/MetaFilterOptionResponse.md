# MetaFilterOptionResponse

One stable warehouse ID and its human-readable label.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.meta_filter_option_response import MetaFilterOptionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaFilterOptionResponse from a JSON string
meta_filter_option_response_instance = MetaFilterOptionResponse.from_json(json)
# print the JSON string representation of the object
print(MetaFilterOptionResponse.to_json())

# convert the object into a dict
meta_filter_option_response_dict = meta_filter_option_response_instance.to_dict()
# create an instance of MetaFilterOptionResponse from a dict
meta_filter_option_response_from_dict = MetaFilterOptionResponse.from_dict(meta_filter_option_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


