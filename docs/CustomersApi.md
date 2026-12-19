# CustomersApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCustomer**](CustomersApi.md#createCustomer) | **POST** /api/v1/customers | Create Customer |
| [**deleteCustomer**](CustomersApi.md#deleteCustomer) | **DELETE** /api/v1/customers/{customer_id} | Delete Customer |
| [**getCustomer**](CustomersApi.md#getCustomer) | **GET** /api/v1/customers/{customer_id} | Get Customer |
| [**listCustomers**](CustomersApi.md#listCustomers) | **GET** /api/v1/customers | List Customers |
| [**updateCustomer**](CustomersApi.md#updateCustomer) | **PATCH** /api/v1/customers/{customer_id} | Update Customer |


<a id="createCustomer"></a>
# **createCustomer**
> CustomerResponse createCustomer(customerCreate, idempotencyKey)

Create Customer

Store a new customer you can bill repeatedly, and return it with its &#x60;id&#x60;.  Use it before creating a stored document or a recurring schedule, which take a &#x60;customer_id&#x60;. Stateless rendering does not need one — it takes the buyer inline. Every call creates a new customer; nothing is matched on name or email, so check &#x60;list_customers&#x60; first, and send an &#x60;Idempotency-Key&#x60; to make a retry safe. To change a customer use &#x60;update_customer&#x60;.  Only &#x60;name&#x60; is required. &#x60;tax_id&#x60; and &#x60;electronic_address&#x60; are what e-invoicing needs — a buyer VAT number and the Peppol identifier a receiver is addressed by — and neither is needed for a plain PDF.  Returns &#x60;data&#x60;, the stored customer, whose &#x60;id&#x60; (starts &#x60;cus_&#x60;) is the &#x60;customer_id&#x60; to pass on.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.CustomersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    CustomersApi apiInstance = new CustomersApi(defaultClient);
    CustomerCreate customerCreate = new CustomerCreate(); // CustomerCreate | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      CustomerResponse result = apiInstance.createCustomer(customerCreate, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CustomersApi#createCustomer");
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
| **customerCreate** | [**CustomerCreate**](CustomerCreate.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

<a id="deleteCustomer"></a>
# **deleteCustomer**
> SimpleBoolResponse deleteCustomer(customerId)

Delete Customer

Remove a customer.  &#x60;409&#x60; if any document still references them, naming what does. History is kept rather than rewritten.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.CustomersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    CustomersApi apiInstance = new CustomersApi(defaultClient);
    String customerId = "customerId_example"; // String | The customer's `id` (starts `cus_`), as returned when it was created or listed.
    try {
      SimpleBoolResponse result = apiInstance.deleteCustomer(customerId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CustomersApi#deleteCustomer");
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
| **customerId** | **String**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |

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
| **409** | The customer is named on documents or recurring invoices. &#x60;details.referenced_by&#x60; counts each one. |  -  |
| **422** | Validation Error |  -  |

<a id="getCustomer"></a>
# **getCustomer**
> CustomerResponse getCustomer(customerId)

Get Customer

Fetch one stored customer by its id.  Use it to read a customer&#39;s current details — for example the email to send a document to. To find an id, use &#x60;list_customers&#x60;; to change a customer, use &#x60;update_customer&#x60;.  Returns &#x60;data&#x60;, the customer as stored: &#x60;name&#x60;, &#x60;contact_name&#x60;, &#x60;email&#x60;, &#x60;phone&#x60;, &#x60;tax_id&#x60;, &#x60;billing_address&#x60;, &#x60;shipping_address&#x60;, &#x60;electronic_address&#x60; and &#x60;metadata&#x60;, with its &#x60;id&#x60;, &#x60;created_at&#x60; and &#x60;updated_at&#x60;. An id that does not exist, or belongs to another account, is a 404 &#x60;not_found&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.CustomersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    CustomersApi apiInstance = new CustomersApi(defaultClient);
    String customerId = "customerId_example"; // String | The customer's `id` (starts `cus_`), as returned when it was created or listed.
    try {
      CustomerResponse result = apiInstance.getCustomer(customerId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CustomersApi#getCustomer");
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
| **customerId** | **String**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

<a id="listCustomers"></a>
# **listCustomers**
> CustomersListResponse listCustomers(limit, cursor, search)

List Customers

List the people and companies you bill, newest first.  Use it to find a customer&#39;s &#x60;id&#x60; before creating a document or schedule for them, or to check whether a customer already exists before creating one — pass &#x60;search&#x60; with their name or email rather than paging through them all. For a single customer whose id you know, &#x60;get_customer&#x60; is cheaper.  Returns &#x60;data&#x60;, a page of full customer records — the same shape &#x60;get_customer&#x60; returns — and &#x60;pagination&#x60;; while &#x60;pagination.has_more&#x60; is true, pass &#x60;pagination.next_cursor&#x60; as &#x60;cursor&#x60; for the next page.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.CustomersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    CustomersApi apiInstance = new CustomersApi(defaultClient);
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    String search = "search_example"; // String | Only customers whose name, contact name, email or tax id contains this text, ignoring case — `acme` finds `Acme Corp` and `billing@acme.com`. Use it to check whether a customer exists before creating one. Omit it to list every customer.
    try {
      CustomersListResponse result = apiInstance.listCustomers(limit, cursor, search);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CustomersApi#listCustomers");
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
| **search** | **String**| Only customers whose name, contact name, email or tax id contains this text, ignoring case — &#x60;acme&#x60; finds &#x60;Acme Corp&#x60; and &#x60;billing@acme.com&#x60;. Use it to check whether a customer exists before creating one. Omit it to list every customer. | [optional] |

### Return type

[**CustomersListResponse**](CustomersListResponse.md)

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

<a id="updateCustomer"></a>
# **updateCustomer**
> CustomerResponse updateCustomer(customerId, customerPatch, idempotencyKey)

Update Customer

Change the details of a stored customer.  Use it to correct or complete a customer — an address, a VAT number, a Peppol address — rather than creating a second one. Only the fields you send change: omit one to leave it alone, send &#x60;null&#x60; to clear it. An address or other object you send replaces the stored one whole. Documents already created keep the details they were issued with; this does not rewrite them.  Returns &#x60;data&#x60;, the customer as it now stands. An unknown id is a 404 &#x60;not_found&#x60;. Send an &#x60;Idempotency-Key&#x60; to make a retry safe.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.CustomersApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    CustomersApi apiInstance = new CustomersApi(defaultClient);
    String customerId = "customerId_example"; // String | The customer's `id` (starts `cus_`), as returned when it was created or listed.
    CustomerPatch customerPatch = new CustomerPatch(); // CustomerPatch | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      CustomerResponse result = apiInstance.updateCustomer(customerId, customerPatch, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CustomersApi#updateCustomer");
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
| **customerId** | **String**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |
| **customerPatch** | [**CustomerPatch**](CustomerPatch.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

