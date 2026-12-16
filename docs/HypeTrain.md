# HypeTrain


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**cooldown_seconds** | **int** |  | 
**current_gift_count** | **int** |  | 
**current_level** | **int** |  | 
**end_date** | **datetime** |  | 
**hype_train_id** | **str** |  | 
**levels** | [**List[HypeTrainLevel]**](HypeTrainLevel.md) |  | 
**start_date** | **datetime** |  | 
**total_gift_contributors** | **int** |  | 
**total_gift_goal** | **int** |  | 
**total_gifts_from_you_count** | **int** |  | 

## Example

```python
from vrchatapi.models.hype_train import HypeTrain

# TODO update the JSON string below
json = "{}"
# create an instance of HypeTrain from a JSON string
hype_train_instance = HypeTrain.from_json(json)
# print the JSON string representation of the object
print(HypeTrain.to_json())

# convert the object into a dict
hype_train_dict = hype_train_instance.to_dict()
# create an instance of HypeTrain from a dict
hype_train_from_dict = HypeTrain.from_dict(hype_train_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


