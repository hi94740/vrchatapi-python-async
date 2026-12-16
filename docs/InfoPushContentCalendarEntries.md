# InfoPushContentCalendarEntries


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_cursor** | **str** | Pass back as the &#x60;nextCursor&#x60; query parameter to read the page after this one. | 
**response_type** | **str** |  | 
**results** | [**List[CalendarEvent]**](CalendarEvent.md) |  | 

## Example

```python
from vrchatapi.models.info_push_content_calendar_entries import InfoPushContentCalendarEntries

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushContentCalendarEntries from a JSON string
info_push_content_calendar_entries_instance = InfoPushContentCalendarEntries.from_json(json)
# print the JSON string representation of the object
print(InfoPushContentCalendarEntries.to_json())

# convert the object into a dict
info_push_content_calendar_entries_dict = info_push_content_calendar_entries_instance.to_dict()
# create an instance of InfoPushContentCalendarEntries from a dict
info_push_content_calendar_entries_from_dict = InfoPushContentCalendarEntries.from_dict(info_push_content_calendar_entries_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


