


=== Order Satus Request ===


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
| colspan="4" | 
|-
| style="text-decoration:underline; color:#00E;" | OrderID
| 
| 
| Identifyer as provided by XCDE in most recent ExecReport
|-
| style="text-decoration:underline; color:#00E;" | ClOrdID
| 
| 
| User generated Unique identifier of this status request
|-
| style="text-decoration:underline; color:#00E;" | ClOrdLinkID
| 
| 
| In case of grouping of Orders e.g. with OCAO
|-
| style="text-decoration:underline; color:#00E;" | OrdStatusReqID
| 
| 
| User generated, to uniquely identify this Status Request message. Echoed back on Execution Report if provided.
|-
| style="text-decoration:underline; color:#00E;" | Account
| 
| 
| User account as defined by XCDE
|- style="font-weight:bold;"
| style="text-decoration:underline; color:#00E;" | Instrument
| 
| style="font-weight:normal;" | ✓
| style="font-weight:normal;" | 
|-
| style="text-decoration:underline; color:#00E;" | Symbol
| String
| 
| BTC/USD-1w-R effectively required
|-
| style="text-decoration:underline; color:#00E;" | Side
| 
| ✓
| Identifies Near_Leg direction for Base currency.<br />F = Lend (a.k.a repo Bid price)<br />G = Borrow (a.k.a. Repo Offer price)
|}



