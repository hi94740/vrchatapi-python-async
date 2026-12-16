# HypeTrainLevel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**gifts_needed_to_unlock** | **int** |  | 
**level** | **int** |  | 
**reached** | **bool** |  | 

## Example

```python
from vrchatapi.models.hype_train_level import HypeTrainLevel

# TODO update the JSON string below
json = "{}"
# create an instance of HypeTrainLevel from a JSON string
hype_train_level_instance = HypeTrainLevel.from_json(json)
# print the JSON string representation of the object
print(HypeTrainLevel.to_json())

# convert the object into a dict
hype_train_level_dict = hype_train_level_instance.to_dict()
# create an instance of HypeTrainLevel from a dict
hype_train_level_from_dict = HypeTrainLevel.from_dict(hype_train_level_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


