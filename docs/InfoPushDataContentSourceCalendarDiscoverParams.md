# InfoPushDataContentSourceCalendarDiscoverParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**featured_results** | [**CalendarEventDiscoveryInclusion**](CalendarEventDiscoveryInclusion.md) |  | [default to CalendarEventDiscoveryInclusion.INCLUDE]
**minimum_interest_count** | **int** |  | 
**require_linked_instance** | **bool** |  | 
**scope** | [**CalendarEventDiscoveryScope**](CalendarEventDiscoveryScope.md) |  | [default to CalendarEventDiscoveryScope.UPCOMING]
**upcoming_offset_minutes** | **int** |  | 
**upcoming_sort** | [**CalendarEventDiscoverySort**](CalendarEventDiscoverySort.md) |  | 

## Example

```python
from vrchatapi.models.info_push_data_content_source_calendar_discover_params import InfoPushDataContentSourceCalendarDiscoverParams

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceCalendarDiscoverParams from a JSON string
info_push_data_content_source_calendar_discover_params_instance = InfoPushDataContentSourceCalendarDiscoverParams.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceCalendarDiscoverParams.to_json())

# convert the object into a dict
info_push_data_content_source_calendar_discover_params_dict = info_push_data_content_source_calendar_discover_params_instance.to_dict()
# create an instance of InfoPushDataContentSourceCalendarDiscoverParams from a dict
info_push_data_content_source_calendar_discover_params_from_dict = InfoPushDataContentSourceCalendarDiscoverParams.from_dict(info_push_data_content_source_calendar_discover_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


