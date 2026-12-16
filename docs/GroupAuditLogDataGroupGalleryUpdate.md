# GroupAuditLogDataGroupGalleryUpdate

Carries only the fields the update changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**members_only** | [**GroupAuditLogBooleanChange**](GroupAuditLogBooleanChange.md) |  | [optional] 
**name** | [**GroupAuditLogStringChange**](GroupAuditLogStringChange.md) |  | [optional] 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_gallery_update import GroupAuditLogDataGroupGalleryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupGalleryUpdate from a JSON string
group_audit_log_data_group_gallery_update_instance = GroupAuditLogDataGroupGalleryUpdate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupGalleryUpdate.to_json())

# convert the object into a dict
group_audit_log_data_group_gallery_update_dict = group_audit_log_data_group_gallery_update_instance.to_dict()
# create an instance of GroupAuditLogDataGroupGalleryUpdate from a dict
group_audit_log_data_group_gallery_update_from_dict = GroupAuditLogDataGroupGalleryUpdate.from_dict(group_audit_log_data_group_gallery_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


