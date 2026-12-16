# InfoPushData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_source** | [**InfoPushDataContentSource**](InfoPushDataContentSource.md) |  | [optional] 
**controls** | [**List[InfoPushDataControl]**](InfoPushDataControl.md) |  | [optional] 
**image_url** | **str** |  | [optional] 
**on_pressed** | [**InfoPushDataClickable**](InfoPushDataClickable.md) |  | [optional] 
**presentation** | [**InfoPushDataPresentation**](InfoPushDataPresentation.md) |  | [optional] 
**schema_version** | **int** |  | [optional] 
**subtitle** | **str** |  | [optional] 
**thumbnail_image_url** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**author_name** | **str** |  | [optional] 
**avatar_id** | **str** |  | [optional] 
**banner_image_url** | **str** |  | [optional] 
**final_name** | **str** |  | [optional] 
**icon_image_url** | **str** |  | [optional] 
**override_name** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**name** | **object** |  | [optional] 
**tooltip_description** | **object** |  | [optional] 
**description** | **object** |  | [optional] 
**ips_query** | [**InfoPushIpsQuery**](InfoPushIpsQuery.md) |  | [optional] 
**is_new** | **bool** |  | [optional] 
**content_list** | [**DynamicContentRow**](DynamicContentRow.md) |  | [optional] 
**rows** | **int** | Number of rows to render. | [optional] 
**article** | [**InfoPushDataArticle**](InfoPushDataArticle.md) |  | [optional] 
**category** | **str** |  | [optional] 
**weight** | **int** |  | [optional] 
**categories** | [**List[InfoPushDataCategory]**](InfoPushDataCategory.md) |  | [optional] 
**featured_avatar_category_id** | **str** |  | [optional] 
**hover_to_join** | **bool** |  | [optional] 
**short_name** | **object** |  | [optional] 
**disclaimer_text** | **str** |  | [optional] 
**domain_list** | [**List[InfoPushDataDomain]**](InfoPushDataDomain.md) |  | [optional] 
**world_tag** | **str** |  | [optional] 
**search** | [**InfoPushDataSearch**](InfoPushDataSearch.md) |  | [optional] 
**listing_ids** | **List[str]** |  | [optional] 
**version** | **str** |  | [optional] 
**body** | **str** |  | [optional] 
**cta** | [**InfoPushDataCallToAction**](InfoPushDataCallToAction.md) |  | [optional] 
**delivery_behavior** | [**InfoPushDataDeliveryBehavior**](InfoPushDataDeliveryBehavior.md) |  | [optional] 
**image_file_id** | **str** |  | [optional] 
**media_type** | **str** |  | [optional] 
**promotion** | [**InfoPushDataPromotion**](InfoPushDataPromotion.md) |  | [optional] 
**show_in_world_ids** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**template** | **str** |  | [optional] 
**video_file_id** | **str** |  | [optional] 
**video_url** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_data import InfoPushData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushData from a JSON string
info_push_data_instance = InfoPushData.from_json(json)
# print the JSON string representation of the object
print(InfoPushData.to_json())

# convert the object into a dict
info_push_data_dict = info_push_data_instance.to_dict()
# create an instance of InfoPushData from a dict
info_push_data_from_dict = InfoPushData.from_dict(info_push_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


