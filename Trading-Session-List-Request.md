


{| class="wikitable" 
|- style="font-weight:bold;"
! Field Name
! Data Type
! Req'd
! Comments
|-
| style="font-weight:bold; text-decoration:underline; color:#00E;" | StandardHeader
| BaseHeader
| ✓
| MsgType = BI
|-
| style="text-decoration:underline; color:#00E;" | TradSesReqID
| String
| ✓
| 
|-
| style="text-decoration:underline; color:#00E;" | MarketID
| Exchange
| 
| XCDE
|-
| style="text-decoration:underline; color:#00E;" | MarketSegmentID
| String
| 
| SWAP/Lend
|-
| style="text-decoration:underline; color:#00E;" | TradingSessionID
| String
| 
| 
|-
| style="text-decoration:underline; color:#00E;" | TradingSessionSubID
| String
| 
| 
|-
| style="text-decoration:underline; color:#00E;" | TradSesMethod
| int
| 
| Method of Trading
|-
| style="text-decoration:underline; color:#00E;" | TradSesMode
| int
| 
| Trading Session Mode
|-
| style="text-decoration:underline; color:#00E;" | SubscriptionRequestType
| char
| ✓
| Only supported value:<br />0 = Snapshot
|}