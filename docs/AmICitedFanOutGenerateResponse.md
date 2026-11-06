# AmICitedFanOutGenerateResponse

Response payload acknowledging a queued fan-out generation request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**prompt_id** | **str** |  | 
**regenerate** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_generate_response import AmICitedFanOutGenerateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutGenerateResponse from a JSON string
am_i_cited_fan_out_generate_response_instance = AmICitedFanOutGenerateResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutGenerateResponse.to_json())

# convert the object into a dict
am_i_cited_fan_out_generate_response_dict = am_i_cited_fan_out_generate_response_instance.to_dict()
# create an instance of AmICitedFanOutGenerateResponse from a dict
am_i_cited_fan_out_generate_response_from_dict = AmICitedFanOutGenerateResponse.from_dict(am_i_cited_fan_out_generate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


