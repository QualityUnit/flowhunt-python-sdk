# GSCIndexingRequest

One scoped URL indexing request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**type** | **str** |  | [optional] [default to 'URL_UPDATED']
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 

## Example

```python
from flowhunt.models.gsc_indexing_request import GSCIndexingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GSCIndexingRequest from a JSON string
gsc_indexing_request_instance = GSCIndexingRequest.from_json(json)
# print the JSON string representation of the object
print(GSCIndexingRequest.to_json())

# convert the object into a dict
gsc_indexing_request_dict = gsc_indexing_request_instance.to_dict()
# create an instance of GSCIndexingRequest from a dict
gsc_indexing_request_from_dict = GSCIndexingRequest.from_dict(gsc_indexing_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


