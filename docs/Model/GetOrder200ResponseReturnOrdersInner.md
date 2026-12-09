# GetOrder200ResponseReturnOrdersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **string** | The return order&#39;s ID. |
**order_number** | **string** | The return order&#39;s number. |
**stage** | **string** | needs_approval: waits for the merchant&#39;s decision; open: approved or needing no approval, not yet received; received: marked received; rejected: rejected. |
**send_yourself** | **bool** | The customer sends it themselves. |
**original_order** | [**\Zippendo\Sdk\Model\GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |
**customer_name** | **string** | Customer name. |
**customer_email** | **string** | Customer email. |
**item_count** | **int** | Units coming back. |
**reasons** | **string[]** | The reasons given, in the portal&#39;s default language, each once. |
**total_amount** | **float** | What the returned items cost. |
**currency** | **string** | Currency of the amount. |
**shipment_status** | **string** | Status of its first return shipment, or null without one. |
**created_at** | **string** | When the return was made (ISO 8601). |
**received_at** | **string** | When it was marked received (ISO 8601). |
**status** | **string** | The return order&#39;s status. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
