# GroupAuditLogDataGroupPostUpdate

Carries only the fields the update changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**editor_id** | [**GroupAuditLogUserIdChange**](GroupAuditLogUserIdChange.md) |  | [optional] 
**text** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 
**title** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_post_update import GroupAuditLogDataGroupPostUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupPostUpdate from a JSON string
group_audit_log_data_group_post_update_instance = GroupAuditLogDataGroupPostUpdate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupPostUpdate.to_json())

# convert the object into a dict
group_audit_log_data_group_post_update_dict = group_audit_log_data_group_post_update_instance.to_dict()
# create an instance of GroupAuditLogDataGroupPostUpdate from a dict
group_audit_log_data_group_post_update_from_dict = GroupAuditLogDataGroupPostUpdate.from_dict(group_audit_log_data_group_post_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


