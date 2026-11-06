# AmICitedFanOutGenerateRequest

Request body to (re)generate a prompt's fan-out queries.  ``regenerate=False`` (the default) is a no-op when the prompt already has fan-out; ``regenerate=True`` drops it and rebuilds from the latest data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**regenerate** | **bool** | Drop existing fan-out and rebuild from the latest data | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_fan_out_generate_request import AmICitedFanOutGenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutGenerateRequest from a JSON string
am_i_cited_fan_out_generate_request_instance = AmICitedFanOutGenerateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutGenerateRequest.to_json())

# convert the object into a dict
am_i_cited_fan_out_generate_request_dict = am_i_cited_fan_out_generate_request_instance.to_dict()
# create an instance of AmICitedFanOutGenerateRequest from a dict
am_i_cited_fan_out_generate_request_from_dict = AmICitedFanOutGenerateRequest.from_dict(am_i_cited_fan_out_generate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


