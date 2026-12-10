# V1DraftsResource

Saved draft payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**V1DraftsDraft**](V1DraftsDraft.md) |  | 

## Example

```python
from hostinger_mail_api.models.v1_drafts_resource import V1DraftsResource

# TODO update the JSON string below
json = "{}"
# create an instance of V1DraftsResource from a JSON string
v1_drafts_resource_instance = V1DraftsResource.from_json(json)
# print the JSON string representation of the object
print(V1DraftsResource.to_json())

# convert the object into a dict
v1_drafts_resource_dict = v1_drafts_resource_instance.to_dict()
# create an instance of V1DraftsResource from a dict
v1_drafts_resource_from_dict = V1DraftsResource.from_dict(v1_drafts_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


