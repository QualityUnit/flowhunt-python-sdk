# KeywordMonthlySearch

Search volume of one calendar month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**year** | **int** |  | 
**month** | **int** |  | 
**search_volume** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_monthly_search import KeywordMonthlySearch

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordMonthlySearch from a JSON string
keyword_monthly_search_instance = KeywordMonthlySearch.from_json(json)
# print the JSON string representation of the object
print(KeywordMonthlySearch.to_json())

# convert the object into a dict
keyword_monthly_search_dict = keyword_monthly_search_instance.to_dict()
# create an instance of KeywordMonthlySearch from a dict
keyword_monthly_search_from_dict = KeywordMonthlySearch.from_dict(keyword_monthly_search_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


