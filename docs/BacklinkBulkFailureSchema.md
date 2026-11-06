# BacklinkBulkFailureSchema

One item rejected during a bulk create request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**destination_url** | **str** |  | 
**error** | **str** |  | 

## Example

```python
from flowhunt.models.backlink_bulk_failure_schema import BacklinkBulkFailureSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkBulkFailureSchema from a JSON string
backlink_bulk_failure_schema_instance = BacklinkBulkFailureSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkBulkFailureSchema.to_json())

# convert the object into a dict
backlink_bulk_failure_schema_dict = backlink_bulk_failure_schema_instance.to_dict()
# create an instance of BacklinkBulkFailureSchema from a dict
backlink_bulk_failure_schema_from_dict = BacklinkBulkFailureSchema.from_dict(backlink_bulk_failure_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


