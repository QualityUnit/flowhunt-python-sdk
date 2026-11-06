# AmICitedAuthorityCorrelationPairResponse

One matrix cell: two metrics and how they moved together.  Half the square, because a correlation matrix is symmetric and its diagonal is 1 by definition. `pairs` is per cell: two metrics can be known for different hosts, so one cell can be published while the one beside it is withheld for too small a sample.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_x** | **str** |  | 
**metric_y** | **str** |  | 
**coefficient** | **float** |  | [optional] 
**pairs** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_correlation_pair_response import AmICitedAuthorityCorrelationPairResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityCorrelationPairResponse from a JSON string
am_i_cited_authority_correlation_pair_response_instance = AmICitedAuthorityCorrelationPairResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityCorrelationPairResponse.to_json())

# convert the object into a dict
am_i_cited_authority_correlation_pair_response_dict = am_i_cited_authority_correlation_pair_response_instance.to_dict()
# create an instance of AmICitedAuthorityCorrelationPairResponse from a dict
am_i_cited_authority_correlation_pair_response_from_dict = AmICitedAuthorityCorrelationPairResponse.from_dict(am_i_cited_authority_correlation_pair_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


