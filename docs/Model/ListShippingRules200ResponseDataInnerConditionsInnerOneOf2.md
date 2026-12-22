# ListShippingRules200ResponseDataInnerConditionsInnerOneOf2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Condition type discriminator |
**price_type** | **string** | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. | [default to 'total']
**min** | **float** | Minimum cart value (inclusive) |
**max** | **float** | Maximum cart value (inclusive) |
**shipping_price** | **float** | Shipping price when condition matches |
**currency** | **string** | ISO 4217 currency code |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
