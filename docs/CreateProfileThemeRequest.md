# CreateProfileThemeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**button_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | 
**icon_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | 
**name** | **str** |  | 
**subtext_color** | **str** | Six hexadecimal digits, without a leading &#x60;#&#x60;. | 

## Example

```python
from vrchatapi.models.create_profile_theme_request import CreateProfileThemeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateProfileThemeRequest from a JSON string
create_profile_theme_request_instance = CreateProfileThemeRequest.from_json(json)
# print the JSON string representation of the object
print(CreateProfileThemeRequest.to_json())

# convert the object into a dict
create_profile_theme_request_dict = create_profile_theme_request_instance.to_dict()
# create an instance of CreateProfileThemeRequest from a dict
create_profile_theme_request_from_dict = CreateProfileThemeRequest.from_dict(create_profile_theme_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


