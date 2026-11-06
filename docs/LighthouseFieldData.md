# LighthouseFieldData

CrUX field metrics embedded in the PageSpeed response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** |  | [optional] 
**lcp_ms** | **float** |  | [optional] 
**inp_ms** | **float** |  | [optional] 
**cls** | **float** |  | [optional] 
**fcp_ms** | **float** |  | [optional] 
**ttfb_ms** | **float** |  | [optional] 
**lcp_distribution** | **List[object]** |  | [optional] 
**inp_distribution** | **List[object]** |  | [optional] 
**cls_distribution** | **List[object]** |  | [optional] 
**fcp_distribution** | **List[object]** |  | [optional] 
**ttfb_distribution** | **List[object]** |  | [optional] 
**overall** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_field_data import LighthouseFieldData

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseFieldData from a JSON string
lighthouse_field_data_instance = LighthouseFieldData.from_json(json)
# print the JSON string representation of the object
print(LighthouseFieldData.to_json())

# convert the object into a dict
lighthouse_field_data_dict = lighthouse_field_data_instance.to_dict()
# create an instance of LighthouseFieldData from a dict
lighthouse_field_data_from_dict = LighthouseFieldData.from_dict(lighthouse_field_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


