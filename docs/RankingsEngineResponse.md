# RankingsEngineResponse

One AI engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.rankings_engine_response import RankingsEngineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsEngineResponse from a JSON string
rankings_engine_response_instance = RankingsEngineResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsEngineResponse.to_json())

# convert the object into a dict
rankings_engine_response_dict = rankings_engine_response_instance.to_dict()
# create an instance of RankingsEngineResponse from a dict
rankings_engine_response_from_dict = RankingsEngineResponse.from_dict(rankings_engine_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


