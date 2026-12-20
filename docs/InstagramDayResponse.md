# InstagramDayResponse

One stored day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_date** | **date** |  | 
**reach** | **int** |  | [optional] 
**views** | **int** |  | [optional] 
**accounts_engaged** | **int** |  | [optional] 
**total_interactions** | **int** |  | [optional] 
**likes** | **int** |  | [optional] 
**comments** | **int** |  | [optional] 
**shares** | **int** |  | [optional] 
**saves** | **int** |  | [optional] 
**replies** | **int** |  | [optional] 
**profile_links_taps** | **int** |  | [optional] 
**follows** | **int** |  | [optional] 
**unfollows** | **int** |  | [optional] 
**followers_count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.instagram_day_response import InstagramDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InstagramDayResponse from a JSON string
instagram_day_response_instance = InstagramDayResponse.from_json(json)
# print the JSON string representation of the object
print(InstagramDayResponse.to_json())

# convert the object into a dict
instagram_day_response_dict = instagram_day_response_instance.to_dict()
# create an instance of InstagramDayResponse from a dict
instagram_day_response_from_dict = InstagramDayResponse.from_dict(instagram_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


