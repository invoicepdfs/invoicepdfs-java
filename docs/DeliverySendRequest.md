

# DeliverySendRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**to** | **List&lt;String&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. |  |
|**cc** | **List&lt;String&gt;** | Addresses to copy. |  [optional] |
|**bcc** | **List&lt;String&gt;** | Addresses to copy unseen. |  [optional] |
|**subject** | **String** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**attachPdf** | **Boolean** | Attach the document&#39;s most recent render as a PDF. True needs a render to exist already; false sends the email without one. |  [optional] |



