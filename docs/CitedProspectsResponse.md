# CitedProspectsResponse

One page of cited prospects.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**total** | **int** |  | 
**has_prompts** | **bool** |  | 
**prospects** | [**List[CitedProspectSchema]**](CitedProspectSchema.md) |  | 

## Example

```python
from flowhunt.models.cited_prospects_response import CitedProspectsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CitedProspectsResponse from a JSON string
cited_prospects_response_instance = CitedProspectsResponse.from_json(json)
# print the JSON string representation of the object
print(CitedProspectsResponse.to_json())

# convert the object into a dict
cited_prospects_response_dict = cited_prospects_response_instance.to_dict()
# create an instance of CitedProspectsResponse from a dict
cited_prospects_response_from_dict = CitedProspectsResponse.from_dict(cited_prospects_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


