# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Condition type discriminator |
**match** | **string** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. |
**skus** | **string[]** | The SKUs the condition looks for |
**shipping_price** | **float** | Shipping price when the condition matches |
**currency** | **string** | ISO 4217 currency code |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
