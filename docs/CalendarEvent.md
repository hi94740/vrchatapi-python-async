# CalendarEvent

An event scheduled on a group's calendar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_type** | [**CalendarEventAccess**](CalendarEventAccess.md) |  | [default to CalendarEventAccess.PUBLIC]
**category** | [**CalendarEventCategory**](CalendarEventCategory.md) |  | [default to CalendarEventCategory.OTHER]
**close_instance_after_end_minutes** | **int** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**deleted_at** | **datetime** |  | [optional] 
**description** | **str** |  | 
**duration_in_ms** | **int** |  | [optional] 
**ends_at** | **datetime** |  | 
**featured** | **bool** |  | [optional] 
**guest_early_join_minutes** | **int** |  | [optional] 
**host_early_join_minutes** | **int** |  | [optional] 
**id** | **str** |  | 
**image_id** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**interested_friend_count** | **int** |  | [optional] 
**interested_user_count** | **int** |  | [optional] 
**is_draft** | **bool** |  | [optional] 
**languages** | **List[str]** | Languages that might be spoken at this event | [optional] 
**linked_instance_count** | **int** |  | [optional] 
**occurrence_kind** | [**CalendarEventOccurrenceKind**](CalendarEventOccurrenceKind.md) |  | [optional] [default to CalendarEventOccurrenceKind.SINGLE]
**occurrence_modified** | **bool** |  | [optional] 
**owner_icon_url** | **str** | The icon of the group &#x60;ownerId&#x60; names. | [optional] 
**owner_id** | **str** |  | [optional] 
**owner_name** | **str** | The &#x60;name&#x60; of the group &#x60;ownerId&#x60; names. | [optional] 
**platforms** | [**List[CalendarEventPlatform]**](CalendarEventPlatform.md) |  | [optional] 
**recurrence** | [**CalendarEventRecurrence**](CalendarEventRecurrence.md) |  | [optional] 
**role_ids** | **List[str]** | Group roles that may join this event | [optional] 
**series_id** | **str** |  | [optional] 
**starts_at** | **datetime** |  | 
**tags** | **List[str]** | Custom tags for this event | [optional] 
**title** | **str** |  | 
**type** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**user_interest** | [**CalendarEventUserInterest**](CalendarEventUserInterest.md) |  | [optional] 
**uses_instance_overflow** | **bool** |  | [optional] 

## Example

```python
from vrchatapi.models.calendar_event import CalendarEvent

# TODO update the JSON string below
json = "{}"
# create an instance of CalendarEvent from a JSON string
calendar_event_instance = CalendarEvent.from_json(json)
# print the JSON string representation of the object
print(CalendarEvent.to_json())

# convert the object into a dict
calendar_event_dict = calendar_event_instance.to_dict()
# create an instance of CalendarEvent from a dict
calendar_event_from_dict = CalendarEvent.from_dict(calendar_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


