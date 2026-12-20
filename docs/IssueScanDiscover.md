# IssueScanDiscover

What robots.txt, the sitemaps and llms.txt said.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**robots_found** | **bool** |  | [optional] 
**sitemaps_found** | **int** |  | [optional] 
**sitemaps_read** | **int** |  | [optional] 
**llms_txt_present** | **bool** |  | [optional] 
**url_count** | **int** |  | [optional] 
**url_count_is_lower_bound** | **bool** |  | [optional] [default to False]
**tree** | [**List[SitemapTreeNode]**](SitemapTreeNode.md) |  | [optional] 
**other_url_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.issue_scan_discover import IssueScanDiscover

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanDiscover from a JSON string
issue_scan_discover_instance = IssueScanDiscover.from_json(json)
# print the JSON string representation of the object
print(IssueScanDiscover.to_json())

# convert the object into a dict
issue_scan_discover_dict = issue_scan_discover_instance.to_dict()
# create an instance of IssueScanDiscover from a dict
issue_scan_discover_from_dict = IssueScanDiscover.from_dict(issue_scan_discover_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


