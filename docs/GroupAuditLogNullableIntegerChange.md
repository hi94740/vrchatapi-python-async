# GroupAuditLogNullableIntegerChange

An integer field's value before and after an update, `null` where the field was unset.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **int** |  | 
**old** | **int** |  | 

## Example

```python
from vrchatapi.models.group_audit_log_nullable_integer_change import GroupAuditLogNullableIntegerChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogNullableIntegerChange from a JSON string
group_audit_log_nullable_integer_change_instance = GroupAuditLogNullableIntegerChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogNullableIntegerChange.to_json())

# convert the object into a dict
group_audit_log_nullable_integer_change_dict = group_audit_log_nullable_integer_change_instance.to_dict()
# create an instance of GroupAuditLogNullableIntegerChange from a dict
group_audit_log_nullable_integer_change_from_dict = GroupAuditLogNullableIntegerChange.from_dict(group_audit_log_nullable_integer_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


