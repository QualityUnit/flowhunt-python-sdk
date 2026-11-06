# AmICitedWatermarkRunRequest

Text submitted to a watermark detector or removal run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | Text to inspect or transform. | 

## Example

```python
from flowhunt.models.am_i_cited_watermark_run_request import AmICitedWatermarkRunRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWatermarkRunRequest from a JSON string
am_i_cited_watermark_run_request_instance = AmICitedWatermarkRunRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedWatermarkRunRequest.to_json())

# convert the object into a dict
am_i_cited_watermark_run_request_dict = am_i_cited_watermark_run_request_instance.to_dict()
# create an instance of AmICitedWatermarkRunRequest from a dict
am_i_cited_watermark_run_request_from_dict = AmICitedWatermarkRunRequest.from_dict(am_i_cited_watermark_run_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


