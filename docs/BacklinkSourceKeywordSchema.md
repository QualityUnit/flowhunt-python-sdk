# BacklinkSourceKeywordSchema

One keyword for which DataForSEO ranks the backlink source page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**position** | **int** |  | [optional] 
**search_volume** | **int** |  | [optional] 
**etv** | **float** |  | [optional] 
**cpc** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.backlink_source_keyword_schema import BacklinkSourceKeywordSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSourceKeywordSchema from a JSON string
backlink_source_keyword_schema_instance = BacklinkSourceKeywordSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkSourceKeywordSchema.to_json())

# convert the object into a dict
backlink_source_keyword_schema_dict = backlink_source_keyword_schema_instance.to_dict()
# create an instance of BacklinkSourceKeywordSchema from a dict
backlink_source_keyword_schema_from_dict = BacklinkSourceKeywordSchema.from_dict(backlink_source_keyword_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


