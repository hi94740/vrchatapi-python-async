# InstanceOptions

The categories an instance can be listed under and the vibes it can be tagged with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**categories** | [**List[InstanceCategory]**](InstanceCategory.md) |  | 
**vibes** | [**List[InstanceVibe]**](InstanceVibe.md) |  | 

## Example

```python
from vrchatapi.models.instance_options import InstanceOptions

# TODO update the JSON string below
json = "{}"
# create an instance of InstanceOptions from a JSON string
instance_options_instance = InstanceOptions.from_json(json)
# print the JSON string representation of the object
print(InstanceOptions.to_json())

# convert the object into a dict
instance_options_dict = instance_options_instance.to_dict()
# create an instance of InstanceOptions from a dict
instance_options_from_dict = InstanceOptions.from_dict(instance_options_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


