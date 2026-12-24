# DocumentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**archiveDocument**](DocumentsApi.md#archiveDocument) | **POST** /api/v1/documents/{document_id}/archive | Archive Document |
| [**calculateDocument**](DocumentsApi.md#calculateDocument) | **POST** /api/v1/documents/calculate | Calculate Document |
| [**createDocument**](DocumentsApi.md#createDocument) | **POST** /api/v1/documents | Create Document |
| [**createDocumentRender**](DocumentsApi.md#createDocumentRender) | **POST** /api/v1/documents/{document_id}/renders | Create Document Render |
| [**deleteDocument**](DocumentsApi.md#deleteDocument) | **DELETE** /api/v1/documents/{document_id} | Delete Document |
| [**duplicateDocument**](DocumentsApi.md#duplicateDocument) | **POST** /api/v1/documents/{document_id}/duplicate | Duplicate Document |
| [**finalizeDocument**](DocumentsApi.md#finalizeDocument) | **POST** /api/v1/documents/{document_id}/finalize | Finalize Document |
| [**getDocument**](DocumentsApi.md#getDocument) | **GET** /api/v1/documents/{document_id} | Get Document |
| [**issueDocument**](DocumentsApi.md#issueDocument) | **POST** /api/v1/documents/{document_id}/issue | Issue Document |
| [**listDocumentDeliveries**](DocumentsApi.md#listDocumentDeliveries) | **GET** /api/v1/documents/{document_id}/deliveries | List Document Deliveries |
| [**listDocuments**](DocumentsApi.md#listDocuments) | **GET** /api/v1/documents | List Documents |
| [**markPaid**](DocumentsApi.md#markPaid) | **POST** /api/v1/documents/{document_id}/mark-paid | Mark Paid |
| [**markSent**](DocumentsApi.md#markSent) | **POST** /api/v1/documents/{document_id}/mark-sent | Mark Sent |
| [**markUnpaid**](DocumentsApi.md#markUnpaid) | **POST** /api/v1/documents/{document_id}/mark-unpaid | Mark Unpaid |
| [**renderDocument**](DocumentsApi.md#renderDocument) | **POST** /api/v1/documents/render | Render Document |
| [**restoreDocument**](DocumentsApi.md#restoreDocument) | **POST** /api/v1/documents/{document_id}/restore | Restore Document |
| [**sendDocument**](DocumentsApi.md#sendDocument) | **POST** /api/v1/documents/{document_id}/send | Send Document |
| [**updateDocument**](DocumentsApi.md#updateDocument) | **PATCH** /api/v1/documents/{document_id} | Update Document |
| [**validateDocument**](DocumentsApi.md#validateDocument) | **POST** /api/v1/documents/validate | Validate Document |
| [**voidDocument**](DocumentsApi.md#voidDocument) | **POST** /api/v1/documents/{document_id}/void | Void Document |


<a id="archiveDocument"></a>
# **archiveDocument**
> DocumentResponse archiveDocument(documentId)

Archive Document

Move a document out of the active list.  Archiving hides a document from the default listing without destroying it; &#x60;restore_document&#x60; brings it back. Drafts are deleted rather than archived.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.archiveDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#archiveDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="calculateDocument"></a>
# **calculateDocument**
> DocumentCalculateResponse calculateDocument(documentCalculateRequest)

Calculate Document

Compute a document&#39;s totals without saving or rendering it.  Use it to show or check a figure before committing to a document — a checkout total, or a sanity check of tax and discounts. It costs no render and creates no document. Like every API call, the request and response are kept in your account&#39;s API log. Takes the same body as &#x60;render_document&#x60;, minus the template and output options.  Returns &#x60;data.calculation&#x60;: &#x60;subtotal&#x60;, &#x60;discount_total&#x60;, &#x60;document_discount_total&#x60;, &#x60;tax_total&#x60;, &#x60;shipping_total&#x60; and &#x60;total&#x60;, each with its currency — the same figures a render prints. Invalid input is a 422 naming the field.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    DocumentCalculateRequest documentCalculateRequest = new DocumentCalculateRequest(); // DocumentCalculateRequest | 
    try {
      DocumentCalculateResponse result = apiInstance.calculateDocument(documentCalculateRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#calculateDocument");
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
| **documentCalculateRequest** | [**DocumentCalculateRequest**](DocumentCalculateRequest.md)|  | |

### Return type

[**DocumentCalculateResponse**](DocumentCalculateResponse.md)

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

<a id="createDocument"></a>
# **createDocument**
> DocumentResponse createDocument(documentCreateRequest, idempotencyKey)

Create Document

Create a stored document — an invoice, quote, credit note or other type — as a &#x60;draft&#x60;.  Use it when the document should live here: be numbered, finalized, sent, marked paid and listed later. It needs a &#x60;business_profile_id&#x60; (the seller) and a &#x60;customer_id&#x60; (the buyer), so create those first. To get a PDF for a document you keep yourself, &#x60;render_document&#x60; needs neither. To copy an existing document, use &#x60;duplicate_document&#x60;.  Required: &#x60;issue_date&#x60;, &#x60;currency&#x60;, &#x60;business_profile_id&#x60;, &#x60;customer_id&#x60; and &#x60;line_items&#x60;. Leave &#x60;number&#x60; out and the next number from your numbering sequence for the type is assigned (&#x60;INV-0001&#x60;, then &#x60;INV-0002&#x60;…), and returned on the document; send one only to use your own, and a &#x60;number&#x60; already used is a 409. Send prices and quantities only — the totals are computed here and stored, so the figures read back later are the ones issued. An unknown profile or customer is a 404. Nothing is rendered: once it is final, finalize it with &#x60;finalize_document&#x60; and render with &#x60;create_document_render&#x60;. Send an &#x60;Idempotency-Key&#x60; to make a retry safe.  Returns &#x60;data&#x60;, the stored document with its &#x60;id&#x60; and computed &#x60;totals&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    DocumentCreateRequest documentCreateRequest = new DocumentCreateRequest(); // DocumentCreateRequest | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      DocumentResponse result = apiInstance.createDocument(documentCreateRequest, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#createDocument");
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
| **documentCreateRequest** | [**DocumentCreateRequest**](DocumentCreateRequest.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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

<a id="createDocumentRender"></a>
# **createDocumentRender**
> RenderResponse createDocumentRender(documentId, documentRenderOptions, idempotencyKey)

Create Document Render

Render a stored document to a PDF, and return a link to download it.  Use it for a document that lives here (created with &#x60;create_document&#x60;); to render one you hold yourself, without saving it here, use &#x60;render_document&#x60;. A render is also what &#x60;send_document&#x60; attaches. Each call produces a new PDF and counts one render against the monthly quota; at the limit it is refused with 429 &#x60;quota_exceeded&#x60;. &#x60;format: facturx_pdf&#x60; makes a Factur-X / ZUGFeRD invoice, which must pass the e-invoicing rules first.  Returns &#x60;data&#x60;, the render: its &#x60;id&#x60;, &#x60;status&#x60;, &#x60;download_url&#x60; — signed, so it needs no API key — and &#x60;expires_at&#x60;, after which the link stops working (&#x60;expires_in&#x60;, default one hour). An unknown document id is a 404.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    DocumentRenderOptions documentRenderOptions = new DocumentRenderOptions(); // DocumentRenderOptions | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      RenderResponse result = apiInstance.createDocumentRender(documentId, documentRenderOptions, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#createDocumentRender");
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
| **documentRenderOptions** | [**DocumentRenderOptions**](DocumentRenderOptions.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**RenderResponse**](RenderResponse.md)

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

<a id="deleteDocument"></a>
# **deleteDocument**
> SimpleBoolResponse deleteDocument(documentId)

Delete Document

Permanently remove a &#x60;draft&#x60;.  &#x60;409&#x60; if anything still points at it — a render, a delivery or a payment — naming what does. Finalized documents are voided or archived, not deleted.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      SimpleBoolResponse result = apiInstance.deleteDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#deleteDocument");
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
| **409** | The document is not a draft. Only drafts can be deleted. |  -  |
| **422** | Validation Error |  -  |

<a id="duplicateDocument"></a>
# **duplicateDocument**
> DocumentResponse duplicateDocument(documentId)

Duplicate Document

Copy a stored document into a new &#x60;draft&#x60;, and return the copy.  Use it to bill the same thing again, or to start from an existing document rather than typing it out. The original is not changed. The copy has its own &#x60;id&#x60;, the same type, parties, line items and currency, recalculated totals, and the next free number derived from the original&#39;s (&#x60;INV-001-COPY&#x60;, then &#x60;INV-001-COPY-2&#x60;), so it never collides with the document it came from. Edit it with &#x60;update_document&#x60; before finalizing. Any status can be copied.  Returns &#x60;data&#x60;, the new draft document. An unknown id is a 404.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.duplicateDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#duplicateDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="finalizeDocument"></a>
# **finalizeDocument**
> DocumentResponse finalizeDocument(documentId)

Finalize Document

Issue a &#x60;draft&#x60;: fix its number and totals.  From here the document is a record. It can be sent, marked paid, voided or archived, but not edited — &#x60;update_document&#x60; returns &#x60;409&#x60; afterwards.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.finalizeDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#finalizeDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="getDocument"></a>
# **getDocument**
> DocumentResponse getDocument(documentId)

Get Document

Fetch one stored document by its id — its data, state and totals, not a PDF.  Use it to read a document&#39;s status or figures, or to check it before updating, finalizing or sending. To find an id, use &#x60;list_documents&#x60;; for the PDF, use &#x60;create_document_render&#x60;.  Returns &#x60;data&#x60;: the document&#39;s &#x60;document_type&#x60;, &#x60;number&#x60;, &#x60;status&#x60;, dates, &#x60;currency&#x60;, the &#x60;business_profile_id&#x60; and &#x60;customer_id&#x60; it uses, the full &#x60;data&#x60; it was created with (parties, line items, notes) and &#x60;totals&#x60;. The totals are the figures as stored — what was issued — and &#x60;totals_drift&#x60; is set only if today&#39;s calculation rules would give a different total. An id that does not exist, or belongs to another account, is a 404 &#x60;not_found&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.getDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#getDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="issueDocument"></a>
# **issueDocument**
> DocumentIssueResponse issueDocument(documentId, documentIssueRequest, idempotencyKey)

Issue Document

Finalize, render and email a document in one call, and mark it sent once the email goes.  The one-step way to issue an invoice; the separate steps are &#x60;finalize_document&#x60;, &#x60;create_document_render&#x60;, &#x60;send_document&#x60; and &#x60;mark_sent&#x60;. Takes a &#x60;draft&#x60; or &#x60;finalized&#x60; document. &#x60;email&#x60; is required: pass the recipients (&#x60;to&#x60;, optional &#x60;cc&#x60;, &#x60;bcc&#x60;, &#x60;subject&#x60;, &#x60;message&#x60;) to email it, or &#x60;null&#x60; to finalize and render only. Recipients are not looked up from the customer. Emailing reaches a real person and cannot be recalled.  All of it happens or none of it does: if the render fails (a Factur-X that breaks the e-invoicing rules, say) the document stays as it was. A fresh PDF is rendered every time and counts one render against the monthly quota, and the email attaches exactly that PDF, followed by any files attached to the document (more than 20 MB of them is refused with 422). The email is queued and sent in the background, and the document is marked &#x60;sent&#x60; (firing &#x60;document.sent&#x60;) only once it has gone, so the answer shows it &#x60;finalized&#x60; and its last step &#x60;pending&#x60;. If the email fails for good, the document stays &#x60;finalized&#x60; and the delivery&#39;s &#x60;error_message&#x60; says why. Document types with no sent state (credit note, quote, receipt, purchase order, delivery note) are emailed but never marked sent; &#x60;steps&#x60; says what was done, what is pending and what was skipped.  Refused with 409 for a document already sent (use &#x60;send_document&#x60; to email it again), already emailed, paid, void or archived, one whose number is a copy&#39;s placeholder (&#x60;-COPY&#x60;), or one another request is issuing right now. Send an &#x60;Idempotency-Key&#x60; to retry safely: the same key replays the first answer rather than emailing twice.  Returns &#x60;data&#x60;: the &#x60;document&#x60; as it now stands, the &#x60;render&#x60; with its signed &#x60;download_url&#x60;, the queued &#x60;delivery&#x60; (or null), &#x60;emailed&#x60;, the &#x60;payee&#x60; the PDF tells the customer to pay, and &#x60;steps&#x60;. Read &#x60;payee&#x60; and the recipients back to whoever asked for this before relying on it.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    DocumentIssueRequest documentIssueRequest = new DocumentIssueRequest(); // DocumentIssueRequest | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      DocumentIssueResponse result = apiInstance.issueDocument(documentId, documentIssueRequest, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#issueDocument");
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
| **documentIssueRequest** | [**DocumentIssueRequest**](DocumentIssueRequest.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**DocumentIssueResponse**](DocumentIssueResponse.md)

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

<a id="listDocumentDeliveries"></a>
# **listDocumentDeliveries**
> DeliveriesListResponse listDocumentDeliveries(documentId, limit, cursor)

List Document Deliveries

Every email delivery attempted for this document.  One row per attempt, newest first, including the ones that failed — which is where to look when a customer says the invoice never arrived.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    try {
      DeliveriesListResponse result = apiInstance.listDocumentDeliveries(documentId, limit, cursor);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#listDocumentDeliveries");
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
| **limit** | **Integer**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **String**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**DeliveriesListResponse**](DeliveriesListResponse.md)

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

<a id="listDocuments"></a>
# **listDocuments**
> DocumentsListResponse listDocuments(limit, cursor, documentType, status)

List Documents

List the stored documents on this account, newest first.  Use it to find a document&#39;s &#x60;id&#x60;, or to answer questions like \&quot;which invoices are unpaid\&quot; by filtering on &#x60;status&#x60; (&#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60;, &#x60;archived&#x60;) and &#x60;document_type&#x60;. Every status is included unless you filter. For one document whose id you know, use &#x60;get_document&#x60;.  Returns &#x60;data&#x60;, a page of full document records — the same shape &#x60;get_document&#x60; returns, totals included — and &#x60;pagination&#x60;; while &#x60;pagination.has_more&#x60; is true, pass &#x60;pagination.next_cursor&#x60; as &#x60;cursor&#x60; for the next page.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    String documentType = "documentType_example"; // String | Only documents of this type: `invoice`, `credit_note`, `debit_note`, `quote`, `receipt`, `proforma`, `purchase_order` or `delivery_note`.
    String status = "status_example"; // String | Only documents in this state: `draft`, `finalized`, `sent`, `paid`, `void` or `archived`.
    try {
      DocumentsListResponse result = apiInstance.listDocuments(limit, cursor, documentType, status);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#listDocuments");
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
| **limit** | **Integer**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **String**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **documentType** | **String**| Only documents of this type: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. | [optional] |
| **status** | **String**| Only documents in this state: &#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60; or &#x60;archived&#x60;. | [optional] |

### Return type

[**DocumentsListResponse**](DocumentsListResponse.md)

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

<a id="markPaid"></a>
# **markPaid**
> DocumentResponse markPaid(documentId)

Mark Paid

Record that the document was paid in full.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.markPaid(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#markPaid");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="markSent"></a>
# **markSent**
> DocumentResponse markSent(documentId)

Mark Sent

Record that the document reached the customer.  **This does not send anything** — it only moves the status, for when the document was delivered by some means of your own. Use &#x60;send_document&#x60; to have us email it.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.markSent(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#markSent");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="markUnpaid"></a>
# **markUnpaid**
> DocumentResponse markUnpaid(documentId)

Mark Unpaid

Undo &#x60;mark_paid&#x60;, returning the document to &#x60;sent&#x60;.  For a payment that was recorded in error or later reversed.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.markUnpaid(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#markUnpaid");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="renderDocument"></a>
# **renderDocument**
> RenderResponse renderDocument(documentRenderRequest, idempotencyKey)

Render Document

Render a document supplied inline to a PDF, without saving the document.  Use it when you hold the document yourself: pass the whole document — seller, buyer, line items — in &#x60;data&#x60; and the design in &#x60;template&#x60;, with no customer, business profile or stored document needed. To render a document stored here, use &#x60;create_document_render&#x60;. &#x60;seller&#x60; and &#x60;buyer&#x60; keep their meaning on every type: a &#x60;purchase_order&#x60; is issued by its &#x60;buyer&#x60; and sent to its &#x60;seller&#x60;, the supplier. Each call counts one render against the monthly quota; at the limit it is refused with 429 &#x60;quota_exceeded&#x60;. Check a body first with &#x60;validate_document&#x60; or &#x60;calculate_document&#x60;, which cost nothing.  Returns JSON with the render&#39;s &#x60;id&#x60;, &#x60;status&#x60;, &#x60;download_url&#x60; — signed, so it needs no API key — and &#x60;expires_at&#x60;. Ask for the PDF bytes instead with &#x60;output.delivery: \&quot;binary\&quot;&#x60; or &#x60;Accept: application/pdf&#x60;. Invalid input is a 422 naming the field.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    DocumentRenderRequest documentRenderRequest = new DocumentRenderRequest(); // DocumentRenderRequest | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      RenderResponse result = apiInstance.renderDocument(documentRenderRequest, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#renderDocument");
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
| **documentRenderRequest** | [**DocumentRenderRequest**](DocumentRenderRequest.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/pdf

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The rendered document. Returns the PDF itself instead when &#x60;output.delivery&#x60; is &#x60;binary&#x60; or the request sends &#x60;Accept: application/pdf&#x60;. |  -  |
| **202** | Returned when &#x60;output.mode&#x60; is &#x60;async&#x60;: the render is queued and a worker will produce it. Follow it with &#x60;GET /renders/{render_id}&#x60;. |  -  |
| **422** | Validation Error |  -  |

<a id="restoreDocument"></a>
# **restoreDocument**
> DocumentResponse restoreDocument(documentId)

Restore Document

Bring an archived document back to the status it was archived from.  A voided document comes back &#x60;void&#x60; and a paid one &#x60;paid&#x60;: archiving files a document away, it does not change what happened to it.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.restoreDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#restoreDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

<a id="sendDocument"></a>
# **sendDocument**
> DeliveryResponse sendDocument(documentId, deliverySendRequest)

Send Document

Email a finalized document to its recipients, with its PDF attached.  Use it once a document is finalized. To finalize and send in one call, use &#x60;issue_document&#x60;. A &#x60;draft&#x60;, &#x60;void&#x60; or &#x60;archived&#x60; document is refused with 409. With &#x60;attach_pdf&#x60; true (the default) the final PDF is attached: the newest render made since the document was finalized, or, when there is none (only a draft preview, or no render at all), a fresh one made now, which counts one render against the monthly quota. A draft preview is never emailed. Send &#x60;attach_pdf: false&#x60; to email without a PDF. Files attached to the document (&#x60;create_document_attachment&#x60;) go with the email either way, after the PDF; more than 20 MB of them is refused with 422. Recipients are the &#x60;to&#x60; addresses you pass, not looked up from the customer. This emails a real person and cannot be recalled.  Returns 202 with &#x60;data&#x60;, the delivery in &#x60;queued&#x60;: the mail goes out in the background and is retried on a transient failure. Check the outcome later with &#x60;get_delivery&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    DeliverySendRequest deliverySendRequest = new DeliverySendRequest(); // DeliverySendRequest | 
    try {
      DeliveryResponse result = apiInstance.sendDocument(documentId, deliverySendRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#sendDocument");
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
| **deliverySendRequest** | [**DeliverySendRequest**](DeliverySendRequest.md)|  | |

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="updateDocument"></a>
# **updateDocument**
> DocumentResponse updateDocument(documentId, documentPatchRequest)

Update Document

Change a stored document while it is still a &#x60;draft&#x60;.  Use it to fix a draft before finalizing it. A document that has moved past &#x60;draft&#x60; is a record of what was issued and is refused with 409: to correct an issued invoice, issue a credit note instead. Only the fields you send change — omit one to leave it alone, send &#x60;null&#x60; to clear it — and a list you send, such as &#x60;line_items&#x60;, replaces the stored list whole. Totals are recomputed from the result.  Returns &#x60;data&#x60;, the document as it now stands, with its new &#x60;totals&#x60;. An unknown id is a 404.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    DocumentPatchRequest documentPatchRequest = new DocumentPatchRequest(); // DocumentPatchRequest | 
    try {
      DocumentResponse result = apiInstance.updateDocument(documentId, documentPatchRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#updateDocument");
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
| **documentPatchRequest** | [**DocumentPatchRequest**](DocumentPatchRequest.md)|  | |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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

<a id="validateDocument"></a>
# **validateDocument**
> DocumentValidateResponse validateDocument(documentValidateRequest)

Validate Document

Check that a document body is well-formed, without pricing, saving or rendering it.  Use it to test a payload before &#x60;render_document&#x60; — it is the cheapest of the three stateless operations and costs no render. It checks structure and arithmetic inputs: required fields, decimal strings, non-negative quantities. It does not check e-invoicing rules; use &#x60;validate_compliance&#x60; for those. For the totals, use &#x60;calculate_document&#x60;.  Returns &#x60;data: {\&quot;valid\&quot;: true}&#x60; when the body is well-formed. When it is not, the answer is a 422 error naming the field and what is wrong with it.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    DocumentValidateRequest documentValidateRequest = new DocumentValidateRequest(); // DocumentValidateRequest | 
    try {
      DocumentValidateResponse result = apiInstance.validateDocument(documentValidateRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#validateDocument");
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
| **documentValidateRequest** | [**DocumentValidateRequest**](DocumentValidateRequest.md)|  | |

### Return type

[**DocumentValidateResponse**](DocumentValidateResponse.md)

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

<a id="voidDocument"></a>
# **voidDocument**
> DocumentResponse voidDocument(documentId)

Void Document

Cancel a document that was issued.  Voiding is how a finalized document is withdrawn, since it cannot be deleted. The PDF renders with a &#x60;VOID&#x60; mark from then on, so a copy already sent is distinguishable from the live one.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DocumentsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DocumentsApi apiInstance = new DocumentsApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    try {
      DocumentResponse result = apiInstance.voidDocument(documentId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DocumentsApi#voidDocument");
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

[**DocumentResponse**](DocumentResponse.md)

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

