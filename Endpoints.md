| Endpoint                                          | Method                                |  Requires<br>authentication|Arguments|Required|Type|Description/<br>Example|
|---------------------------------------------------|---------------------------------------|----------------------------|---------|--------|----|-----------------------|
|[Acquire Currency Rate](https://github.com/coinexcom/coinex_exchange_api/wiki/070currency_rate)|acquire_currency_rate|No|||||
|[Acquire Asset Config](https://github.com/coinexcom/coinex_exchange_api/wiki/071asset_config)|acquire_asset_config|No|coin_type|No|str|"BTC"|
|Acquire Site Maintain Info                         |acquire_site_maintain_info             |No|||||
|Acquire Market List                                |acquire_market_list                    |No|||||
|Acquire Market Statistics                          |acquire_market_statistics<br>acquire_all_markets_statistics|No|market<br>-|Yes<br>-|str<br>-|"BTCUSDT"<br>-|
|Acquire Market Depth                               |acquire_market_depth                   |No|market<br>merge<br>limit|Yes<br>Yes<br>No|str<br>str<br>int|"BTCUSDT"<br>"0.001"<br>5/10/20/50|
|Acquire Latest Transaction Data                    |acquire_latest_transaction_data        |No|market<br>last_id<br>limit|Yes<br>No<br>No|str<br>int<br>int|"BTCUSDT"<br>0<br><=1000|
|Acquire K-Line Data                                |acquire_k_line_data                    |No|market<br>type<br>limit|Yes<br>Yes<br>No|str<br>str<br>int|"BTCUSDT"<br>"5min"<br><=1000|
|Acquire Market Information                         |acquire_market_information             |No|||||
|Acquire Single Market Information                  |acquire_single_market_information      |No|market|Yes|str|"BTCUSDT"|
|Acquire AMM Market List                            |acquire_amm_market_list                |No|||||
|Inquire Account Info                               |inquire_account_info                   |Yes|||||
|Inquire Margin Account Market Info                 |inquire_margin_account_market_info     |No|||||
|Inquire Withdraw List                              |inquire_withdrawal_list                |Yes|coin_type<br>coin_withdraw_id<br>page<br>limit|No<br>No<br>No<br>No|str<br>int<br>int<br>int|"BTC"<br>withdraw_id<br>1<br>1-100|
|Inquire Market Fee                                 |inquire_market_fee                     |Yes|market<br>business_type|Yes<br>No|str<br>str|"BTCUSDT"<br>"spot"|
|Submit A Withdrawal Order                          |submit_withdrawal_order                |Yes|coin_type<br>smart_contract_name<br>coin_address<br>transfer_method<br>actual_amount|Yes<br>No<br>Yes<br>Yes<br>Yes|str<br>str<br>str<br>str<br>str|"BTC"<br>"ERC20"<br>send_to<br>"onchain"<br>amount|
|Cancel Withdraw                                    |cancel_withdrawal                      |Yes|coin_withdraw_id|Yes|int|coin withdrawal id|
|Inquire Deposit List                               |inquire_deposit_list                   |Yes|coin_type<br>status<br>page<br>limit|No<br>No<br>No<br>No|str<br>str<br>int<br>int|"BTC"<br>"PROCESSING"<br>1<br>100|
|Transfer between main account and sub account      |transfer_between_mainacc_and_subacc    |Yes|transfer_account<br>transfer_side<br>coin_type<br>amount|No<br>No<br>Yes<br>Yes|str<br>str<br>str<br>str|subaccountname<br>"in"<br>"BTC"<br>"0.002"|
|Transfer between main account and margin account   |transfer_between_mainacc_and_marginacc |Yes|from_account<br>to_account<br>coin_type<br>amount|Yes<br>Yes<br>Yes<br>Yes|int<br>int<br>str<br>str|0<br>ID<br>"BTC"<br>"0.002"|
|Get deposit address                                |get_deposit_address                    |Yes|coin_type<br>smart_contract_name<br>is_split|Yes<br>No<br>No|str<br>str<br>int|"BTC"<br>"ERC20"<br>0|
|Generate deposit address                           |generate_deposit_address               |Yes|coin_type<br>smart_contract_name|Yes<br>No|str<br>str|"BTC"<br>"ERC20"|
|Inquire Sub Account Balance                        |inquire_sub_account_balance            |Yes|sub_user_name<br>coin_type|No<br>No|str<br>str|name<br>"BTC"|
|Inquire Sub Account Balance History                |inquire_sub_account_balance_history    |Yes|sub_user_name<br>coin_type<br>page<br>limit|No<br>No<br>No<br>No|str<br>str<br>int<br>int|name<br>"BTC"<br>1<br>10|
|Acquire Credit Account Info                        |acquire_credit_account_info            |Yes|||||
|Inquire Perpetual Transfer History                 |inquire_perpetual_transfer_history     |Yes|transfer_type<br>asset<br>start_time<br>end_time<br>page<br>limit|No<br>No<br>No<br>No<br>No<br>No|str<br>str<br>str<br>str<br>int<br>int|"transfer_in"<br>"BTC"<br>time<br>time<br>1<br>100|
|Inquire Margin Transfer History                    |inquire_margin_transfer_history        |Yes|market<br>transfer_type<br>asset<br>start_time<br>end_time<br>page<br>limit|No<br>No<br>No<br>No<br>No<br>No<br>No|str<br>str<br>str<br>int<br>int<br>int<br>int|"BTCUSDT"<br>"in"<br>"BTC"<br>time<br>time<br>1<br>100|
|Inquire Investment Transfer History                |inquire_investment_transfer_history    |Yes|op_type<br>asset<br>start_time<br>end_time<br>page<br>limit|No<br>No<br>No<br>No<br>No<br>No|str<br>str<br>int<br>int<br>int<br>int|"in"<br>"BTC"<br>time<br>time<br>1<br>100|
|Place Limit Order                                  |place_limit_order                      |Yes|market<br>type<br>amount<br>price<br>source_id<br>option<br>account_id<br>client_id<br>hide|Yes<br>Yes<br>Yes<br>Yes<br>No<br>No<br>No<br>No<br>No|str<br>str<br>str<br>str<br>str<br>str<br>int<br>str<br>bool|"BTCUSDT"<br>"sell"<br>"0.002"<br>"30000"<br>"123456"<br>"NORMAL"<br>0<br>"test"<br>False|
|Place Multiple Limit Orders                        |place_multiple_limit_orders            |Yes|batch_orders<br>market<br>type<br>amount<br>price<br>source_id<br>account_id|Yes<br>Yes<br>Yes<br>Yes<br>Yes<br>No<br>No|str<br>str<br>str<br>str<br>str<br>str<br>int|batch<br>"BTCUSDT"<br>"sell"<br>"0.001"<br>"30000"<br>"123456"<br>ID|
|Place Market Order                                 |place_market_order                     |Yes|market<br>type<br>amount<br>account_id<br>client_id<br>source_id|Yes<br>Yes<br>Yes<br>No<br>No<br>No|str<br>str<br>str<br>int<br>str<br>str|"BTCUSDT"<br>"sell"<br>"0.002"<br>0<br>ID<br>ID|
|Place Stop Limit Order                             |place_stop_limit_order                 |Yes|market<br>type<br>amount<br>price<br>stop_price<br>source_id<br>option<br>account_id<br>client_id<br>hide|Yes<br>Yes<br>Yes<br>Yes<br>Yes<br>No<br>No<br>No<br>No<br>No|str<br>str<br>str<br>str<br>str<br>str<br>str<br>int<br>str<br>bool|"BTCUSDT"<br>"sell"<br>"0.002"<br>"30000"<br>"31000"<br>ID<br>"NORMAL"<br>ID<br>ID<br>False|
|Place IOC Order                                    |place_ioc_order                        |Yes|market<br>type<br>amount<br>price<br>source_id<br>account_id<br>client_id|Yes<br>Yes<br>Yes<br>Yes<br>No<br>No<br>No|str<br>str<br>str<br>str<br>str<br>int<br>str|"BTCUSDT"<br>"sell"<br>"0.002"<br>"30000"<br>ID<br>ID<br>ID|
|Acquire Unexecuted Order List                      |acquire_unexecuted_order_list          |Yes|market<br>type<br>page<br>limit<br>account_id|Yes<br>No<br>Yes<br>Yes<br>No|str<br>int<br>int<br>int<br>int|"BTCUSDT"<br>0<br>1<br>100<br>ID|
|Acquire Unexecuted Stop Order List                 |acquire_unexecuted_stop_order_list     |Yes|market<br>type<br>page<br>limit<br>account_id|Yes<br>No<br>Yes<br>Yes<br>No|str<br>int<br>int<br>int<br>int|"BTCUSDT"<br>0<br>1<br>100<br>ID|
|Acquire Executed Order List                        |acquire_executed_order_list            |Yes|market<br>page<br>limit<br>account_id|Yes<br>Yes<br>Yes<br>No|str<br>int<br>int<br>int|"BTCUSDT"<br>1<br>100<br>ID|
|Acquire Executed Stop Order List                   |acquire_executed_stop_order_list       |Yes|market<br>page<br>limit<br>account_id|Yes<br>Yes<br>Yes<br>No|str<br>int<br>int<br>int|"BTCUSDT"<br>1<br>100<br>ID|
|Acquire Order Status                               |acquire_order_status                   |Yes|id<br>market|Yes<br>Yes|int<br>str|ID<br>"BTCUSDT"|
|Acquire Multiple Orders Status                     |acquire_multiple_orders_status         |Yes|batch_ids<br>market|Yes<br>Yes|str<br>str|batch<br>"BTCUSDT"|
|Acquire Executed Order Detail                      |acquire_executed_order_detail          |Yes|id<br>page<br>limit<br>account_id|Yes<br>Yes<br>Yes<br>No|int<br>int<br>int<br>int|ID<br>1<br>100<br>0|
|Acquire User Deals                                 |acquire_user_deals                     |Yes|market<br>page<br>limit<br>account_id|Yes<br>Yes<br>Yes<br>No|str<br>int<br>int<br>int|"BTCUSDT"<br>1<br>100<br>ID|
|Cancel Order                                       |cancel_order                           |Yes|id<br>market<br>type<br>account_id|Yes<br>Yes<br>Yes<br>No|int<br>str<br>str<br>int|ID<br>"BTCUSDT"<br>"buy"<br>0|
|Cancel Multiple Orders                             |cancel_multiple_orders                 |Yes|batch_ids<br>market<br>account_id|Yes<br>Yes<br>No|str<br>str<br>int|batch<br>"BTCUSDT"<br>0|
|Cancel All Orders                                  |cancel_all_orders                      |Yes|account_id<br>market|Yes<br>Yes|int<br>str|0<br>"BTCUSDT"|
|Inquire Margin Account Info                        |inquire_margin_account_info            |Yes|||||
|Inquire Margin Account of A Currency               |inquire_margin_account_info            |Yes|market|Yes|str|"BTCUSDT"|
|Acquire Margin Account Settings                    |acquire_margin_account_settings        |Yes|||||
|Acquire Margin Account Settings of A Currency      |acquire_margin_account_settings        |Yes|market|Yes|str|"BTCUSDT"|
|Acquire Loan List                                  |acquire_loan_list                      |Yes|market<br>status<br>page<br>limit|No<br>No<br>No<br>No|str<br>str<br>int<br>int|"BTCUSDT"<br>"finish"<br>1<br>100|
|Place Loan                                         |place_loan                             |Yes|market<br>coin_type<br>amount<br>renew|Yes<br>Yes<br>Yes<br>No|str<br>str<br>int/float<br>bool|"BTCUSDT"<br>"BTC"<br>0.002<br>False|
|Place Flat                                         |place_flat                             |Yes|market<br>coint_type<br>amount<br>loan_id|Yes<br>Yes<br>Yes<br>No|str<br>str<br>int/float<br>int|"BTCUSDT"<br>"BTC"<br>0.002<br>ID|
|Balance Transfer                                   |balance_transfer                       |Yes|transfer_side<br>coin_type<br>amount|Yes<br>Yes<br>Yes|str<br>str<br>int/float|"in"<br>"BTC"<br>0.002|