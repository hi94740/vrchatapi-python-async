# GroupAuditLogFileIDChange

A File ID field's value before and after an update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **str** |  | 
**old** | **str** |  | 

## Example

```python
from vrchatapi.models.group_audit_log_file_id_change import GroupAuditLogFileIDChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogFileIDChange from a JSON string
group_audit_log_file_id_change_instance = GroupAuditLogFileIDChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogFileIDChange.to_json())

# convert the object into a dict
group_audit_log_file_id_change_dict = group_audit_log_file_id_change_instance.to_dict()
# create an instance of GroupAuditLogFileIDChange from a dict
group_audit_log_file_id_change_from_dict = GroupAuditLogFileIDChange.from_dict(group_audit_log_file_id_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


