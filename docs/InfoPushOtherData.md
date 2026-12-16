# InfoPushOtherData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**body** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**cta** | [**InfoPushDataCallToAction**](InfoPushDataCallToAction.md) |  | [optional] 
**delivery_behavior** | [**InfoPushDataDeliveryBehavior**](InfoPushDataDeliveryBehavior.md) |  | [optional] 
**image_file_id** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**media_type** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**on_pressed** | [**InfoPushDataClickable**](InfoPushDataClickable.md) |  | [optional] 
**promotion** | [**InfoPushDataPromotion**](InfoPushDataPromotion.md) |  | [optional] 
**show_in_world_ids** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**template** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**video_file_id** | **str** |  | [optional] 
**video_url** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_other_data import InfoPushOtherData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushOtherData from a JSON string
info_push_other_data_instance = InfoPushOtherData.from_json(json)
# print the JSON string representation of the object
print(InfoPushOtherData.to_json())

# convert the object into a dict
info_push_other_data_dict = info_push_other_data_instance.to_dict()
# create an instance of InfoPushOtherData from a dict
info_push_other_data_from_dict = InfoPushOtherData.from_dict(info_push_other_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


