# hostinger_mail_api.DraftsApi

All URIs are relative to *https://api.mail.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_draft**](DraftsApi.md#create_draft) | **POST** /api/v1/mailboxes/{mailboxResourceId}/drafts | Create draft
[**update_draft**](DraftsApi.md#update_draft) | **PUT** /api/v1/mailboxes/{mailboxResourceId}/drafts/{uid} | Update draft


# **create_draft**
> V1DraftsResource create_draft(mailbox_resource_id, v1_drafts_request)

Create draft

Save a message to the Drafts folder of the managed mailbox without sending it. Use it instead of sending when a person should review the message first: they open the draft in their mail client, edit it if needed and send it themselves. Nothing is delivered to the recipients. The response gives the uid and folder of the draft, which address it on the message endpoints.

### Example

* Bearer Authentication (BearerAuth):

```python
import hostinger_mail_api
from hostinger_mail_api.models.v1_drafts_request import V1DraftsRequest
from hostinger_mail_api.models.v1_drafts_resource import V1DraftsResource
from hostinger_mail_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: BearerAuth
configuration = hostinger_mail_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_mail_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_mail_api.DraftsApi(api_client)
    mailbox_resource_id = 'AC1a2b3c4d5e6f7g' # str | Resource ID of the managed mailbox the bearer token is authorized for.
    v1_drafts_request = hostinger_mail_api.V1DraftsRequest() # V1DraftsRequest | 

    try:
        # Create draft
        api_response = api_instance.create_draft(mailbox_resource_id, v1_drafts_request)
        print("The response of DraftsApi->create_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DraftsApi->create_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mailbox_resource_id** | **str**| Resource ID of the managed mailbox the bearer token is authorized for. | 
 **v1_drafts_request** | [**V1DraftsRequest**](V1DraftsRequest.md)|  | 

### Return type

[**V1DraftsResource**](V1DraftsResource.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Draft saved. |  -  |
**401** | Missing or invalid credentials. |  -  |
**403** | Token is not authorized to manage the requested mailbox. |  -  |
**404** | Resource not found. |  -  |
**413** | Request is larger than the endpoint accepts. The &#x60;error&#x60; text names the limit that was exceeded. |  -  |
**422** | Request payload failed validation. &#x60;params&#x60; maps field name to an array of error messages. |  -  |
**429** | Rate limit exceeded. When the &#x60;Retry-After&#x60; header is present, wait that many seconds before retrying. |  * Retry-After - Seconds to wait before the next request. <br>  |
**500** | Server-side failure. |  -  |
**502** | Upstream service is unavailable or returned an unexpected response. |  -  |
**507** | The mailbox is over its storage quota and cannot store the message. Free up space and retry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_draft**
> V1DraftsResource update_draft(mailbox_resource_id, uid, v1_drafts_request)

Update draft

Replace a draft in the Drafts folder of the managed mailbox with new content. The body is the complete new draft, not a patch: a field left out is empty in the result, attachments included. The draft gets a new uid, returned in the response, and the uid in the path stops existing, so use the returned uid for any later call. Nothing is delivered to the recipients.

### Example

* Bearer Authentication (BearerAuth):

```python
import hostinger_mail_api
from hostinger_mail_api.models.v1_drafts_request import V1DraftsRequest
from hostinger_mail_api.models.v1_drafts_resource import V1DraftsResource
from hostinger_mail_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: BearerAuth
configuration = hostinger_mail_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_mail_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_mail_api.DraftsApi(api_client)
    mailbox_resource_id = 'AC1a2b3c4d5e6f7g' # str | Resource ID of the managed mailbox the bearer token is authorized for.
    uid = 42 # int | UID of the draft to replace, as returned when it was created or last updated.
    v1_drafts_request = hostinger_mail_api.V1DraftsRequest() # V1DraftsRequest | 

    try:
        # Update draft
        api_response = api_instance.update_draft(mailbox_resource_id, uid, v1_drafts_request)
        print("The response of DraftsApi->update_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DraftsApi->update_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mailbox_resource_id** | **str**| Resource ID of the managed mailbox the bearer token is authorized for. | 
 **uid** | **int**| UID of the draft to replace, as returned when it was created or last updated. | 
 **v1_drafts_request** | [**V1DraftsRequest**](V1DraftsRequest.md)|  | 

### Return type

[**V1DraftsResource**](V1DraftsResource.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Draft replaced. The response carries its new uid. |  -  |
**401** | Missing or invalid credentials. |  -  |
**403** | Token is not authorized to manage the requested mailbox. |  -  |
**404** | Resource not found. |  -  |
**413** | Request is larger than the endpoint accepts. The &#x60;error&#x60; text names the limit that was exceeded. |  -  |
**422** | Request payload failed validation. &#x60;params&#x60; maps field name to an array of error messages. |  -  |
**429** | Rate limit exceeded. When the &#x60;Retry-After&#x60; header is present, wait that many seconds before retrying. |  * Retry-After - Seconds to wait before the next request. <br>  |
**500** | Server-side failure. |  -  |
**502** | Upstream service is unavailable or returned an unexpected response. |  -  |
**507** | The mailbox is over its storage quota and cannot store the message. Free up space and retry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

