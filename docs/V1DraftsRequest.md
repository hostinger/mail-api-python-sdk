# V1DraftsRequest

Draft message payload. Every field is optional, so a draft can be saved before it has recipients, a subject or a body. The sender is always the mailbox address.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **List[str]** | Primary recipient email addresses. | [optional] 
**display_name** | **str** | Sender display name shown in the From header alongside the mailbox address. | [optional] 
**cc** | **List[str]** | Carbon-copy recipient email addresses. | [optional] 
**bcc** | **List[str]** | Blind-carbon-copy recipient email addresses. | [optional] 
**subject** | **str** | Message subject line. | [optional] 
**text** | **str** | Plain-text body. text and html together are limited to 2 MiB. | [optional] 
**html** | **str** | HTML body. Inline images are referenced via cid: URLs matching attachment cid values. text and html together are limited to 2 MiB. | [optional] 
**attachments** | [**List[V1SendAttachment]**](V1SendAttachment.md) | Files to attach, at most 100 and 30 MiB for the whole message. Inline images set cid; regular attachments omit it. | [optional] 

## Example

```python
from hostinger_mail_api.models.v1_drafts_request import V1DraftsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of V1DraftsRequest from a JSON string
v1_drafts_request_instance = V1DraftsRequest.from_json(json)
# print the JSON string representation of the object
print(V1DraftsRequest.to_json())

# convert the object into a dict
v1_drafts_request_dict = v1_drafts_request_instance.to_dict()
# create an instance of V1DraftsRequest from a dict
v1_drafts_request_from_dict = V1DraftsRequest.from_dict(v1_drafts_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


