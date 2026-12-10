# V1DraftsDraft

Where a saved draft is stored. Use folder and uid with the message endpoints to read, move or delete it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uid** | **int** | UID of the draft inside its folder. It changes every time the draft is updated. | 
**folder** | **str** | Path of the folder the draft was saved to. | 

## Example

```python
from hostinger_mail_api.models.v1_drafts_draft import V1DraftsDraft

# TODO update the JSON string below
json = "{}"
# create an instance of V1DraftsDraft from a JSON string
v1_drafts_draft_instance = V1DraftsDraft.from_json(json)
# print the JSON string representation of the object
print(V1DraftsDraft.to_json())

# convert the object into a dict
v1_drafts_draft_dict = v1_drafts_draft_instance.to_dict()
# create an instance of V1DraftsDraft from a dict
v1_drafts_draft_from_dict = V1DraftsDraft.from_dict(v1_drafts_draft_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


