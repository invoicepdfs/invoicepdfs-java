# RecurringInvoicesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelRecurringInvoice**](RecurringInvoicesApi.md#cancelRecurringInvoice) | **DELETE** /api/v1/recurring-invoices/{recurring_id} | Cancel Recurring Invoice |
| [**createRecurringInvoice**](RecurringInvoicesApi.md#createRecurringInvoice) | **POST** /api/v1/recurring-invoices | Create Recurring Invoice |
| [**getRecurringInvoice**](RecurringInvoicesApi.md#getRecurringInvoice) | **GET** /api/v1/recurring-invoices/{recurring_id} | Get Recurring Invoice |
| [**listGeneratedInvoices**](RecurringInvoicesApi.md#listGeneratedInvoices) | **GET** /api/v1/recurring-invoices/{recurring_id}/invoices | List Generated Invoices |
| [**listRecurringInvoices**](RecurringInvoicesApi.md#listRecurringInvoices) | **GET** /api/v1/recurring-invoices | List Recurring Invoices |
| [**pauseRecurringInvoice**](RecurringInvoicesApi.md#pauseRecurringInvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/pause | Pause Recurring Invoice |
| [**resumeRecurringInvoice**](RecurringInvoicesApi.md#resumeRecurringInvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/resume | Resume Recurring Invoice |
| [**updateRecurringInvoice**](RecurringInvoicesApi.md#updateRecurringInvoice) | **PATCH** /api/v1/recurring-invoices/{recurring_id} | Update Recurring Invoice |


<a id="cancelRecurringInvoice"></a>
# **cancelRecurringInvoice**
> RecurringInvoiceResponse cancelRecurringInvoice(recurringId)

Cancel Recurring Invoice

End a schedule permanently.  Terminal: it cannot be resumed or edited afterwards, and cancelling twice is refused with 409. To stop issuing temporarily, use &#x60;pause_recurring_invoice&#x60; instead.  Invoices already issued are left alone.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    try {
      RecurringInvoiceResponse result = apiInstance.cancelRecurringInvoice(recurringId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#cancelRecurringInvoice");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="createRecurringInvoice"></a>
# **createRecurringInvoice**
> RecurringInvoiceResponse createRecurringInvoice(recurringInvoiceCreateRequest)

Create Recurring Invoice

Set up a schedule that issues an invoice on its own every period.  Use it for repeat billing — a monthly retainer, a yearly licence. It needs a &#x60;business_profile_id&#x60; and &#x60;customer_id&#x60;, and an &#x60;invoice_template&#x60; that every issued invoice copies. The schedule starts &#x60;active&#x60;: the first invoice is issued on &#x60;start_date&#x60; and then every &#x60;interval&#x60; periods of &#x60;frequency&#x60;, until &#x60;end_date&#x60; or &#x60;max_occurrences&#x60;. With &#x60;auto_finalize&#x60; each one is finalized as it is issued; otherwise it waits as a &#x60;draft&#x60;. Pause, resume or cancel it with &#x60;pause_recurring_invoice&#x60;, &#x60;resume_recurring_invoice&#x60; or &#x60;cancel_recurring_invoice&#x60;.  Returns &#x60;data&#x60;, the schedule with its &#x60;id&#x60; (starts &#x60;rinv_&#x60;) and &#x60;next_occurrence_date&#x60;. The invoices it issues are ordinary documents; read them with &#x60;list_generated_invoices&#x60;. An unknown profile or customer is a 404.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    RecurringInvoiceCreateRequest recurringInvoiceCreateRequest = new RecurringInvoiceCreateRequest(); // RecurringInvoiceCreateRequest | 
    try {
      RecurringInvoiceResponse result = apiInstance.createRecurringInvoice(recurringInvoiceCreateRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#createRecurringInvoice");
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
| **recurringInvoiceCreateRequest** | [**RecurringInvoiceCreateRequest**](RecurringInvoiceCreateRequest.md)|  | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="getRecurringInvoice"></a>
# **getRecurringInvoice**
> RecurringInvoiceResponse getRecurringInvoice(recurringId)

Get Recurring Invoice

One recurring schedule by id.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    try {
      RecurringInvoiceResponse result = apiInstance.getRecurringInvoice(recurringId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#getRecurringInvoice");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="listGeneratedInvoices"></a>
# **listGeneratedInvoices**
> DocumentsListResponse listGeneratedInvoices(recurringId, limit, cursor)

List Generated Invoices

List the invoices one schedule has actually issued, newest first.  Use it to see what a schedule has billed so far. These are the documents it produced; &#x60;list_recurring_invoices&#x60; lists the schedules themselves. Each item is a full document record, the same shape &#x60;get_document&#x60; returns — number, status, dates and totals — so there is no need to fetch them one by one.  Returns &#x60;data&#x60;, a page of documents, and &#x60;pagination&#x60;; while &#x60;pagination.has_more&#x60; is true, pass &#x60;pagination.next_cursor&#x60; as &#x60;cursor&#x60; for the next page. An unknown schedule id is a 404.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    try {
      DocumentsListResponse result = apiInstance.listGeneratedInvoices(recurringId, limit, cursor);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#listGeneratedInvoices");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |
| **limit** | **Integer**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **String**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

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

<a id="listRecurringInvoices"></a>
# **listRecurringInvoices**
> RecurringInvoicesListResponse listRecurringInvoices(limit, cursor, status)

List Recurring Invoices

List the recurring schedules on this account, newest first.  Use it to find a schedule&#39;s &#x60;id&#x60;, or to see which are &#x60;active&#x60;, &#x60;paused&#x60;, &#x60;cancelled&#x60; or &#x60;completed&#x60; (filter with &#x60;status&#x60;). These are the schedules, not the invoices they produce; for those, use &#x60;list_generated_invoices&#x60;.  Returns &#x60;data&#x60;, a page of schedules — each with its &#x60;frequency&#x60;, &#x60;next_occurrence_date&#x60;, &#x60;occurrences_created&#x60; and status — and &#x60;pagination&#x60;; while &#x60;pagination.has_more&#x60; is true, pass &#x60;pagination.next_cursor&#x60; as &#x60;cursor&#x60; for the next page.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    String status = "status_example"; // String | Only schedules in this state: `active`, `paused`, `cancelled` or `completed`.
    try {
      RecurringInvoicesListResponse result = apiInstance.listRecurringInvoices(limit, cursor, status);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#listRecurringInvoices");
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
| **status** | **String**| Only schedules in this state: &#x60;active&#x60;, &#x60;paused&#x60;, &#x60;cancelled&#x60; or &#x60;completed&#x60;. | [optional] |

### Return type

[**RecurringInvoicesListResponse**](RecurringInvoicesListResponse.md)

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

<a id="pauseRecurringInvoice"></a>
# **pauseRecurringInvoice**
> RecurringInvoiceResponse pauseRecurringInvoice(recurringId)

Pause Recurring Invoice

Stop a schedule issuing invoices, for now.  Only an &#x60;active&#x60; schedule can be paused; anything else is refused with 409. Nothing already issued changes. Restart it with &#x60;resume_recurring_invoice&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    try {
      RecurringInvoiceResponse result = apiInstance.pauseRecurringInvoice(recurringId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#pauseRecurringInvoice");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="resumeRecurringInvoice"></a>
# **resumeRecurringInvoice**
> RecurringInvoiceResponse resumeRecurringInvoice(recurringId)

Resume Recurring Invoice

Start a paused schedule issuing again.  Only a &#x60;paused&#x60; schedule can be resumed; anything else is refused with 409. A cancelled schedule cannot be brought back — create a new one. Resuming clears &#x60;status_reason&#x60;; if the schedule was paused because its invoice could not be made, fix that first (with &#x60;update_recurring_invoice&#x60;), or the next attempt pauses it again.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    try {
      RecurringInvoiceResponse result = apiInstance.resumeRecurringInvoice(recurringId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#resumeRecurringInvoice");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="updateRecurringInvoice"></a>
# **updateRecurringInvoice**
> RecurringInvoiceResponse updateRecurringInvoice(recurringId, recurringInvoicePatchRequest)

Update Recurring Invoice

Change a recurring schedule.  Only the fields you send are changed. Refused with 409 once the schedule is cancelled, which is terminal. Invoices already issued are not revisited.  A new &#x60;frequency&#x60; or &#x60;interval&#x60; moves &#x60;next_occurrence_date&#x60;: it is counted from the last invoice issued, on the new rhythm, and never falls before today. An &#x60;end_date&#x60; before the scheduled occurrence, or a &#x60;max_occurrences&#x60; already reached, completes the schedule. A &#x60;numbering_sequence_id&#x60; must name one of your invoice sequences, or it is a 404 (unknown) or 422 (another document type).

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.RecurringInvoicesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    RecurringInvoicesApi apiInstance = new RecurringInvoicesApi(defaultClient);
    String recurringId = "recurringId_example"; // String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
    RecurringInvoicePatchRequest recurringInvoicePatchRequest = new RecurringInvoicePatchRequest(); // RecurringInvoicePatchRequest | 
    try {
      RecurringInvoiceResponse result = apiInstance.updateRecurringInvoice(recurringId, recurringInvoicePatchRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecurringInvoicesApi#updateRecurringInvoice");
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
| **recurringId** | **String**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |
| **recurringInvoicePatchRequest** | [**RecurringInvoicePatchRequest**](RecurringInvoicePatchRequest.md)|  | |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

