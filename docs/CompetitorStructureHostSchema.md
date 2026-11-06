# CompetitorStructureHostSchema

Latest structural summary for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**has_data** | **bool** |  | 
**day** | **date** |  | [optional] 
**url_total** | **int** |  | 
**section_count** | **int** |  | 
**max_depth** | **int** |  | [optional] 
**median_section_urls** | **float** |  | [optional] 
**p90_section_urls** | **float** |  | [optional] 
**top5_share** | **float** |  | [optional] 
**root_share** | **float** |  | [optional] 
**directories_truncated** | **bool** |  | 

## Example

```python
from flowhunt.models.competitor_structure_host_schema import CompetitorStructureHostSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorStructureHostSchema from a JSON string
competitor_structure_host_schema_instance = CompetitorStructureHostSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorStructureHostSchema.to_json())

# convert the object into a dict
competitor_structure_host_schema_dict = competitor_structure_host_schema_instance.to_dict()
# create an instance of CompetitorStructureHostSchema from a dict
competitor_structure_host_schema_from_dict = CompetitorStructureHostSchema.from_dict(competitor_structure_host_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


