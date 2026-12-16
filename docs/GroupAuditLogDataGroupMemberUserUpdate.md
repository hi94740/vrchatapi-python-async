# GroupAuditLogDataGroupMemberUserUpdate

Carries only the fields the update changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**manager_notes** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_member_user_update import GroupAuditLogDataGroupMemberUserUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupMemberUserUpdate from a JSON string
group_audit_log_data_group_member_user_update_instance = GroupAuditLogDataGroupMemberUserUpdate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupMemberUserUpdate.to_json())

# convert the object into a dict
group_audit_log_data_group_member_user_update_dict = group_audit_log_data_group_member_user_update_instance.to_dict()
# create an instance of GroupAuditLogDataGroupMemberUserUpdate from a dict
group_audit_log_data_group_member_user_update_from_dict = GroupAuditLogDataGroupMemberUserUpdate.from_dict(group_audit_log_data_group_member_user_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


