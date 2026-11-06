# BacklinkCheckSchema

One recorded backlink check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked_at** | **datetime** |  | 
**status** | **str** |  | 
**fetch_method** | **str** |  | [optional] 
**transition** | **str** |  | [optional] 
**link_found** | **bool** |  | 
**anchor_text** | **str** |  | [optional] 
**rel** | **List[str]** |  | [optional] 
**issues** | **List[str]** |  | [optional] 
**source_status_code** | **int** |  | [optional] 
**destination_status_code** | **int** |  | [optional] 
**destination_final_url** | **str** |  | [optional] 
**relevancy_score** | **float** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.backlink_check_schema import BacklinkCheckSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkCheckSchema from a JSON string
backlink_check_schema_instance = BacklinkCheckSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkCheckSchema.to_json())

# convert the object into a dict
backlink_check_schema_dict = backlink_check_schema_instance.to_dict()
# create an instance of BacklinkCheckSchema from a dict
backlink_check_schema_from_dict = BacklinkCheckSchema.from_dict(backlink_check_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


