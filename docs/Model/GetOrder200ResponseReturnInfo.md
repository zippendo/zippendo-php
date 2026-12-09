# GetOrder200ResponseReturnInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**original_order** | [**\Zippendo\Sdk\Model\GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |
**approval_status** | **string** | Whether the return waits for the merchant&#39;s approval. |
**refund_status** | **string** | Where the refund for the return stands. |
**fee** | [**\Zippendo\Sdk\Model\GetOrder200ResponseReturnInfoFee**](GetOrder200ResponseReturnInfoFee.md) |  | [optional]
**refund** | [**\Zippendo\Sdk\Model\GetOrder200ResponseReturnInfoRefund**](GetOrder200ResponseReturnInfoRefund.md) |  | [optional]
**send_yourself** | **bool** | The customer sends it themselves, so no return label is created for it. |
**customer_tracking_number** | **string** | The tracking number the customer added to a return they send themselves. |
**decided_at** | **string** | When it was approved or rejected (ISO 8601). |
**rejection_reason** | **string** | Why it was rejected: used_or_worn, not_original_condition, missing_parts, outside_return_window, not_returnable or other. A return rejected before these existed may hold free text. |
**rejection_note** | **string** | The note sent to the customer with a rejection. |
**received_at** | **string** | When it was marked as received (ISO 8601). |
**lines** | [**\Zippendo\Sdk\Model\GetOrder200ResponseReturnInfoLinesInner[]**](GetOrder200ResponseReturnInfoLinesInner.md) | Why each line came back, and the condition it arrived in. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
