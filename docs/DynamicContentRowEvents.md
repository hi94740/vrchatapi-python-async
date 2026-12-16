# DynamicContentRowEvents


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**platform** | **str** | Usually \&quot;ThisPlatformSupported\&quot;, but can also be other values such as \&quot;all\&quot; or platform specific identifiers. | 
**categories** | **List[str]** |  | 
**featured_results** | **str** |  | 
**minimum_interest_count** | **int** |  | 
**minimum_remaining_minutes** | **int** |  | 
**non_featured_results** | **str** |  | 
**params** | **Dict[str, object]** |  | 
**personalized_results** | **str** |  | 
**scope** | **str** |  | 
**tags** | **List[str]** |  | [optional] 
**type** | **str** |  | 
**upcoming_offset_minutes** | **int** |  | 

## Example

```python
from vrchatapi.models.dynamic_content_row_events import DynamicContentRowEvents

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicContentRowEvents from a JSON string
dynamic_content_row_events_instance = DynamicContentRowEvents.from_json(json)
# print the JSON string representation of the object
print(DynamicContentRowEvents.to_json())

# convert the object into a dict
dynamic_content_row_events_dict = dynamic_content_row_events_instance.to_dict()
# create an instance of DynamicContentRowEvents from a dict
dynamic_content_row_events_from_dict = DynamicContentRowEvents.from_dict(dynamic_content_row_events_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


