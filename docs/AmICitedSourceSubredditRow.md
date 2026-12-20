# AmICitedSourceSubredditRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**threads** | **int** |  | 
**citations** | **int** |  | 
**share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_subreddit_row import AmICitedSourceSubredditRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceSubredditRow from a JSON string
am_i_cited_source_subreddit_row_instance = AmICitedSourceSubredditRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceSubredditRow.to_json())

# convert the object into a dict
am_i_cited_source_subreddit_row_dict = am_i_cited_source_subreddit_row_instance.to_dict()
# create an instance of AmICitedSourceSubredditRow from a dict
am_i_cited_source_subreddit_row_from_dict = AmICitedSourceSubredditRow.from_dict(am_i_cited_source_subreddit_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


