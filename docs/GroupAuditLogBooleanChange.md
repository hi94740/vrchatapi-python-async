# GroupAuditLogBooleanChange

A boolean field's value before and after an update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **bool** |  | 
**old** | **bool** |  | 

## Example

```python
from vrchatapi.models.group_audit_log_boolean_change import GroupAuditLogBooleanChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogBooleanChange from a JSON string
group_audit_log_boolean_change_instance = GroupAuditLogBooleanChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogBooleanChange.to_json())

# convert the object into a dict
group_audit_log_boolean_change_dict = group_audit_log_boolean_change_instance.to_dict()
# create an instance of GroupAuditLogBooleanChange from a dict
group_audit_log_boolean_change_from_dict = GroupAuditLogBooleanChange.from_dict(group_audit_log_boolean_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


