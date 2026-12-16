# GroupAuditLogJoinStateChange

A join state field's value before and after an update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | [**GroupJoinState**](GroupJoinState.md) |  | [default to GroupJoinState.OPEN]
**old** | [**GroupJoinState**](GroupJoinState.md) |  | [default to GroupJoinState.OPEN]

## Example

```python
from vrchatapi.models.group_audit_log_join_state_change import GroupAuditLogJoinStateChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogJoinStateChange from a JSON string
group_audit_log_join_state_change_instance = GroupAuditLogJoinStateChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogJoinStateChange.to_json())

# convert the object into a dict
group_audit_log_join_state_change_dict = group_audit_log_join_state_change_instance.to_dict()
# create an instance of GroupAuditLogJoinStateChange from a dict
group_audit_log_join_state_change_from_dict = GroupAuditLogJoinStateChange.from_dict(group_audit_log_join_state_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


