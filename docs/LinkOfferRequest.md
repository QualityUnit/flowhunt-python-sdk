# LinkOfferRequest

The page someone offers a link from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 

## Example

```python
from flowhunt.models.link_offer_request import LinkOfferRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkOfferRequest from a JSON string
link_offer_request_instance = LinkOfferRequest.from_json(json)
# print the JSON string representation of the object
print(LinkOfferRequest.to_json())

# convert the object into a dict
link_offer_request_dict = link_offer_request_instance.to_dict()
# create an instance of LinkOfferRequest from a dict
link_offer_request_from_dict = LinkOfferRequest.from_dict(link_offer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


