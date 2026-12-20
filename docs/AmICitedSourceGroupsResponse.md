# AmICitedSourceGroupsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domains** | [**List[AmICitedSourceDomainRow]**](AmICitedSourceDomainRow.md) |  | 
**subreddits** | [**List[AmICitedSourceSubredditRow]**](AmICitedSourceSubredditRow.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_groups_response import AmICitedSourceGroupsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceGroupsResponse from a JSON string
am_i_cited_source_groups_response_instance = AmICitedSourceGroupsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceGroupsResponse.to_json())

# convert the object into a dict
am_i_cited_source_groups_response_dict = am_i_cited_source_groups_response_instance.to_dict()
# create an instance of AmICitedSourceGroupsResponse from a dict
am_i_cited_source_groups_response_from_dict = AmICitedSourceGroupsResponse.from_dict(am_i_cited_source_groups_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


