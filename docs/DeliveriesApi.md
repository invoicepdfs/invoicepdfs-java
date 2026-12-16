# DeliveriesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getDelivery**](DeliveriesApi.md#getDelivery) | **GET** /api/v1/deliveries/{delivery_id} | Get Delivery |
| [**retryDelivery**](DeliveriesApi.md#retryDelivery) | **POST** /api/v1/deliveries/{delivery_id}/retry | Retry Delivery |


<a id="getDelivery"></a>
# **getDelivery**
> DeliveryResponse getDelivery(deliveryId)

Get Delivery

One email delivery by id — an email sent to a customer.  Not to be confused with &#x60;get_webhook_delivery&#x60;, which is an HTTP POST to one of your webhook endpoints.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DeliveriesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DeliveriesApi apiInstance = new DeliveriesApi(defaultClient);
    String deliveryId = "deliveryId_example"; // String | The delivery's `id`, from the list of deliveries.
    try {
      DeliveryResponse result = apiInstance.getDelivery(deliveryId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DeliveriesApi#getDelivery");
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
| **deliveryId** | **String**| The delivery&#39;s &#x60;id&#x60;, from the list of deliveries. | |

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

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

<a id="retryDelivery"></a>
# **retryDelivery**
> DeliveryResponse retryDelivery(deliveryId)

Retry Delivery

Queue a fresh delivery copying a failed one.  Returns 202 with the new delivery in &#x60;queued&#x60;. Transient failures are already retried automatically; this is for after those are exhausted.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.DeliveriesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    DeliveriesApi apiInstance = new DeliveriesApi(defaultClient);
    String deliveryId = "deliveryId_example"; // String | The delivery's `id`, from the list of deliveries.
    try {
      DeliveryResponse result = apiInstance.retryDelivery(deliveryId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DeliveriesApi#retryDelivery");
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
| **deliveryId** | **String**| The delivery&#39;s &#x60;id&#x60;, from the list of deliveries. | |

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |

