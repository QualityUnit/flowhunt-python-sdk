# MarketingAccessResponse

Whether the caller may read the Email Marketing console, and whether they may send.  Carries the merge-variable catalogue too: the console needs both the moment it mounts, and shipping them together keeps the UI from hard-coding a list that would silently drift from the backend's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed** | **bool** |  | [optional] [default to False]
**can_send** | **bool** |  | [optional] [default to False]
**variables** | [**List[MarketingVariableResponse]**](MarketingVariableResponse.md) |  | [optional] [default to []]
**products** | [**List[ProductBrandingResponse]**](ProductBrandingResponse.md) |  | [optional] [default to []]
**blocks** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.marketing_access_response import MarketingAccessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingAccessResponse from a JSON string
marketing_access_response_instance = MarketingAccessResponse.from_json(json)
# print the JSON string representation of the object
print(MarketingAccessResponse.to_json())

# convert the object into a dict
marketing_access_response_dict = marketing_access_response_instance.to_dict()
# create an instance of MarketingAccessResponse from a dict
marketing_access_response_from_dict = MarketingAccessResponse.from_dict(marketing_access_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


