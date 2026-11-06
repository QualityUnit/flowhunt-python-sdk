# MetaFilterOptionsResponse

Current-window choices that remain independent of selected filters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaigns** | [**List[MetaFilterOptionResponse]**](MetaFilterOptionResponse.md) |  | 
**adsets** | [**List[MetaFilterOptionResponse]**](MetaFilterOptionResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.meta_filter_options_response import MetaFilterOptionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaFilterOptionsResponse from a JSON string
meta_filter_options_response_instance = MetaFilterOptionsResponse.from_json(json)
# print the JSON string representation of the object
print(MetaFilterOptionsResponse.to_json())

# convert the object into a dict
meta_filter_options_response_dict = meta_filter_options_response_instance.to_dict()
# create an instance of MetaFilterOptionsResponse from a dict
meta_filter_options_response_from_dict = MetaFilterOptionsResponse.from_dict(meta_filter_options_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


