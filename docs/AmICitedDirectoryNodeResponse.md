# AmICitedDirectoryNodeResponse

One directory, carrying the totals of every URL beneath it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory** | **str** |  | 
**url_count** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**paid_clicks** | **int** |  | 
**paid_impressions** | **int** |  | 
**paid_conversions** | **float** |  | 
**paid_spend** | [**List[AmICitedDirectoryMoneyResponse]**](AmICitedDirectoryMoneyResponse.md) |  | [optional] 
**has_children** | **bool** |  | 
**previous_clicks** | **int** |  | [optional] 
**previous_impressions** | **int** |  | [optional] 
**previous_paid_clicks** | **int** |  | [optional] 
**previous_paid_impressions** | **int** |  | [optional] 
**previous_paid_spend** | [**List[AmICitedDirectoryMoneyResponse]**](AmICitedDirectoryMoneyResponse.md) |  | [optional] 
**previous_url_count** | **int** |  | [optional] 
**previous_average_position** | **float** |  | [optional] 
**clicks_change** | **float** |  | [optional] 
**visits** | **int** |  | [optional] 
**attributed_conversions** | **int** |  | [optional] 
**revenue** | [**List[AmICitedDirectoryMoneyResponse]**](AmICitedDirectoryMoneyResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_directory_node_response import AmICitedDirectoryNodeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDirectoryNodeResponse from a JSON string
am_i_cited_directory_node_response_instance = AmICitedDirectoryNodeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDirectoryNodeResponse.to_json())

# convert the object into a dict
am_i_cited_directory_node_response_dict = am_i_cited_directory_node_response_instance.to_dict()
# create an instance of AmICitedDirectoryNodeResponse from a dict
am_i_cited_directory_node_response_from_dict = AmICitedDirectoryNodeResponse.from_dict(am_i_cited_directory_node_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


