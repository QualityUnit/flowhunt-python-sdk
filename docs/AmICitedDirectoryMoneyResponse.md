# AmICitedDirectoryMoneyResponse

Paid spend in one source currency, never combined with another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**micros** | **int** |  | 
**currency** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_directory_money_response import AmICitedDirectoryMoneyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDirectoryMoneyResponse from a JSON string
am_i_cited_directory_money_response_instance = AmICitedDirectoryMoneyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDirectoryMoneyResponse.to_json())

# convert the object into a dict
am_i_cited_directory_money_response_dict = am_i_cited_directory_money_response_instance.to_dict()
# create an instance of AmICitedDirectoryMoneyResponse from a dict
am_i_cited_directory_money_response_from_dict = AmICitedDirectoryMoneyResponse.from_dict(am_i_cited_directory_money_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


