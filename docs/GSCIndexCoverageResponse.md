# GSCIndexCoverageResponse

Index coverage across the property's busiest pages, and what is left.  ``pending`` is how many of the listed pages still carry no verdict, so the caller can invite another pass instead of presenting a partial sample as a complete one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GSCIndexCoverageItemResponse]**](GSCIndexCoverageItemResponse.md) |  | 
**pending** | **int** |  | 
**inspected_now** | **int** |  | 

## Example

```python
from flowhunt.models.gsc_index_coverage_response import GSCIndexCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCIndexCoverageResponse from a JSON string
gsc_index_coverage_response_instance = GSCIndexCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(GSCIndexCoverageResponse.to_json())

# convert the object into a dict
gsc_index_coverage_response_dict = gsc_index_coverage_response_instance.to_dict()
# create an instance of GSCIndexCoverageResponse from a dict
gsc_index_coverage_response_from_dict = GSCIndexCoverageResponse.from_dict(gsc_index_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


