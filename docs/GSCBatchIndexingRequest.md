# GSCBatchIndexingRequest

A Google-limited batch of URL indexing requests.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**urls** | [**List[GSCIndexingItem]**](GSCIndexingItem.md) |  | 

## Example

```python
from flowhunt.models.gsc_batch_indexing_request import GSCBatchIndexingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GSCBatchIndexingRequest from a JSON string
gsc_batch_indexing_request_instance = GSCBatchIndexingRequest.from_json(json)
# print the JSON string representation of the object
print(GSCBatchIndexingRequest.to_json())

# convert the object into a dict
gsc_batch_indexing_request_dict = gsc_batch_indexing_request_instance.to_dict()
# create an instance of GSCBatchIndexingRequest from a dict
gsc_batch_indexing_request_from_dict = GSCBatchIndexingRequest.from_dict(gsc_batch_indexing_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


