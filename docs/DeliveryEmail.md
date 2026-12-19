

# DeliveryEmail

Who an email goes to and what it says. `send_document` and `issue_document` both take it, so both are held to the same limits.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**to** | **List&lt;String&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. |  |
|**cc** | **List&lt;String&gt;** | Addresses to copy. |  [optional] |
|**bcc** | **List&lt;String&gt;** | Addresses to copy unseen. |  [optional] |
|**subject** | **String** |  |  [optional] |
|**message** | **String** |  |  [optional] |



