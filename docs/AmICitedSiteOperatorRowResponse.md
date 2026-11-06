# AmICitedSiteOperatorRowResponse

One domain at one polarity, and the traffic of the searches naming it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site** | **str** |  | 
**polarity** | [**SiteOperatorPolarity**](SiteOperatorPolarity.md) |  | 
**query_count** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**position** | **float** |  | 
**is_own_domain** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_site_operator_row_response import AmICitedSiteOperatorRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSiteOperatorRowResponse from a JSON string
am_i_cited_site_operator_row_response_instance = AmICitedSiteOperatorRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSiteOperatorRowResponse.to_json())

# convert the object into a dict
am_i_cited_site_operator_row_response_dict = am_i_cited_site_operator_row_response_instance.to_dict()
# create an instance of AmICitedSiteOperatorRowResponse from a dict
am_i_cited_site_operator_row_response_from_dict = AmICitedSiteOperatorRowResponse.from_dict(am_i_cited_site_operator_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


