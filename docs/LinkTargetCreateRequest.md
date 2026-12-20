# LinkTargetCreateRequest

A page of the domain to add to its priority list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | [optional] 
**target_links** | **int** | How many external links the page should get | [optional] 
**max_new_links_per_month** | **int** | How many new links the page may gain in 30 days | [optional] 
**note** | **str** |  | [optional] 
**only_if_empty** | **bool** | Reject if the domain already has a priority page | [optional] [default to False]

## Example

```python
from flowhunt.models.link_target_create_request import LinkTargetCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetCreateRequest from a JSON string
link_target_create_request_instance = LinkTargetCreateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkTargetCreateRequest.to_json())

# convert the object into a dict
link_target_create_request_dict = link_target_create_request_instance.to_dict()
# create an instance of LinkTargetCreateRequest from a dict
link_target_create_request_from_dict = LinkTargetCreateRequest.from_dict(link_target_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


