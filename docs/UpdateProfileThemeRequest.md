# UpdateProfileThemeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**button_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | [optional] 
**icon_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | [optional] 
**name** | **str** |  | [optional] 
**subtext_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | [optional] 

## Example

```python
from vrchatapi.models.update_profile_theme_request import UpdateProfileThemeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateProfileThemeRequest from a JSON string
update_profile_theme_request_instance = UpdateProfileThemeRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateProfileThemeRequest.to_json())

# convert the object into a dict
update_profile_theme_request_dict = update_profile_theme_request_instance.to_dict()
# create an instance of UpdateProfileThemeRequest from a dict
update_profile_theme_request_from_dict = UpdateProfileThemeRequest.from_dict(update_profile_theme_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


