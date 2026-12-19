

# NumberingSequenceCreateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) | The document type this sequence numbers. A document created without a &#x60;number&#x60; takes its number from the oldest sequence of its type. |  [optional] |
|**prefix** | **String** |  |  [optional] |
|**datePattern** | **String** |  |  [optional] |
|**padding** | **Integer** |  |  [optional] |
|**nextNumber** | **Integer** |  |  [optional] |
|**reset** | [**ResetEnum**](#ResetEnum) |  |  [optional] |



## Enum: DocumentTypeEnum

| Name | Value |
|---- | -----|
| INVOICE | &quot;invoice&quot; |
| CREDIT_NOTE | &quot;credit_note&quot; |
| DEBIT_NOTE | &quot;debit_note&quot; |
| QUOTE | &quot;quote&quot; |
| RECEIPT | &quot;receipt&quot; |
| PROFORMA | &quot;proforma&quot; |
| PURCHASE_ORDER | &quot;purchase_order&quot; |
| DELIVERY_NOTE | &quot;delivery_note&quot; |



## Enum: ResetEnum

| Name | Value |
|---- | -----|
| NEVER | &quot;never&quot; |
| YEARLY | &quot;yearly&quot; |
| MONTHLY | &quot;monthly&quot; |



