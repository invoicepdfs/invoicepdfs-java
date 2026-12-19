

# WebhookSecretOut

A webhook endpoint's new signing secret, from rotating it.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**secret** | **String** |  |  |
|**secretDelivery** | [**SecretDeliveryEnum**](#SecretDeliveryEnum) | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. |  [optional] |
|**secretNote** | **String** |  |  [optional] |



## Enum: SecretDeliveryEnum

| Name | Value |
|---- | -----|
| RESPONSE | &quot;response&quot; |
| DASHBOARD | &quot;dashboard&quot; |
| API_KEY | &quot;api_key&quot; |



