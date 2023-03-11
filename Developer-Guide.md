
# Events

| Event | Emitter | Subject |
| ----  | ---- | ---- |
| Shop.Cart.beforeItemAdd  | CartComponent | CartController |
| Shop.Cart.afterItemAdd  | CartComponent | CartController |
| Shop.Cart.beforeItemUpdate  | CartComponent | CartController |
| Shop.Cart.afterItemUpdate  | CartComponent | CartController |
| Shop.Cart.beforeItemDelete  | CartComponent | CartController |
| Shop.Cart.afterItemDelete  | CartComponent | CartController |
| Shop.Checkout.beforeStep  | CheckoutComponent | CheckoutStepInterface |
| Shop.Checkout.afterStep  | CheckoutComponent | CheckoutStepInterface |
| Shop.Payment.beforeConfirm  | PaymentComponent | PaymentController |
| Shop.Payment.afterConfirm  | PaymentComponent | PaymentController |
| Shop.Model.Order.beforeSubmit  | ShopOrdersTable | ShopOrdersTable |
| Shop.Model.Order.afterSubmit  | ShopOrdersTable | ShopOrdersTable |
| Shop.Model.Order.beforeConfirm  | ShopOrdersTable | ShopOrdersTable |
| Shop.Model.Order.afterConfirm  | ShopOrdersTable | ShopOrdersTable |
| Shop.Model.Order.statusUpdate  | ShopOrdersTable | ShopOrdersTable |
