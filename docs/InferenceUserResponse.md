# InferenceUserResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | The ID of the user | 
**username** | **str** | The display name of the user | 
**email** | **str** | The email of the user | [optional] 
**avatar_url** | **str** | The avatar URL of the user | [optional] 

## Example

```python
from flowhunt.models.inference_user_response import InferenceUserResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InferenceUserResponse from a JSON string
inference_user_response_instance = InferenceUserResponse.from_json(json)
# print the JSON string representation of the object
print(InferenceUserResponse.to_json())

# convert the object into a dict
inference_user_response_dict = inference_user_response_instance.to_dict()
# create an instance of InferenceUserResponse from a dict
inference_user_response_from_dict = InferenceUserResponse.from_dict(inference_user_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


