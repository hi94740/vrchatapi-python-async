# GroupAuditLogNullableFileIDChange

A File ID field's value before and after an update, `null` where the field was unset.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **str** |  | 
**old** | **str** |  | 

## Example

```python
from vrchatapi.models.group_audit_log_nullable_file_id_change import GroupAuditLogNullableFileIDChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogNullableFileIDChange from a JSON string
group_audit_log_nullable_file_id_change_instance = GroupAuditLogNullableFileIDChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogNullableFileIDChange.to_json())

# convert the object into a dict
group_audit_log_nullable_file_id_change_dict = group_audit_log_nullable_file_id_change_instance.to_dict()
# create an instance of GroupAuditLogNullableFileIDChange from a dict
group_audit_log_nullable_file_id_change_from_dict = GroupAuditLogNullableFileIDChange.from_dict(group_audit_log_nullable_file_id_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


