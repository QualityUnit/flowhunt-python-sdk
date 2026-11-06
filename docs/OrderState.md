# OrderState

What stage of its life an order reached, across every platform.  Deliberately not a total order. A card order is paid before it ships and a cash-on-delivery order ships before it is paid, so no single ladder puts these in sequence -- which is why whether an order earned money is decided by an explicit matrix over the state *and* the payment kind rather than by comparing states.  Cancellation is not a member: an order can be cancelled from any state, and the reports need both facts -- how far it got, and whether it ended in nothing. ``eshop_status_map.is_cancelled`` carries the second.

## Enum

* `UNMAPPED` (value: `'unmapped'`)

* `PENDING` (value: `'pending'`)

* `PAID` (value: `'paid'`)

* `FULFILLED` (value: `'fulfilled'`)

* `COMPLETED` (value: `'completed'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


