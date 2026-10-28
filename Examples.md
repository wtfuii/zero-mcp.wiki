Example conversations:
<details>
<summary>Triggering the placement of an order outside of trading hours, retrying inside trading hours.</summary>
# Chat Transcript — Buying a Helios Towers Share via the ZERO MCP Server

>**Summary:** A two-day session in which the assistant looked up a stock, checked account and venue constraints, had a market order rejected for being outside trading hours, and successfully placed and filled the order the next day.

|**Session dates**|2026-10-27 → 2026-10-28|
|:-|:-|
|**Participants**|User, GitHub Copilot (agent)|
|**Instrument**|Helios Towers PLC Registered Shs — `GB00BJVQC708` / `A2PTUX`|
|**Outcome**|✅ 1 share bought at EUR 2.53 on gettex (MUNC)|

# Redaction notes

All account identifiers, device serials and internal broker references have been replaced with placeholders. Public market data (ISIN, WKN, prices, fees, trading hours) is unchanged.

|Placeholder|Original field|
|:-|:-|
|`[ACCOUNT_ID]`|Internal account record id|
|`[ACCOUNT_NR]`|Account number|
|`[CUSTOMER_ID]`|Customer id|
|`[IBAN]`|Account IBAN|
|`[DEPOT_ID]`|Depot (securities account) id|
|`[POSITION_ID]`|Position record id|
|`[ORDER_ID]`|Broker order id (string)|
|`[ORDER_ID_NUM]`|Broker order id (numeric)|
|`[DEVICE_A]` / `[DEVICE_B]`|2FA device serials|
|`[IMPORT_FILE]`|Bank statement import file name|
|`[BALANCE]`|Account balance / buying power figures|
|`[PUSH_ID]`, `[TK_ID]`|Internal market-data identifiers|

# Turn 1 — 2026-10-27

# 👤 User

>Can you create an order to buy one more Helios Tower?

# 🤖 Assistant

>I'll look up the instrument and your current position first — I won't place anything until you confirm the details.

**Tool calls**

1. `search_instruments("Helios Tower")`
2. `get_positions()`

**Results**

    // search_instruments
    {
      "stats": { "hits": { "AKTIE": 1, "ETF_ETC": 0, "FONDS": 0, "DERIVAT": 0, "KRYPTO": 0 } },
      "results": [{
        "isin": "GB00BJVQC708",
        "wkn": "A2PTUX",
        "long_name": "Helios Towers PLC Registered Shs",
        "short_name": "Helios Towers",
        "type": "AKTIE",
        "tradable_business": true,
        "weekend_trading": false,
        "sparplan": true,
        "fractional": true
      }]
    }
    
    // get_positions
    {
      "count": 1,
      "positions": [{
        "id": "[POSITION_ID]",
        "isin": "GB00BJVQC708",
        "depot_id": "[DEPOT_ID]",
        "quote_time": "2026-10-22T22:00:00Z",
        "quote": "2.51",
        "quantity": "1.0",
        "available_quantity": "1.0",
        "avg_entry_quote": "3.65",
        "entry_quote_fifo": "3.65",
        "asset_name": "Helios Towers PLC Registered Shs",
        "matched_import": "[IMPORT_FILE]"
      }]
    }

>Found it — Helios Towers PLC (ISIN `GB00BJVQC708`), and you currently hold 1 share. Let me check the trading rules and your buying power.

**Tool calls**

3. `get_instrument("GB00BJVQC708")` 4. `get_account()`

**Results**

    // get_instrument (selected fields)
    {
      "isin": "GB00BJVQC708",
      "wkn": "A2PTUX",
      "type": "AKTIE",
      "tradable": "OPEN",
      "min_qty": "1.0",
      "qty_incr": "1.0",
      "price_incr": "0.01",
      "fractional_trading": true,
      "weekend_trading": false,
      "quote_currency_code": "EUR",
      "market_name": "gettex",
      "minimum_order_value": "0.01",
      "low_trading_threshold": "500.0",
      "disabled_exec_types": [],
      "trading_venues": [
        {
          "trading_venue_name": "gettex",
          "mic_code": "MUNC",
          "trading_hours_start": "07:30:00",
          "trading_hours_stop": "23:00:00",
          "default_venue": true,
          "trading_fees": { "minimum_quantity_surcharge": "1.0", "trading_venue_fee": "0.0" }
        },
        {
          "trading_venue_name": "Tradegate",
          "mic_code": "TGAT",
          "trading_hours_start": "07:30:00",
          "trading_hours_stop": "22:00:00",
          "default_venue": false,
          "trading_fees": { "minimum_quantity_surcharge": "1.0", "trading_venue_fee": "2.0" }
        }
      ],
      "historic_quotes": [
        { "bid": "2.485", "ask": "2.52", "ts": "2026-10-23T20:58:45.431000Z" }
      ]
    }
    
    // get_account (redacted)
    {
      "id": "[ACCOUNT_ID]",
      "account_nr": "[ACCOUNT_NR]",
      "customer_id": "[CUSTOMER_ID]",
      "account_iban": "[IBAN]",
      "buying_power": "[BALANCE]",
      "transfer_power": "[BALANCE]",
      "last_saldo_import_date": "2026-10-23",
      "debit_interest": "5.635",
      "closing_period": "QUARTERLY",
      "next_closing_date": "2026-12-31",
      "overdrawn": false
    }

**Tool call**

5. `get_instrument_detail("GB00BJVQC708")`

**Result (selected fields)**

    {
      "name": "Helios Towers PLC Registered Shs",
      "last": 2.5,
      "prev_day": 2.51,
      "high": 2.51,
      "low": 2.46,
      "net_change": -0.01,
      "percent": -0.39841,
      "w52_high": 2.92,
      "w52_high_date": "25.05.2026",
      "w52_low": 1.674,
      "w52_low_date": "27.10.2025",
      "volume": 496,
      "currency": "EUR",
      "exchange": "BMN",
      "country": "Großbritannien",
      "date": "26.10.2026"
    }

# 🤖 Assistant

>Here's what I found — please confirm before I place anything:  
>  
>**Instrument**  
>  
>  
>  
>**Your account**  
>  
>  
>  
>**Proposed order**  
>  
>

**Clarifying question — order type**

|Option|Selected|
|:-|:-|
|Market order (executes at current market price, only during trading hours)|✅|
|Limit order at EUR 2.50||
|Limit order — user specifies price||
|Don't place the order||

# 🤖 Assistant

>Confirmed — placing a market buy for 1 share on gettex. You may need to approve the push notification in the ZERO app.

**Tool call**

6. `place_order(isin=GB00BJVQC708, direction=buy, exec_type=market, quantity=1, mic_code=MUNC)`

**Result — ❌ error**

    Finanzen.net ZERO 2FA failed: 2 enrolled devices — set client.sessiontan.default_device
    or pass the device to unlock (client.sessiontan.unlock(<serial>)).
    Approve the push notification in the paired ZERO app, then retry.

>Two 2FA devices are enrolled, so I need to know which one should receive the push.

**Tool call**

7. `list_enrolled_devices()`

**Result (redacted)**

    {
      "count": 2,
      "devices": [
        { "serial": "[DEVICE_A]", "customer_device_name": "iPhone 13 mini", "enrolled": "2024-10-15T12:34:59.421788Z" },
        { "serial": "[DEVICE_B]", "customer_device_name": "iPhone 16 Pro",  "enrolled": "2026-10-17T21:54:01.666378Z" }
      ]
    }

**Clarifying question — 2FA device**

|Option|Selected|
|:-|:-|
|iPhone 16 Pro `[DEVICE_B]` (enrolled 2026-10-17)|✅|
|iPhone 13 mini `[DEVICE_A]` (enrolled 2024-10-15)||

**Tool call**

8. `place_order(..., device_serial=[DEVICE_B])`

**Result — ❌ rejected**

    Finanzen.net ZERO rejected the request (HTTP 406):
    Billigst Orders werden nicht außerhalb der Handelszeiten akzeptiert.
    error code: ORDER_TYPE_NOT_ALLOWED_CHEAP_ORDER_OUTSIDE_SESSION_WINDOW

>Market orders are rejected outside the venue's trading session. Let me check the current time.

**Terminal**

    $ date "+%Y-%m-%d %H:%M:%S %Z"
    2026-10-27 00:47:58 [TZ]

**Tool call**

9. `list_orders(status="Open")` → `{ "orders": [], "count": 0 }`

# 🤖 Assistant

>The order was **rejected — nothing was placed** (I verified: no open orders exist).  
>  
>**Reason:** `ORDER_TYPE_NOT_ALLOWED_CHEAP_ORDER_OUTSIDE_SESSION_WINDOW` — the broker doesn't accept market ("Billigst") orders outside the venue's trading hours. It's currently 00:48 local (≈04:48 CET), and gettex opens at 07:30 CET — about 2h45m from now.  
>  
>**Your options:**  
>  
>  
>  
>Which would you prefer?

# Turn 2 — 2026-10-28

# 👤 User

>please try again, the venue should be open

# 🤖 Assistant

>CET is 12:14 — gettex is open. Let me re-verify the instrument state and buying power before retrying.

**Terminal**

    $ date "+%Y-%m-%d %H:%M:%S %Z" && TZ=Europe/Berlin date "+CET: %Y-%m-%d %H:%M:%S %Z"
    2026-10-28 08:14:24 [TZ]
    CET: 2026-10-28 12:14:24 CET

**Tool calls**

10. `get_instrument("GB00BJVQC708")` → `tradable: "OPEN"`, latest quote `bid 2.475 / ask 2.51` at `2026-10-27T21:59:53Z` 11. `get_account()` → `buying_power: "[BALANCE]"`, `transfer_power: "[BALANCE]"`, `last_saldo_import_date: "2026-10-27"`

# 🤖 Assistant

>Everything checks out: instrument `OPEN`, gettex open until 23:00 CET, buying power `[BALANCE]`. Retrying the same market buy — please approve the push on your iPhone 16 Pro.

**Tool call**

12. `place_order(isin=GB00BJVQC708, direction=buy, exec_type=market, quantity=1, mic_code=MUNC, device_serial=[DEVICE_B])`

**Result — ✅ accepted**

    {
      "id": "[ORDER_ID_NUM]",
      "order_id": "[ORDER_ID]",
      "depot_id": "[DEPOT_ID]",
      "customer_id": "[CUSTOMER_ID]",
      "isin": "GB00BJVQC708",
      "asset_name": "HELIOS TOWER PL WI LS0,01",
      "instrument_type": "AKTIE",
      "direction": "buy",
      "exec_type": "market",
      "status": "Created",
      "quantity": "1.0",
      "executed_quantity": "0.0",
      "open_quantity": "1.0",
      "blocked_bp": "3.53",
      "bp_blocked_price": "2.53",
      "valid_to_date": "2026-10-28T11:14:34.444000Z",
      "open_date": "2026-10-28T11:14:48.413000Z",
      "destination_mic": "MUNC",
      "minimum_quantity_surcharge": "1.0",
      "trading_venue_fee": "0.0",
      "quote": 2.53
    }

>Order accepted. Let me check whether it filled.

**Tool calls**

13. `list_orders(status="Open")` → `{ "orders": [], "count": 0 }` 14. `list_orders(status="Filled")` → large result, filtered for `[ORDER_ID]` 15. `get_positions()`

**Result — fill details**

    {
      "order_id": "[ORDER_ID]",
      "status": "Filled",
      "quantity": "1.0",
      "executed_quantity": "1.0",
      "exec_price": "2.53",
      "exec_date": "2026-10-28T11:14:50.349000Z",
      "quote": 2.53,
      "minimum_quantity_surcharge": "1.0",
      "trading_venue_fee": "0.0",
      "destination_mic": "MUNC"
    }

**Result — updated position**

    {
      "count": 1,
      "positions": [{
        "id": "[POSITION_ID]",
        "isin": "GB00BJVQC708",
        "depot_id": "[DEPOT_ID]",
        "quote_time": "2026-10-28T11:14:50.349000Z",
        "quote": "2.53",
        "quantity": "2.0",
        "available_quantity": "2.0",
        "avg_entry_quote": "3.09",
        "entry_quote_fifo": "3.59",
        "asset_name": "Helios Towers PLC Registered Shs",
        "matched_import": "[IMPORT_FILE]"
      }]
    }

# 🤖 Assistant

>The order went through and filled.  
>  
>**Order** `[ORDER_ID]`  
>  
>  
>  
>**Position now:** 2 shares, available 2.0, average entry EUR 3.09 (FIFO entry EUR 3.59).
</details>