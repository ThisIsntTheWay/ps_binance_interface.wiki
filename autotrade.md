# Autotrade usage
This page teaches the usage of the module 'autoTrade.ps1'.  

## Overview
'autoTrade.ps1' simply executes orders based on JSON data.  
This data is fed into the script, or rather bot, using files on the system.  

It is not possible to feed data into this bot using alternate methods, although that's just a quick edit away.  

The bot expects JSON files to be under "./automation/FILE.JSON".  
Additionally, for logging purposes, the directory "./log" must also exist.  
If none of these dirs exist, they will be created.  

## Usage
To start the bot, simply execute 'autoTrade.ps1'.  
With its default parameters - i.e. none supplied - , the following configuration applies:  
* Log to console (in addition to file).
* Dispatch all orders as tests.
* ABORT if the specified quote asset limit is exceeded.
* ABORT if wallet balance is too low to satisfy order.

These parameters can be overwritten with the following switches:
* (Bool) logConsole
  * TRUE = enable logging to console in addition to file.
  * FALSE = limit logging to file only.
* (int) quoteAssetLimit
  * Sets the limit for the maximum amount of 'quoteAsset' that can be used with a market order.
  * The context of "quoteAsset" is best explained in the JSON data reference.
* (string) quoteAssetLimitViolation
  * Controls the behaviour in case 'quoteAssetLimit' is exceeded.
    * "CONTINUE" = Ignore limit violation.
    * "OVERRIDE" = Override order quantity with the limit as specified in "quoteAssetLimit".
    * "ABORT" = Discard the order.
* (string) quoteAssetInsufficency
  * Controls the behaviour in case of insufficient wallet balance
    * "OVERRIDE" = Use max amount of available wallet balance for order
    * "ABORT" = Discard the order.
* (bool) testOrders
  * Specifies if **all** orders are to be treated as tests.
    * TRUE = Treat as test order.
    * FALSE = Treat as full orders.