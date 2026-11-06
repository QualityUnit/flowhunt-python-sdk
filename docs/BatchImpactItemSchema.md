# BatchImpactItemSchema

One event's before/after association, for the list and calendar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_key** | **str** |  | 
**lead_up** | [**BatchWindowResultSchema**](BatchWindowResultSchema.md) |  | 
**after** | [**BatchWindowResultSchema**](BatchWindowResultSchema.md) |  | 

## Example

```python
from flowhunt.models.batch_impact_item_schema import BatchImpactItemSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BatchImpactItemSchema from a JSON string
batch_impact_item_schema_instance = BatchImpactItemSchema.from_json(json)
# print the JSON string representation of the object
print(BatchImpactItemSchema.to_json())

# convert the object into a dict
batch_impact_item_schema_dict = batch_impact_item_schema_instance.to_dict()
# create an instance of BatchImpactItemSchema from a dict
batch_impact_item_schema_from_dict = BatchImpactItemSchema.from_dict(batch_impact_item_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


