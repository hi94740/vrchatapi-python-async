# GlobalInventoryItem

An inventory item flagged `global`. It belongs to no account, so it carries no holder, quantity or timestamps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acquisition** | **str** |  | 
**attribution** | [**GlobalInventoryItemAttribution**](GlobalInventoryItemAttribution.md) |  | 
**collections** | **List[str]** |  | 
**default_attributes** | [**Dict[str, InventoryDefaultAttributesValue]**](InventoryDefaultAttributesValue.md) |  | 
**description** | **str** |  | 
**equip_slot** | **str** |  | [default to '']
**equip_slots** | **List[str]** |  | 
**flags** | **List[str]** |  | 
**id** | **str** |  | 
**image_url** | **str** |  | 
**is_archived** | **bool** |  | 
**is_seen** | **bool** |  | 
**item_type** | **str** |  | [default to 'bundle']
**item_type_label** | **str** |  | 
**metadata** | [**InventoryMetadata**](InventoryMetadata.md) |  | 
**name** | **str** |  | 
**product_id** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | 
**tags** | **List[str]** |  | 
**template_id** | **str** |  | 
**user_attributes** | [**Dict[str, InventoryDefaultAttributesValue]**](InventoryDefaultAttributesValue.md) |  | 
**validate_user_attributes** | **bool** |  | 

## Example

```python
from vrchatapi.models.global_inventory_item import GlobalInventoryItem

# TODO update the JSON string below
json = "{}"
# create an instance of GlobalInventoryItem from a JSON string
global_inventory_item_instance = GlobalInventoryItem.from_json(json)
# print the JSON string representation of the object
print(GlobalInventoryItem.to_json())

# convert the object into a dict
global_inventory_item_dict = global_inventory_item_instance.to_dict()
# create an instance of GlobalInventoryItem from a dict
global_inventory_item_from_dict = GlobalInventoryItem.from_dict(global_inventory_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


