# AmICitedPlatformEntry

Per-provider citation share and delta for the platforms panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 
**citations** | **int** |  | 
**share** | **float** |  | 
**delta** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_platform_entry import AmICitedPlatformEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformEntry from a JSON string
am_i_cited_platform_entry_instance = AmICitedPlatformEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformEntry.to_json())

# convert the object into a dict
am_i_cited_platform_entry_dict = am_i_cited_platform_entry_instance.to_dict()
# create an instance of AmICitedPlatformEntry from a dict
am_i_cited_platform_entry_from_dict = AmICitedPlatformEntry.from_dict(am_i_cited_platform_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


