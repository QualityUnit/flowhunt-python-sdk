# LinkPageRefreshResponse

Acknowledgement for one queued page refresh.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**url** | **str** |  | 
**queued** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.link_page_refresh_response import LinkPageRefreshResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPageRefreshResponse from a JSON string
link_page_refresh_response_instance = LinkPageRefreshResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPageRefreshResponse.to_json())

# convert the object into a dict
link_page_refresh_response_dict = link_page_refresh_response_instance.to_dict()
# create an instance of LinkPageRefreshResponse from a dict
link_page_refresh_response_from_dict = LinkPageRefreshResponse.from_dict(link_page_refresh_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


