

=== New Order Multileg ===

{| class="wikitable" 
|- style="font-weight:bold;"
! Field Name
! style="text-decoration:underline; color:#00E;" | Format
! Req'd
! Comments
|-
| style="text-decoration:underline; color:#00E;" | MsgType
| style="text-decoration:underline; color:#00E;" | String
| ✓
| Identifies the message type
|-
| style="text-decoration:underline; color:#00E;" | MsgSeqNum
| style="text-decoration:underline; color:#00E;" | SeqNum
| ✓
| User generated incremental number to allow receiver to identify possible message gaps
|-
| style="text-decoration:underline; color:#00E;" | SendingTime
| style="text-decoration:underline; color:#00E;" | UTCTimestamp
| ✓
| Time of sending this message
|-
| 
| 
| 
| 
|-
| style="text-decoration:underline; color:#00E;" | ClOrdID
| String
| ✓
| User generated, must ne unique
|-
| style="text-decoration:underline; color:#00E;" | ClOrdLinkID
| String
| 
| Allows to tie together groups of orders, e.g the OCAO (One Cancells ALL the Other) in which trades resulting from these orders would be cancelled pro-rata of the execution.
|-
| style="text-decoration:underline; color:#00E;" | Account
| String
| 
| User account as defined by XCDE
|-
| style="text-decoration:underline; color:#00E;" | AllocID
| String
| 
| Used to assign an identifier to the block of individual preallocations
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | PreAllocMlegGrp
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | Number of repeating groups for pre-trade allocation
|-
| style="text-decoration:underline; color:#00E;" | ExecInst
| Char
| 
| G = All-or-None. Only supported value
|-
| style="text-decoration:underline; color:#00E;" | MinQty
| Qty
| 
| Useful to avoid tiny partial fills, Instead of All or None
|-
| style="text-decoration:underline; color:#00E;" | MatchIncrement
| Qty
| 
| In combination to MinQty to avoid uneconomicaly small executions
|-
| style="text-decoration:underline; color:#00E;" | Side
| 
| ✓
| Identifies Near_Leg direction for Base currency.<br />F = Lend (a.k.a repo Bid price)<br />G = Borrow (a.k.a. Repo Offer price)
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | Instrument
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | 
|-
| style="text-decoration:underline; color:#00E;" | Symbol
| 
| 
| BTC/USD-ID-R
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | LegOrdGrp
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | Repeating group
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | NoLegs
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | Number of legs, always 2 for Repo
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | InstrumentLeg
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | Must be provided if Number of legs > 0
|-
| style="text-decoration:underline; color:#00E;" | LegSymbol
| String
| 
| BTC/USD
|-
| style="text-decoration:underline; color:#00E;" | LegSide
| Char
| 
| Please populate this field to disambiguate Order direction<br />1 = Buy<br />2 = Sell
|-
| style="text-decoration:underline; color:#00E;" | LegAllocID
| String
| 
| User generated unique ID
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | LegPreAllocGrp
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | 
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | NoLegAllocs
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | 
|-
| style="text-decoration:underline; color:#00E;" | LegAllocAccount
| String
| 
| E.g. Binance-My26, pre-agreed and whitelisted account aliases only
|-
| style="text-decoration:underline; color:#00E;" | LegIndividualAllocID
| String
| 
| Reserved for future use if alloc is to be split
|-
| style="text-decoration:underline; color:#00E;" | LegAllocQty
| Qty
| 
| Reserved for future use if alloc is to be split
|-
| style="text-decoration:underline; color:#00E;" | LegAllocSettlCurrency
| Currency
| 
| Reserved for future use if multiple allocations. Useful to indicate USD Stablecoin of preference
|-
| style="text-decoration:underline; color:#00E;" | LegSettlType
| Char
| 
| For Intra-day the Near_Leg is 1 = Cash, the Far_Leg is 0 = Spot (5pm NY)<br />0 = Regular / Spot<br />1 = Cash<br />2 = Next Day
|-
| style="text-decoration:underline; color:#00E;" | LegSettlDate
| LocalMktDate
| 
| For dates not covered by LegSettlType
|-
| style="text-decoration:underline; color:#00E;" | LegSettlCurrency
| Currency
| 
| Use to indicate replacement of USD with preffered Stablecoin
|-
| style="text-decoration:underline; color:#00E;" | TransactTime
| UTCTimestamp
| ✓
| User side Order initiation timestamp
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | OrderQtyData
| 
| style="font-weight:normal;" | 
| style="font-weight:normal;" | 
|-
| style="text-decoration:underline; color:#00E;" | OrderQty
| Qty
| 
| E.g. 150, always in Instrument base
|-
| style="text-decoration:underline; color:#00E;" | OrdType
| Char
| ✓
| 2 = Limit, only supported value
|-
| style="text-decoration:underline; color:#00E;" | PriceType
| Int
| 
| 6 = Spread
|-
| style="text-decoration:underline; color:#00E;" | Price
| Price
| 
| 3.22
|-
| style="text-decoration:underline; color:#00E;" | TimeInForce
| Char
| 
| Supported values:<br />0 =Day (or session)<br />1 =Good Till Cancel (GTC)<br />3 =Immediate Or Cancel (IOC)<br />4 =Fill Or Kill (FOK)<br />6 =Good Till Date (GTD)
|-
| style="text-decoration:underline; color:#00E;" | ExpireDate
| LocalMktDate
| 
| In combination with GTD TimeInForce
|-
| style="text-decoration:underline; color:#00E;" | ExpireTime
| UTCTimestamp
| 
| In combination with GTD TimeInForce
|-
| style="text-decoration:underline; color:#00E;" | Text
| String
| 
| Free form field for non essential information
|}


