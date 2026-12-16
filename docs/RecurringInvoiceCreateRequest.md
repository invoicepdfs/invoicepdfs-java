

# RecurringInvoiceCreateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**businessProfileId** | **String** | The &#x60;id&#x60; of the business profile each invoice is issued as (starts &#x60;biz_&#x60;). |  |
|**customerId** | **String** | The &#x60;id&#x60; of the stored customer each invoice bills (starts &#x60;cus_&#x60;). |  |
|**frequency** | **String** | daily, weekly, monthly, quarterly, or yearly |  |
|**interval** | **Integer** | Every N periods |  [optional] |
|**startDate** | **LocalDate** | Date of the first invoice |  |
|**endDate** | **LocalDate** |  |  [optional] |
|**maxOccurrences** | **Integer** |  |  [optional] |
|**numberingSequenceId** | **String** |  |  [optional] |
|**autoFinalize** | **Boolean** | Automatically finalize generated invoices |  [optional] |
|**invoiceTemplate** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  |  |



