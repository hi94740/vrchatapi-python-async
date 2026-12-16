# GroupAuditLogDataGroupCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**banner_id** | **str** |  | 
**banner_version** | **int** |  | [optional] 
**description** | **str** |  | 
**discoverability** | [**GroupAuditLogDataGroupCreateDiscoverability**](GroupAuditLogDataGroupCreateDiscoverability.md) |  | 
**galleries** | [**List[GroupAuditLogDataGroupCreateGallery]**](GroupAuditLogDataGroupCreateGallery.md) |  | [optional] 
**icon_id** | **str** |  | 
**icon_version** | **int** |  | [optional] 
**join_state** | [**GroupJoinState**](GroupJoinState.md) |  | [default to GroupJoinState.OPEN]
**name** | **str** |  | 
**nameplate_anchor** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**owner_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**privacy** | [**GroupPrivacy**](GroupPrivacy.md) |  | [default to GroupPrivacy.DEFAULT]
**rules** | **str** |  | 
**short_code** | **str** |  | 

## Example

```python
from vrchatapi.models.group_audit_log_data_group_create import GroupAuditLogDataGroupCreate

# TODO update the JSON string below
json = "{}"
# create an instance of GroupAuditLogDataGroupCreate from a JSON string
group_audit_log_data_group_create_instance = GroupAuditLogDataGroupCreate.from_json(json)
# print the JSON string representation of the object
print(GroupAuditLogDataGroupCreate.to_json())

# convert the object into a dict
group_audit_log_data_group_create_dict = group_audit_log_data_group_create_instance.to_dict()
# create an instance of GroupAuditLogDataGroupCreate from a dict
group_audit_log_data_group_create_from_dict = GroupAuditLogDataGroupCreate.from_dict(group_audit_log_data_group_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


