# GroupAuditLogDataGroupCalendarEventCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_type** | [**CalendarEventAccess**](CalendarEventAccess.md) |  | [default to CalendarEventAccess.PUBLIC]
**description** | **str** | The description of the calendar event. | 
**image_id** | **str** |  | 
**title** | **str** | The title of the calendar event. | 
**type** | **str** | The type of calendar entry. | 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_calendar_event_create import GroupAuditLogDataGroupCalendarEventCreate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupCalendarEventCreate from a JSON string
group_audit_log_data_group_calendar_event_create_instance = GroupAuditLogDataGroupCalendarEventCreate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupCalendarEventCreate.to_json())

# convert the object into a dict
group_audit_log_data_group_calendar_event_create_dict = group_audit_log_data_group_calendar_event_create_instance.to_dict()
# create an instance of GroupAuditLogDataGroupCalendarEventCreate from a dict
group_audit_log_data_group_calendar_event_create_from_dict = GroupAuditLogDataGroupCalendarEventCreate.from_dict(group_audit_log_data_group_calendar_event_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


