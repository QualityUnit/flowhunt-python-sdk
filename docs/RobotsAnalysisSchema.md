# RobotsAnalysisSchema

robots.txt analysis for the domain origin, plus sitemap totals.  The counters come from the sitemap-freshness store (#7206), not from this review — it lists the declared sitemaps but no longer fetches them. The per-file breakdown that used to live here moved to the Freshness page, which has the daily history to make it worth reading.  The conflict block below comes from the same store (#8305): the sitemap URLs the host's own robots.txt forbids. ``robots_conflicts_checked`` False means the overlap was not evaluated, never that it is clean, and ``robots_disallowed_count`` is ``None`` in that case.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched** | **bool** |  | [optional] [default to False]
**http_status** | **int** |  | [optional] 
**error** | **str** |  | [optional] 
**bots** | [**List[RobotsBotSchema]**](RobotsBotSchema.md) |  | [optional] [default to []]
**sitemaps** | **List[str]** |  | [optional] [default to []]
**sitemaps_in_robots** | **bool** |  | [optional] [default to False]
**sitemaps_loaded** | **int** |  | [optional] [default to 0]
**sitemaps_failed** | **int** |  | [optional] [default to 0]
**sitemap_urls_total** | **int** |  | [optional] [default to 0]
**sitemap_last_checked_at** | **str** | Latest host-wide sitemap crawl attempt, including failed runs; not evidence that each declared sitemap file loaded successfully. | [optional] 
**sitemaps_oversized** | **int** |  | [optional] [default to 0]
**robots_conflicts_checked** | **bool** |  | [optional] [default to False]
**robots_disallowed_count** | **int** |  | [optional] 
**robots_disallowed_samples** | **List[str]** |  | [optional] [default to []]
**robots_bot_conflicts** | [**List[RobotsBotConflictSchema]**](RobotsBotConflictSchema.md) |  | [optional] [default to []]
**sitemaps_disallowed** | **List[str]** |  | [optional] [default to []]
**sitemaps_cross_host** | **List[str]** |  | [optional] [default to []]
**off_host_url_count** | **int** |  | [optional] [default to 0]
**content_signals** | **Dict[str, str]** |  | [optional] 

## Example

```python
from flowhunt.models.robots_analysis_schema import RobotsAnalysisSchema

# TODO update the JSON string below
json = "{}"
# create an instance of RobotsAnalysisSchema from a JSON string
robots_analysis_schema_instance = RobotsAnalysisSchema.from_json(json)
# print the JSON string representation of the object
print(RobotsAnalysisSchema.to_json())

# convert the object into a dict
robots_analysis_schema_dict = robots_analysis_schema_instance.to_dict()
# create an instance of RobotsAnalysisSchema from a dict
robots_analysis_schema_from_dict = RobotsAnalysisSchema.from_dict(robots_analysis_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


