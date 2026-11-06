# RunnerRegisterResponse

`POST /v2/runners/register` payload — combines the new runner row with a fresh runner-scoped OAuth2 token pair. The daemon persists the token pair to `~/.flowhunt/config.json` and uses it from then on; the bootstrap token used to make this call is revoked server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner** | [**RunnerResponse**](RunnerResponse.md) |  | 
**access_token** | **str** |  | 
**refresh_token** | **str** |  | [optional] 
**token_type** | **str** |  | [optional] [default to 'bearer']
**expires_in** | **int** |  | 
**mcp_url** | **str** |  | 

## Example

```python
from flowhunt.models.runner_register_response import RunnerRegisterResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerRegisterResponse from a JSON string
runner_register_response_instance = RunnerRegisterResponse.from_json(json)
# print the JSON string representation of the object
print(RunnerRegisterResponse.to_json())

# convert the object into a dict
runner_register_response_dict = runner_register_response_instance.to_dict()
# create an instance of RunnerRegisterResponse from a dict
runner_register_response_from_dict = RunnerRegisterResponse.from_dict(runner_register_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


