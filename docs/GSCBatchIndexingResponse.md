# GSCBatchIndexingResponse

Per-item responses from Google's batch indexing request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | **List[Dict[str, object]]** |  | 

## Example

```python
from flowhunt.models.gsc_batch_indexing_response import GSCBatchIndexingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCBatchIndexingResponse from a JSON string
gsc_batch_indexing_response_instance = GSCBatchIndexingResponse.from_json(json)
# print the JSON string representation of the object
print(GSCBatchIndexingResponse.to_json())

# convert the object into a dict
gsc_batch_indexing_response_dict = gsc_batch_indexing_response_instance.to_dict()
# create an instance of GSCBatchIndexingResponse from a dict
gsc_batch_indexing_response_from_dict = GSCBatchIndexingResponse.from_dict(gsc_batch_indexing_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


