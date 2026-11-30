# ListShippingRules200ResponseDataInnerProductConditionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Condition type discriminator |
**match** | **string** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. |
**skus** | **string[]** | The SKUs the condition looks for |
**shipping_price** | **float** | Shipping price when the condition matches |
**currency** | **string** | ISO 4217 currency code |
**length_cm** | **float** | Length in cm |
**width_cm** | **float** | Width in cm |
**height_cm** | **float** | Height in cm |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
