

# DocumentInvoiceDataInput


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**invoiceNumber** | **String** |  |  |
|**issueDate** | **LocalDate** |  |  |
|**dueDate** | **LocalDate** |  |  [optional] |
|**currency** | **String** |  |  |
|**seller** | [**DocumentPartyInput**](DocumentPartyInput.md) |  |  |
|**buyer** | [**DocumentPartyInput**](DocumentPartyInput.md) |  |  |
|**shipTo** | [**DocumentPartyInput**](DocumentPartyInput.md) |  |  [optional] |
|**taxScheme** | **String** |  |  [optional] |
|**deliveryDate** | **LocalDate** |  |  [optional] |
|**buyerReference** | **String** |  |  [optional] |
|**precedingInvoiceNumber** | **String** |  |  [optional] |
|**lineItems** | [**List&lt;DocumentLineItemInput&gt;**](DocumentLineItemInput.md) |  |  |
|**discounts** | [**List&lt;DocumentDiscountInput&gt;**](DocumentDiscountInput.md) |  |  [optional] |
|**shipping** | [**DocumentShippingInput**](DocumentShippingInput.md) |  |  [optional] |
|**customFields** | [**List&lt;DocumentCustomFieldInput&gt;**](DocumentCustomFieldInput.md) |  |  [optional] |
|**notes** | [**List&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) | Printed under Notes. |  [optional] |
|**terms** | [**List&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) | Printed under Terms. |  [optional] |
|**payment** | [**DocumentPaymentInput**](DocumentPaymentInput.md) |  |  [optional] |
|**branding** | [**DocumentBrandingInput**](DocumentBrandingInput.md) |  |  [optional] |



