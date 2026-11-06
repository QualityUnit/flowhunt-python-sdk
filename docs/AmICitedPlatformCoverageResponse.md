# AmICitedPlatformCoverageResponse

One engine's coverage over the window, and the counts behind it.  Never blended with another engine's: Google and Bing anonymise differently, and one percentage across both would describe neither.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**site_clicks** | **int** |  | [optional] 
**site_impressions** | **int** |  | [optional] 
**named_clicks** | **int** |  | [optional] [default to 0]
**named_impressions** | **int** |  | [optional] [default to 0]
**page_clicks** | **int** |  | [optional] [default to 0]
**page_impressions** | **int** |  | [optional] [default to 0]
**query_coverage** | **float** |  | [optional] 
**page_coverage** | **float** |  | [optional] 
**imported_from** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_platform_coverage_response import AmICitedPlatformCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformCoverageResponse from a JSON string
am_i_cited_platform_coverage_response_instance = AmICitedPlatformCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_platform_coverage_response_dict = am_i_cited_platform_coverage_response_instance.to_dict()
# create an instance of AmICitedPlatformCoverageResponse from a dict
am_i_cited_platform_coverage_response_from_dict = AmICitedPlatformCoverageResponse.from_dict(am_i_cited_platform_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


