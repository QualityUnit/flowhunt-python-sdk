# RunnerListResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[RunnerResponse]**](RunnerResponse.md) |  | 

## Example

```python
from flowhunt.models.runner_list_response import RunnerListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerListResponse from a JSON string
runner_list_response_instance = RunnerListResponse.from_json(json)
# print the JSON string representation of the object
print(RunnerListResponse.to_json())

# convert the object into a dict
runner_list_response_dict = runner_list_response_instance.to_dict()
# create an instance of RunnerListResponse from a dict
runner_list_response_from_dict = RunnerListResponse.from_dict(runner_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


