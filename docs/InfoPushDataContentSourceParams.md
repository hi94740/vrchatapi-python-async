# InfoPushDataContentSourceParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**featured_results** | [**CalendarEventDiscoveryInclusion**](CalendarEventDiscoveryInclusion.md) |  | [optional] [default to CalendarEventDiscoveryInclusion.INCLUDE]
**minimum_interest_count** | **int** |  | [optional] 
**require_linked_instance** | **bool** |  | [optional] 
**scope** | [**CalendarEventDiscoveryScope**](CalendarEventDiscoveryScope.md) |  | [optional] [default to CalendarEventDiscoveryScope.UPCOMING]
**upcoming_offset_minutes** | **int** |  | [optional] 
**upcoming_sort** | [**CalendarEventDiscoverySort**](CalendarEventDiscoverySort.md) |  | [optional] 
**any_world_tag** | **List[str]** |  | [optional] 
**boost** | [**List[InstanceDiscoveryBoost]**](InstanceDiscoveryBoost.md) |  | [optional] 
**capacity_limit** | [**InstanceDiscoveryCapacityLimit**](InstanceDiscoveryCapacityLimit.md) |  | [optional] 
**group_hosted** | **bool** |  | [optional] 
**max_occupants** | **int** |  | [optional] 
**min_occupants** | **int** |  | [optional] 
**min_spots_left** | **int** |  | [optional] 
**min_spread** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**mode** | [**InstanceDiscoveryMode**](InstanceDiscoveryMode.md) |  | [optional] 
**n** | **int** |  | [optional] 
**not_world_tag** | **List[str]** |  | [optional] 
**world_id** | **List[str]** |  | [optional] 
**world_pool** | [**InstanceDiscoveryWorldPool**](InstanceDiscoveryWorldPool.md) |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_data_content_source_params import InfoPushDataContentSourceParams

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataContentSourceParams from a JSON string
info_push_data_content_source_params_instance = InfoPushDataContentSourceParams.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataContentSourceParams.to_json())

# convert the object into a dict
info_push_data_content_source_params_dict = info_push_data_content_source_params_instance.to_dict()
# create an instance of InfoPushDataContentSourceParams from a dict
info_push_data_content_source_params_from_dict = InfoPushDataContentSourceParams.from_dict(info_push_data_content_source_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


