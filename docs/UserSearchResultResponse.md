# UserSearchResultResponse

One hit in the recipient picker.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** |  | 
**email** | **str** |  | 
**name** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.user_search_result_response import UserSearchResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UserSearchResultResponse from a JSON string
user_search_result_response_instance = UserSearchResultResponse.from_json(json)
# print the JSON string representation of the object
print(UserSearchResultResponse.to_json())

# convert the object into a dict
user_search_result_response_dict = user_search_result_response_instance.to_dict()
# create an instance of UserSearchResultResponse from a dict
user_search_result_response_from_dict = UserSearchResultResponse.from_dict(user_search_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


