# DocumentAttachmentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createDocumentAttachment**](DocumentAttachmentsApi.md#createDocumentAttachment) | **POST** /api/v1/documents/{document_id}/attachments | Create Document Attachment |
| [**deleteDocumentAttachment**](DocumentAttachmentsApi.md#deleteDocumentAttachment) | **DELETE** /api/v1/documents/{document_id}/attachments/{attachment_id} | Delete Document Attachment |
| [**listDocumentAttachments**](DocumentAttachmentsApi.md#listDocumentAttachments) | **GET** /api/v1/documents/{document_id}/attachments | List Document Attachments |


<a id="createDocumentAttachment"></a>
# **createDocumentAttachment**
> InvoiceAttachmentResponse createDocumentAttachment(documentId, invoiceAttachmentCreateRequest)

Create Document Attachment

Attach an already-uploaded file to a document.  Takes the &#x60;file_id&#x60; from &#x60;upload_file&#x60; rather than the bytes, so one upload can be attached to several documents. The file goes out with every email the document is sent in (&#x60;send_document&#x60;, &#x60;issue_document&#x60;), after its PDF; it is not merged into the PDF. Up to 20 MB of attachments per document can be emailed.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentAttachmentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentAttachmentsApi apiInstance = new DocumentAttachmentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    InvoiceAttachmentCreateRequest invoiceAttachmentCreateRequest = new InvoiceAttachmentCreateRequest(); // InvoiceAttachmentCreateRequest | 
    try {
      InvoiceAttachmentResponse result = apiInstance.createDocumentAttachment(documentId, invoiceAttachmentCreateRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentAttachmentsApi#createDocumentAttachment");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **documentId** | **String**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **invoiceAttachmentCreateRequest** | [**InvoiceAttachmentCreateRequest**](InvoiceAttachmentCreateRequest.md)|  | |

### Return type

[**InvoiceAttachmentResponse**](InvoiceAttachmentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="deleteDocumentAttachment"></a>
# **deleteDocumentAttachment**
> SimpleBoolResponse deleteDocumentAttachment(documentId, attachmentId)

Delete Document Attachment

Detach a file from this document. The file itself is kept.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentAttachmentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentAttachmentsApi apiInstance = new DocumentAttachmentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    String attachmentId = "attachmentId_example"; // String | The attachment's `id`, from the document's attachment list.
    try {
      SimpleBoolResponse result = apiInstance.deleteDocumentAttachment(documentId, attachmentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentAttachmentsApi#deleteDocumentAttachment");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **documentId** | **String**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **attachmentId** | **String**| The attachment&#39;s &#x60;id&#x60;, from the document&#39;s attachment list. | |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="listDocumentAttachments"></a>
# **listDocumentAttachments**
> InvoiceAttachmentsListResponse listDocumentAttachments(documentId)

List Document Attachments

Files attached to this document.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentAttachmentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentAttachmentsApi apiInstance = new DocumentAttachmentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      InvoiceAttachmentsListResponse result = apiInstance.listDocumentAttachments(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentAttachmentsApi#listDocumentAttachments");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **documentId** | **String**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**InvoiceAttachmentsListResponse**](InvoiceAttachmentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

