# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Condition type discriminator |
**match** | **string** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. |
**length_cm** | **float** | Length in cm |
**width_cm** | **float** | Width in cm |
**height_cm** | **float** | Height in cm |
**shipping_price** | **float** | Shipping price when the condition matches |
**currency** | **string** | ISO 4217 currency code |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
