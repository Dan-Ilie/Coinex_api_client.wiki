| Endpoint                                          | Method                                |  Requires<br>authentication|Arguments|
|---------------------------------------------------|---------------------------------------|----------------------------|---------|
|Acquire Currency Rate                              |acquire_currency_rate                  |No||
|Acquire Asset Config                               |acquire_asset_config                   |No|coin_type|
|Acquire Site Maintain Info                         |acquire_site_maintain_info             |No||
|Acquire Market List                                |acquire_market_list                    |No||
|Acquire Market Statistics                          |acquire_market_statistics<br>acquire_all_markets_statistics         |No|market|
|Acquire Market Depth                               |acquire_market_depth                   |No|market<br>merge<br>limit|
|Acquire Latest Transaction Data                    |acquire_latest_transaction_data        |No|market<br>last_id<br>limit|
|Acquire K-Line Data                                |acquire_k_line_data                    |No|market<br>type<br>limit|
|Acquire Market Information                         |acquire_market_information             |No||
|Acquire Single Market Information                  |acquire_single_market_information      |No|market|
|Acquire AMM Market List                            |acquire_amm_market_list                |No||
|Inquire Account Info                               |inquire_account_info                   |Yes||
|Inquire Margin Account Market Info                 |inquire_margin_account_market_info     |No||
|Inquire Withdraw List                              |inquire_withdrawal_list                |Yes|coin_type<br>coin_withdraw_id<br>page<br>limit|
|Inquire Market Fee                                 |inquire_market_fee                     |Yes|market<br>business_type|
|Submit A Withdrawal Order                          |submit_withdrawal_order                |Yes|coin_type<br>smart_contract_name<br>coin_address<br>transfer_method<br>actual_amount|
|Cancel Withdraw                                    |cancel_withdrawal                      |Yes|coin_withdraw_id|
|Inquire Deposit List                               |inquire_deposit_list                   |Yes|coin_type<br>status<br>page<br>limit|
|Transfer between main account and sub account      |transfer_between_mainacc_and_subacc    |Yes|transfer_account<br>transfer_side<br>coin_type<br>amount|
|Transfer between main account and margin account   |transfer_between_mainacc_and_marginacc |Yes|from_account<br>to_account<br>coin_type<br>amount|
|Get deposit address                                |get_deposit_address                    |Yes|smart_contract_name<br>is_split|
|Generate deposit address                           |generate_deposit_address               |Yes|coin_type<br>smart_contract_name|
|Inquire Sub Account Balance                        |inquire_sub_account_balance            |Yes|sub_user_name<br>coin_type|
|Inquire Sub Account Balance History                |inquire_sub_account_balance_history    |Yes|sub_user_name<br>coin_type<br>page<br>limit|
|Acquire Credit Account Info                        |acquire_credit_account_info            |Yes||
|Inquire Perpetual Transfer History                 |inquire_perpetual_transfer_history     |Yes|transfer_type<br>asset<br>start_time<br>end_time<br>page<br>limit|
|Inquire Margin Transfer History                    |inquire_margin_transfer_history        |Yes|market<br>transfer_type<br>asset<br>start_time<br>end_time<br>page<br>limit|
|Inquire Investment Transfer History                |inquire_investment_transfer_history    |Yes|op_type<br>asset<br>start_time<br>end_time<br>page<br>limit|
|Place Limit Order                                  |place_limit_order                      |Yes|market<br>type<br>amount<br>price<br>source_id<br>option<br>account_id<br>client_id<br>hide|
|Place Multiple Limit Orders                        |place_multiple_limit_orders            |Yes|batch_orders<br>market<br>type<br>amount<br>price<br>source_id<br>account_id|
|Place Market Order                                 |place_market_order                     |Yes|market<br>type<br>amount<br>account_id<br>client_id<br>source_id|
|Place Stop Limit Order                             |place_stop_limit_order                 |Yes|market<br>type<br>amount<br>price<br>stop_price<br>source_id<br>option<br>account_id<br>client_id<br>hide|
|Place IOC Order                                    |place_ioc_order                        |Yes|market<br>type<br>amount<br>price<br>source_id<br>account_id<br>client_id|
|Acquire Unexecuted Order List                      |acquire_unexecuted_order_list          |Yes|market<br>type<br>page<br>limit<br>account_id|
|Acquire Unexecuted Stop Order List                 |acquire_unexecuted_stop_order_list     |Yes|market<br>type<br>page<br>limit<br>account_id|
|Acquire Executed Order List                        |acquire_executed_order_list            |Yes|market<br>page<br>limit<br>account_id|
|Acquire Executed Stop Order List                   |acquire_executed_stop_order_list       |Yes|market<br>page<br>limit<br>account_id|
|Acquire Order Status                               |acquire_order_status                   |Yes|id<br>market|
|Acquire Multiple Orders Status                     |acquire_multiple_orders_status         |Yes|batch_ids<br>market|
|Acquire Executed Order Detail                      |acquire_executed_order_detail          |Yes|id<br>page<br>limit<br>account_id|
|Acquire User Deals                                 |acquire_user_deals                     |Yes|market<br>page<br>limit<br>account_id|
|Cancel Order                                       |cancel_order                           |Yes|id<br>market<br>type<br>account_id|
|Cancel Multiple Orders                             |cancel_multiple_orders                 |Yes|batch_ids<br>market<br>account_id|
|Cancel All Orders                                  |cancel_all_orders                      |Yes|account_id<br>market|
|Inquire Margin Account Info                        |inquire_margin_account_info            |Yes||
|Inquire Margin Account of A Currency               |inquire_margin_account_info            |Yes|market
|Acquire Margin Account Settings                    |acquire_margin_account_settings        |Yes||
|Acquire Margin Account Settings of A Currency      |acquire_margin_account_settings        |Yes|market|
|Acquire Loan List                                  |acquire_loan_list                      |Yes|market<br>status<br>page<br>limit|
|Place Loan                                         |place_loan                             |Yes|market<br>coin_type<br>amount<br>renew|
|Place Flat                                         |place_flat                             |Yes|market<br>coint_type<br>amount<br>loan_id|
|Balance Transfer                                   |balance_transfer                       |Yes|transfer_side<br>coin_type<br>amount|