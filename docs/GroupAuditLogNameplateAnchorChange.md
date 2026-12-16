# GroupAuditLogNameplateAnchorChange

A nameplate anchor before and after an update, `null` where the group had no nameplate image.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | [**GroupNameplateAnchor**](GroupNameplateAnchor.md) |  | 
**old** | [**GroupNameplateAnchor**](GroupNameplateAnchor.md) |  | 

## Example

```python
from vrchatapi.models.group_audit_log_nameplate_anchor_change import GroupAuditLogNameplateAnchorChange

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogNameplateAnchorChange from a JSON string
group_audit_log_nameplate_anchor_change_instance = GroupAuditLogNameplateAnchorChange.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogNameplateAnchorChange.to_json())

# convert the object into a dict
group_audit_log_nameplate_anchor_change_dict = group_audit_log_nameplate_anchor_change_instance.to_dict()
# create an instance of GroupAuditLogNameplateAnchorChange from a dict
group_audit_log_nameplate_anchor_change_from_dict = GroupAuditLogNameplateAnchorChange.from_dict(group_audit_log_nameplate_anchor_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


