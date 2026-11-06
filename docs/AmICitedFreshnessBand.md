# AmICitedFreshnessBand

Citation performance of the cited URLs in one freshness band.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **str** |  | 
**url_count** | **int** |  | 
**citations** | **int** |  | 
**avg_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_freshness_band import AmICitedFreshnessBand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFreshnessBand from a JSON string
am_i_cited_freshness_band_instance = AmICitedFreshnessBand.from_json(json)
# print the JSON string representation of the object
print(AmICitedFreshnessBand.to_json())

# convert the object into a dict
am_i_cited_freshness_band_dict = am_i_cited_freshness_band_instance.to_dict()
# create an instance of AmICitedFreshnessBand from a dict
am_i_cited_freshness_band_from_dict = AmICitedFreshnessBand.from_dict(am_i_cited_freshness_band_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


