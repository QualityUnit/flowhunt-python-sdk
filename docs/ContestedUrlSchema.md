# ContestedUrlSchema

A URL that two different canonical heads both claim as their alternate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**claimed_by** | **List[str]** |  | 

## Example

```python
from flowhunt.models.contested_url_schema import ContestedUrlSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContestedUrlSchema from a JSON string
contested_url_schema_instance = ContestedUrlSchema.from_json(json)
# print the JSON string representation of the object
print(ContestedUrlSchema.to_json())

# convert the object into a dict
contested_url_schema_dict = contested_url_schema_instance.to_dict()
# create an instance of ContestedUrlSchema from a dict
contested_url_schema_from_dict = ContestedUrlSchema.from_dict(contested_url_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


