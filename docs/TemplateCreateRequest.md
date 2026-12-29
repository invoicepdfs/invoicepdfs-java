

# TemplateCreateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | A name for the template, shown when templates are listed; it is not printed on documents. |  |
|**description** | **String** |  |  [optional] |
|**baseTemplateId** | **String** | The built-in design this template adjusts, &#x60;tpl_graphite&#x60; by default. &#x60;GET /templates&#x60; lists them all. One that does not exist is saved as the default. It cannot be changed later. |  [optional] |
|**config** | [**TemplateConfig**](TemplateConfig.md) |  |  [optional] |



