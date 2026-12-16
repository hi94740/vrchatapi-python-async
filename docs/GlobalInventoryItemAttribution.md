# GlobalInventoryItemAttribution


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**creator** | [**GlobalInventoryItemAttributionCreator**](GlobalInventoryItemAttributionCreator.md) |  | 

## Example

```python
from vrchatapi.models.global_inventory_item_attribution import GlobalInventoryItemAttribution

# TODO update the JSON string below
json = "{}"
# create an instance of GlobalInventoryItemAttribution from a JSON string
global_inventory_item_attribution_instance = GlobalInventoryItemAttribution.from_json(json)
# print the JSON string representation of the object
print(GlobalInventoryItemAttribution.to_json())

# convert the object into a dict
global_inventory_item_attribution_dict = global_inventory_item_attribution_instance.to_dict()
# create an instance of GlobalInventoryItemAttribution from a dict
global_inventory_item_attribution_from_dict = GlobalInventoryItemAttribution.from_dict(global_inventory_item_attribution_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


