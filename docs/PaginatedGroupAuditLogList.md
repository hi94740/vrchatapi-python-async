# PaginatedGroupAuditLogList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_next** | **bool** | Whether there are more results after this page. | [optional] 
**results** | [**List[GroupAuditLog]**](GroupAuditLog.md) |  | [optional] 
**total_count** | **int** | The total number of results that the query would return if there were no pagination. | [optional] 

## Example

```python
from vrchatapi.models.paginated_group_audit_log_list import PaginatedGroupAuditLogList

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedGroupAuditLogList from a JSON string
paginated_group_audit_log_list_instance = PaginatedGroupAuditLogList.from_json(json)
# print the JSON string representation of the object
print(PaginatedGroupAuditLogList.to_json())

# convert the object into a dict
paginated_group_audit_log_list_dict = paginated_group_audit_log_list_instance.to_dict()
# create an instance of PaginatedGroupAuditLogList from a dict
paginated_group_audit_log_list_from_dict = PaginatedGroupAuditLogList.from_dict(paginated_group_audit_log_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


