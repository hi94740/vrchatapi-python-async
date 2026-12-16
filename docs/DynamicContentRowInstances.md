# DynamicContentRowInstances


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**platform** | **str** | Usually \&quot;ThisPlatformSupported\&quot;, but can also be other values such as \&quot;all\&quot; or platform specific identifiers. | 
**group_pool** | **str** |  | [optional] 
**min_occupants** | **int** |  | 
**mode** | [**InstanceDiscoveryMode**](InstanceDiscoveryMode.md) |  | 
**n** | **int** |  | 
**params** | **Dict[str, object]** |  | 
**region** | [**InstanceRegion**](InstanceRegion.md) |  | [default to InstanceRegion.US]
**type** | **str** |  | 
**world_pool** | [**InstanceDiscoveryWorldPool**](InstanceDiscoveryWorldPool.md) |  | [optional] 

## Example

```python
from vrchatapi.models.dynamic_content_row_instances import DynamicContentRowInstances

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicContentRowInstances from a JSON string
dynamic_content_row_instances_instance = DynamicContentRowInstances.from_json(json)
# print the JSON string representation of the object
print(DynamicContentRowInstances.to_json())

# convert the object into a dict
dynamic_content_row_instances_dict = dynamic_content_row_instances_instance.to_dict()
# create an instance of DynamicContentRowInstances from a dict
dynamic_content_row_instances_from_dict = DynamicContentRowInstances.from_dict(dynamic_content_row_instances_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


