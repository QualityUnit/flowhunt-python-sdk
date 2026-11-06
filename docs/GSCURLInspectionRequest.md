# GSCURLInspectionRequest

One URL inspection against the mapped property.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**url** | **str** |  | 
**force_refresh** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.gscurl_inspection_request import GSCURLInspectionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GSCURLInspectionRequest from a JSON string
gscurl_inspection_request_instance = GSCURLInspectionRequest.from_json(json)
# print the JSON string representation of the object
print(GSCURLInspectionRequest.to_json())

# convert the object into a dict
gscurl_inspection_request_dict = gscurl_inspection_request_instance.to_dict()
# create an instance of GSCURLInspectionRequest from a dict
gscurl_inspection_request_from_dict = GSCURLInspectionRequest.from_dict(gscurl_inspection_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


