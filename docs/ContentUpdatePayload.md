# ContentUpdatePayload

The one field every ``*/update`` topic carries that the job needs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 

## Example

```python
from flowhunt.models.content_update_payload import ContentUpdatePayload

# TODO update the JSON string below
json = "{}"
# create an instance of ContentUpdatePayload from a JSON string
content_update_payload_instance = ContentUpdatePayload.from_json(json)
# print the JSON string representation of the object
print(ContentUpdatePayload.to_json())

# convert the object into a dict
content_update_payload_dict = content_update_payload_instance.to_dict()
# create an instance of ContentUpdatePayload from a dict
content_update_payload_from_dict = ContentUpdatePayload.from_dict(content_update_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


