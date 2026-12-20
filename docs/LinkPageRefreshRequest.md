# LinkPageRefreshRequest

One domain URL to explicitly regenerate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 

## Example

```python
from flowhunt.models.link_page_refresh_request import LinkPageRefreshRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPageRefreshRequest from a JSON string
link_page_refresh_request_instance = LinkPageRefreshRequest.from_json(json)
# print the JSON string representation of the object
print(LinkPageRefreshRequest.to_json())

# convert the object into a dict
link_page_refresh_request_dict = link_page_refresh_request_instance.to_dict()
# create an instance of LinkPageRefreshRequest from a dict
link_page_refresh_request_from_dict = LinkPageRefreshRequest.from_dict(link_page_refresh_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


