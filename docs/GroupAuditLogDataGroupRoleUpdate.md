# GroupAuditLogDataGroupRoleUpdate

Carries only the fields the update changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 
**is_added_on_join** | [**GroupAuditLogBooleanChange**](GroupAuditLogBooleanChange.md) |  | [optional] 
**is_self_assignable** | [**GroupAuditLogBooleanChange**](GroupAuditLogBooleanChange.md) |  | [optional] 
**name** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 
**order** | [**GroupAuditLogIntegerChange**](GroupAuditLogIntegerChange.md) |  | [optional] 
**permissions** | [**GroupAuditLogStringListChange**](GroupAuditLogStringListChange.md) |  | [optional] 
**requires_two_factor** | [**GroupAuditLogBooleanChange**](GroupAuditLogBooleanChange.md) |  | [optional] 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_role_update import GroupAuditLogDataGroupRoleUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupRoleUpdate from a JSON string
group_audit_log_data_group_role_update_instance = GroupAuditLogDataGroupRoleUpdate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupRoleUpdate.to_json())

# convert the object into a dict
group_audit_log_data_group_role_update_dict = group_audit_log_data_group_role_update_instance.to_dict()
# create an instance of GroupAuditLogDataGroupRoleUpdate from a dict
group_audit_log_data_group_role_update_from_dict = GroupAuditLogDataGroupRoleUpdate.from_dict(group_audit_log_data_group_role_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


