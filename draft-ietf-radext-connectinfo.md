---
title: A syntax for the RADIUS Connect-Info attribute used in Wi-Fi networks
abbrev: Connect-Info
docname: draft-ietf-radext-connectinfo-03
date: 2026-12-15
category: info
submissiontype: IETF


ipr: trust200902
area: general
workgroup: RADEXT Working Group

keyword:
  - Internet-Draft
  - Connect-Info
  - RADIUS

stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:

-
   ins: M. Grayson
   name: Mark Grayson
   organization: Cisco Systems
   street: 10 New Square Park
   city: Feltham
   code: TW14 8HA
   country: UK
   email: mgrayson@cisco.com

-
  ins: J. Redmore
  name: Joshua Redmore
  organization: CableLabs
  street: 858 Coal Creek Cr.
  city: Louisville
  code: 80027
  country: US
  email: j.redmore@cablelabs.com

contributor:

-
  ins: S. Gundavelli
  name: Sri Gundavelli
  organization: Nokia
  code: 95135
  country: US
  email: sri.ietf@gmail.com

-
  ins: B. Tomas
  name: Bruno Tomas
  organization: Wireless Broadband Alliance
  street: 5000 Executive Parkway, Suite 302
  city: San Ramon
  code: 94583
  country: US
  email: bruno@wballiance.com

-
  ins: M. Sym
  name: Michael Sym
  organization: Allbridge
  street: 2710 Wycliff Rd #200
  city: Raleigh
  code: 27607
  country: US
  email: msym@allbridge.com

-
  ins: B. Bullock
  name: Blair Bullock
  organization: Boldyn Networks
  city: Pleasanton
  country: US
  email: blair.bullock@boldyn.com

-
  ins: J. Padden
  name: Joey Padden
  organization: Helium
  city: Boulder
  country: US
  email: jpadden@helium.com

normative:
  RFC2119:
  RFC8174:

informative:
  I-D.ietf-radext-protocol-error:
  RFC2869:
  RFC5234:
  RFC6158:
  RFC6973:
  IEEE80211:
    title: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications
    target: https://standards.ieee.org/ieee/802.11/10548/
    author:
      ins: IEEE


--- abstract

This document describes a syntax for the Connect-Info attribute
used with the RADIUS protocol,
enabling RADIUS clients to provide RADIUS servers information pertaining to a user's
connection with an IEEE 802.11 wireless network.

--- middle

Introduction        {#intro}
============

The Connect-Info attribute is defined in {{RFC2869}} to enable a Network
Access Server (NAS) to indicate to a RADIUS server
"the nature of the user's connection". {{RFC2869}} includes the recommendation that:

>The connection speed SHOULD be included at the beginning of the
first Connect-Info attribute in the packet.  If the transmit and
receive connection speeds differ, they MAY both be included in the
first attribute with the transmit speed first (the speed the NAS
modem transmits at), a slash (/), the receive speed, then
optionally other information.

The Connect-Info attribute can be sent in both Access-Request and
Accounting-Request messages, as shown in {{ci-table}}.

~~~~~~~~~~
+--------------------------------------------------------------+
| Attribute | Request | Accept | Reject | Challenge | Acct-Req |  
+--------------------------------------------------------------+
| Connect-  |   0-1   |   0    |   0    |     0     |    0+    |  
| Info (77) |         |        |        |           |          |  
+--------------------------------------------------------------+

~~~~~~~~~~
{: #ci-table title="RFC2869 defined occurrence rules for Connect-Info attribute"}

Many NAS implementations have implemented the Connect-Info attribute.
Wi-Fi vendors supporting the Connect-Info attribute start the text field
with "CONNECT" that is followed by a floating point value representing the maximum connection speed
in Mbps. Implementations follow this with text information about the IEEE 802.11 amendment supported,
as illustrated in {{ci-example1}}.

~~~~~~~~~~

Connect-Info = "CONNECT 11.00 Mbps 802.11b"

~~~~~~~~~~
{: #ci-example1 title="Example #1 Wi-Fi Connect-Info attribute"}

Other implementations have extended this baseline to signal additional information
to the RADIUS server using a slash (/) delimiter, as illustrated in {{ci-example2}}.

~~~~~~~~~~

Connect-Info = "CONNECT 54.00 Mbps / 802.11n / RSSI: 53 / Channel: 1"

~~~~~~~~~~
{: #ci-example2 title="Example #2 Wi-Fi Connect-Info attribute"}



There are use-cases that benefit from being able to share Wi-Fi network
connection metrics between a NAS and a RADIUS server,
including where the NAS is operated by a Wi-Fi Access Network Provider (ANP)
and the server is operated by an third-party Identity Provider (IDP),
responsible for authenticating Wi-Fi credentials and authorizing access onto the
ANP's Wi-Fi network. Reception of the Connect-Info attribute defined in this
document is intended to be used to assist the IDP in making authorization
decisions.

The rest of this document describes a syntax for the Connect-Info attribute
that is simultaneously able to support existing Wi-Fi vendor implementations as
illustrated in {{ci-example1}} and {{ci-example2}},
while being enhanced with additional optional information to support
new use-cases and requirements.

The technique by which a RADIUS server uses the information encoded in
the Connect-Info attribute to assist in making authorization decisions is not
defined in this document. Some servers may define the use a threshold for one or
more parameters received in a RADIUS Access-Request, other systems may use
historical Connect-Info records from previously authenticated sessions,
including those in the RADIUS Accounting-Request messages received from the same
NAS, still other systems may decide to algorithmically combine the parameters
into a new metric used when making authorization decisions.

The Connect-Info attribute was defined in {{RFC2869}}, well before
{{RFC6158}} was published. The examples in {{ci-example1}} and
{{ci-example2}}, together with the recommendation in {{RFC2869}}, show
that existing implementations already encode information in it as a
complex data type, as described in {{Section 3.2.3 of RFC6158}}.
{{Section 3.2.4 of RFC6158}} discourages the use of complex data types
where viable alternatives are available, but this document does not
introduce a new complex data type. It defines and extends the syntax
already used in those implementations.

Support for the syntax defined in this document is optional. A RADIUS client
that does not implement it continues to send Connect-Info text as permitted by
{{RFC2869}} or as defined by its existing vendor behavior, and a RADIUS server
that does not implement it continues to treat the Connect-Info attribute as
an opaque string.

The requirements in this document apply only to an implementation that
generates Connect-Info text using this syntax, or that interprets the
Connect-Info attribute according to it. Interoperability between an
implementing and a non-implementing peer is expected to degrade gracefully, as
described in {{Processing}}.

Requirements Language          {#Requirements}
-----------
The key words "MUST", "MUST NOT", "REQUIRED", "SHALL",
"SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT
RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}}
when, and only when, they appear in all capitals, as shown here.


Terminology          {#Terminology}
-----------


Access Network Provider (ANP):

>A Wi-Fi operator that has configured its Wi-Fi equipment to support inbound roaming of users.

Identity Provider (IDP):

>An entity that authenticates end-user Wi-Fi devices onto ANP networks.

Received Signal Strength Indicator (RSSI):

>A measurement of the power level that is received by an antenna from a wireless device.


Types of Connect-Info Metrics {#Types}
===============

The characteristics associated with the IEEE 802.11 connection
that can be shared between the NAS and the RADIUS server include parameters
that define the operational context of the connection, as well as those that
can be used to derive a quality metric of the network performance.

The dynamic performance metrics linked to a specific IEEE 802.11 connection are:

* transmit and receive bit rates,
* received signal strength indicator (RSSI),
* frame loss rate, and
* frame retry rate.

In addition to these performance metrics, the Connect-Info attribute can signal
the operational context of an IEEE 802.11 connection, including:

* the Wi-Fi global operating class associated with the connection, as defined in {{IEEE80211}},
together with the primary 20 MHz channel number of the connection.

While not uniquely associated with a single IEEE 802.11 connection, {{intro}} describes
legacy implementations which include generic parameters concerning the configuration
of the Wi-Fi network signaled in the Connect-Info attribute. These legacy parameters are:

* the maximum Wi-Fi transmit rate,
* the Wi-Fi amendment {{IEEE80211}}, and
* the Wi-Fi (primary 20 MHz) channel number.

ABNF syntax for Connect-Info {#abnf}
===============

The Augmented Backus-Naur form (ABNF) is a syntax for specifications
defined in {{RFC5234}}. The ABNF syntax for the text of the Connect-Info
attribute used with Wi-Fi networks is shown below. This syntax is compatible
with current vendor implementations, including parameter ordering, while
allowing optional enhancements for sharing new parameters.

As specified in Section 2.3 of {{RFC5234}}, literal strings
in the ABNF defined in {{figabnf}} are case-insensitive. Receivers MUST therefore match keys, 
unit strings, amendment identifiers, aggregation algorithm names and time 
units case-insensitively (e.g., rssi:, Rssi: and RSSI: are equivalent). 
Senders SHOULD use the exact case shown in this document.

~~~~~~~~~~

;---------------------------------------------------------------------
; Connect-Info RADIUS Attribute #77 Syntax for Wi-Fi networks
;---------------------------------------------------------------------

connect-info-77   =  "CONNECT" [legacyAttributes]
                     *( DELIMITER keyValueAttribute )
                     [ DELIMITER legacyChannelNum ]
                     *( DELIMITER keyValueAttribute )

;---------------------------------------------------------------------
; Legacy attributes not linked to a specific connection
;---------------------------------------------------------------------

legacyAttributes  =  1*SP MAXSPEED " Mbps" DELIMITER WIFIAMENDMENT
            ; An optional indication of max achievable data rate
            ; together with Wi-Fi 802.11 amendment information

legacyChannelNum  = "Channel:" *SP CHANNUM
            ; An optional 802.11 channel number representing the
            ; primary 20 MHz channel of the BSS.

;---------------------------------------------------------------------
; keyValueAttributes - attributes linked to a specific connection;
;---------------------------------------------------------------------

keyValueAttribute =  "RSSI:" *SP RSSI-VALUE ["(" AGGR ")"]
            ; The value of Station RSSI in dBm and optionally the
            ; aggregation technique used for reporting a value derived
            ; from multiple measurements
            ; When operating with multiple links, the reported RSSI
            ; corresponds to the link with the highest RSSI.

keyValueAttribute =/ "TxBitRate:" *SP RATE ["(" AGGR ")"]
            ; The AP to device transmission rate in Mbps and
            ; optionally the aggregation technique used for
            ; reporting a value derived from multiple measurements.
            ; When operating with multiple links, the reported
            ; transmission rate corresponds to the aggregate across
            ; all links.

keyValueAttribute =/ "RxBitRate:" *SP RATE ["(" AGGR ")"]
            ; The device to AP transmission rate in Mbps and
            ; optionally the aggregation technique used for
            ; reporting a value derived from multiple measurements.
            ; When operating with multiple links, the reported
            ; reception rate corresponds to the aggregate across
            ; all links.

keyValueAttribute =/ "FrameLoss:" *SP PCT ["(" AGGR ")"]
            ; The AP to device 802.11 frame loss rate experienced,
            ; calculated as the number of frames that the AP gave
            ; up on without an acknowledgement (retry limit or
            ; lifetime), divided by all frames sent, encoded as an
            ; integer percentage and optionally the aggregation
            ; technique used for reporting a value derived from
            ; multiple measurements.
            ; When operating with multiple links, the reported
            ; frame loss rate corresponds to the aggregate across
            ; all links.

keyValueAttribute =/ "FrameRetry:" *SP PCT ["(" AGGR ")"]
            ; The AP to device 802.11 frame retry rate experienced,
            ; calculated as the number of frames delivered after
            ; one or more retransmissions, divided by all frames sent,
            ; encoded as an integer percentage and optionally the
            ; aggregation technique used for reporting a value derived
            ; from multiple measurements.
            ; When operating with multiple links, the reported
            ; frame retry rate corresponds to the aggregate across
            ; all links.

keyValueAttribute =/ "RxFrameRetry:" *SP PCT ["(" AGGR ")"]
            ; The device to AP 802.11 frame retry rate experienced,
            ; calculated as the number of frames received from the
            ; device with the Retry bit set, divided by all frames
            ; received from the device, encoded as an integer
            ; percentage and optionally the aggregation technique
            ; used for reporting a value derived from multiple
            ; measurements.
            ; When operating with multiple links, the reported
            ; frame retry rate corresponds to the aggregate across
            ; all links.

keyValueAttribute =/ "Global-OC:" *SP GOC ["(Channel:" *SP CHANNUM ")"]
            ; Wi-Fi Global Operating Class as defined in IEEE 802.11
            ; Annex E.
            ; When operating with multiple links, the optional
            ; Channel parameter is the primary 20 MHz channel number
            ; of the link (not the channel-set value in Annex E,
            ; which for wide classes is a center frequency index).
            ; The operating class and channel together identify the
            ; link.

;---------------------------------------------------------------------
; keyValueAttributes - extensibility syntax.
;
; This syntax enables the syntax to be extended in the future.
; This extensibility syntax is only for keys NOT defined in this
; document. Keys defined in this document (including "Channel")
; are reserved, are matched case-insensitively, and MUST be
; parsed using their own rules above, never by this rule.
;---------------------------------------------------------------------

keyValueAttribute =/ 1*NO-DELIM-SPECIAL ":"  *SP 1*NO-DELIM-SPECIAL
                     ["(" AGGR ")"]
            ; Syntax permitting extensibility

;---------------------------------------------------------------------
; Definitions for legacy attributes
;---------------------------------------------------------------------

MAXSPEED         =  (DIGIT / (NZDIGIT DIGIT) / (NZDIGIT DIGIT DIGIT) /
                    (NZDIGIT DIGIT DIGIT DIGIT) /
                    (NZDIGIT DIGIT DIGIT DIGIT DIGIT)) "." DIGIT DIGIT
            ; Maximum theoretical AP-to-STA PHY data rate in Mbps,
            ; (0.00 - 99999.99). This is a network-level capability
            ; indicator, not the negotiated or currently achieved rate
            ; of a station, calculated as:
            ; SC * MD * CR * SS / (SYM + GD)
            ; where:
            ; SC  = Number of Data Sub-Carriers
            ; CR  = Coding Rate, e.g., 0.5 (BPSK),
            ;       0.75 (256QAM)
            ; MD  = Modulation rate (1-12),
            ;       where 2^MD = num mod'n states
            ; SS  = number of spatial streams
            ; SYM = symbol interval (micro-seconds)
            ; GD  = guard interval (micro-seconds), the shortest
            ;       guard interval defined by the amendment.

WIFIAMENDMENT    =  "802.11" AMENDMENT

AMENDMENT        =  "b" / "g" / "a" / "n" / "ac" / "ax" / "be"
            ; the original 802.11 amendment
            ; Note, whereas the industry has moved to define the use
            ; of Wi-Fi 4/5/6/7 terminology, the amendment is still
            ; used here to enable backwards compatibility with
            ; legacy implementations

CHANNUM          =  NZDIGIT / (NZDIGIT DIGIT) / ("1" DIGIT DIGIT) /
                    ("2" U4DIGIT DIGIT)
            ; Encoding for Channel Numbers (1 - 249)
            ; Note - with the introduction of Wi-Fi operation in
            ; 6 GHz, the Channel Number no longer uniquely identifies
            ; the band of operation

;---------------------------------------------------------------------
; Definitions for connection orientated attributes
;---------------------------------------------------------------------

RSSI-VALUE       =  ["-"] (NZDIGIT / (NZDIGIT DIGIT) /
                    ("1" DIGIT DIGIT))
            ; An integer number representing the value of received
            ; signal strength expressed in dBm, in the range -199 to
            ; -1, with no leading zeros.
            ; To accommodate different legacy vendor implementations,
            ; both 41 and -41 represent -41 dBm.

RATE             =  (DIGIT / (NZDIGIT DIGIT) / (NZDIGIT DIGIT DIGIT) /
                    (NZDIGIT DIGIT DIGIT DIGIT) /
                    (NZDIGIT DIGIT DIGIT DIGIT  DIGIT)) ["." DIGIT]
            ; A transmit or receive rate in Mbps, in the range 0.0 to
            ; 99999.9 Mbps 

GOC              =  NZDIGIT / (NZDIGIT DIGIT) / ("1" DIGIT DIGIT) /
                    ("2" U4DIGIT DIGIT) / ("25" U5DIGIT )
            ; Encoding of Global Operating Class (1-255)

PCT              =  DIGIT / (NZDIGIT DIGIT) / "100"
            ; Percentage (0 - 100)

AGGR             =  WINDOW-AGGR / EXP-AGGR
            ; How multiple measurements are combined into a single
            ; reported value. When AGGR is absent, the reported value
            ; corresponds to a single measurement value.

WINDOW-AGGR      =  WINDOW-ALGO SP WINDOW
            ; How multiple time windowed measurements are combined
            ; into a single reported value

EXP-AGGR         = "AVG-EXP" SP WEIGHT ["-" SAMPLE]
            ; How exponentially weighted average measurements are
            ; combined into a single reported value

WINDOW-ALGO      =  "MIN" / "MAX" / "AVG-LIN" / "ACC"
             ; The algorithm used for combining multiple samples
             ; over a time window:
             ; MIN = minimum value over window
             ; MAX = maximum value over window
             ; AVG-LIN = linear (arithmetic mean) average over window
             ; ACC = accumulated ratio over window, corresponding to
             ; ( num[N] - num[1]) / ( denom[N] - denom[1] )
             ; and where ACC only applies to loss and retry rates

WINDOW           =  ( NZDIGIT / ( NZDIGIT DIGIT ) / 
                    ( NZDIGIT DIGIT DIGIT ) ) TIMEUNIT
            ; A time window over which the algorithm operates, in the
            ; range 1 to 999, measured in units of TIMEUNIT

WEIGHT           =  NZDIGIT
            ; The weighting of the AVG-EXP algorithm, where the
            ; exponential weight is 2^WEIGHT

SAMPLE           = (NZDIGIT / (NZDIGIT DIGIT)/(NZDIGIT DIGIT DIGIT) /
                   (NZDIGIT DIGIT DIGIT DIGIT) )
            ; The sample period in milliseconds, in the range 1 to 9999
            ; used in the exponential moving average

TIMEUNIT         =  "S" / "M"
            ; S = units of seconds, M = units of minutes

DELIMITER        =  SLASH-DELIM / 1*SP
            ; existing vendor delimiters

NO-DELIM-SPECIAL = %x21-27 / %x2a-2e / %x30-39 / %x3b-7e
            ; any characters excluding delimiters - space (0x20) and
            ; slash (0x2f) - as well as colon (0x3a), left parenthesis
            ; (0x28) and right parenthesis (0x29)


SLASH-DELIM      =  *SP %x2F *SP

NZDIGIT          =  %x31-39 ; 1-9
U4DIGIT          =  %x30-34 ; 0-4 (up to 4)
U5DIGIT          =  %x30-35 ; 0-5 (up to 5)
            ; DIGIT and SP are core rules from RFC 5234, Appendix B.1.

~~~~~~~~~~
{: #figabnf title="ABNF definition for encoding of Connect-Info text field"}

The aggregation parameter (AGGR) is optional for the RSSI, TxBitRate,
RxBitRate, FrameLoss, FrameRetry and RxFrameRetry key-value attributes. 
When it is absent, the reported value is a single measurement, typically 
the most recent value available to the sender, and no aggregation over 
multiple measurements is indicated. The measurement interval or averaging 
method for such a value is not specified. 

The last alternative of keyValueAttribute is intended only for keys that are
not defined in this document. The keys defined in this document (Channel,
RSSI, TxBitRate, RxBitRate, FrameLoss, FrameRetry, RxFrameRetry and Global-OC) 
are reserved, and keys defined by future specifications extend this set.

A key-value attribute whose key matches a reserved key (including 
case-insensitive matches) MUST be parsed using the rule
defined for that key. If its value does not match that rule, the key-value
attribute is invalid. It MUST NOT be accepted under the extensibility
alternative, and a receiver handles it as described in {{Processing}}.

RADIUS clients MUST NOT generate such an attribute. For example, "RSSI:200",
"Channel:250", "FrameLoss:101" and "Global-OC:256" are invalid, although each
matches the extensibility alternative in isolation.

Encoding Recommendations
==================

Example encodings using the ABNF definition are illustrated in {{ci-example3}}
and {{ci-example4}}.

The Value field of a RADIUS attribute is limited to 253 octets. Because the
ABNF in {{abnf}} permits repeated and extension key-value attributes, not
every string it accepts fits within that limit. An implementation that
generates Connect-Info text using the syntax in this document follows these
rules:

* The generated text MUST NOT exceed 253 octets.

* Implementations MUST NOT truncate the text to meet this limit. If the
  complete set of parameters does not fit, the implementation MUST instead omit
  one or more complete optional key-value attributes, so that the resulting
  text still conforms to the ABNF.

* The text MUST be carried in a single Connect-Info attribute, and MUST NOT be
  fragmented across multiple Connect-Info attributes. In an Access-Request,
  which carries at most one Connect-Info attribute, this is the only instance.
  In an Accounting-Request, which MAY carry multiple Connect-Info attributes
  ({{RFC2869}}), the text defined in this document SHOULD be carried in the
  first Connect-Info attribute in the packet, consistent with the
  recommendation in {{RFC2869}}. A receiver MUST NOT concatenate the contents of
  multiple Connect-Info attributes before parsing, and SHOULD process only the
  first Connect-Info attribute using the syntax defined in this document.
  The interpretation of any additional Connect-Info attributes is outside the
  scope of this document.

Multi-link operation
--------------------

A connection that uses IEEE 802.11be multi-link operation (MLO) can span
several links, each with its own band, operating class and primary channel.
When a sender reports a multi-link connection:

* The legacy Channel value, if included, is the primary 20 MHz channel number
  of the link on which the association was established (the association link).

* One Global-OC key-value attribute SHOULD be included for each link in use,
  and each SHOULD include the Channel parameter, which is the primary 20 MHz
  channel number of that link. The operating class and Channel together
  identify the link. The Global-OC attribute for the association link SHOULD
  be first.

* The RSSI value is reported as defined for RSSI in the ABNF. It
  describes the link with the highest RSSI, which need not be the association
  link. A receiver MUST NOT assume that the RSSI value and the legacy Channel
  describe the same link.

* The TxBitRate, RxBitRate, FrameLoss, FrameRetry and RxFrameRetry values
  remain aggregates across all links.

For a connection that uses a single link, Global-OC needs no Channel
parameter.

If the text would exceed 253 octets, Global-OC attributes for links other than
the association link SHOULD be omitted first, starting from the last.  

Access-Request {#access-request}
--------------

The inclusion of the above defined parameters in a Connect-Info attribute
signaled in a RADIUS Access-Request message can be restricted by the number of
IEEE 802.11 frames over which the calculation are based, e.g., when included in
the Access-Request that is triggered by an initial authentication, versus one triggered 
by a re-authentication. The NAS SHOULD NOT include a TxBitRate or RxBitRate where
the measured value is only derived from management and/or EAPOL frames. 

~~~~~~~~~~
Connect-Info = "CONNECT 54.00 Mbps / 802.11n / Channel: 1 / RSSI: 53"

Connect-Info = "CONNECT 400.00 Mbps 802.11ac Channel:44 RSSI:50"

Connect-Info = "CONNECT RSSI:56 TxBitRate:150.0 RxBitRate:150.0
                Global-OC:116"

Connect-Info = "CONNECT 400.00 Mbps 802.11be RSSI:56 TxBitRate:150.0
                RxBitRate:150.0 Global-OC:115(Channel:36)
                Global-OC:131(Channel:37)"
~~~~~~~~~~
{: #ci-example3 title="Example encodings of Connect-Info attribute in RADIUS Access-Request message"}


Accounting-Request
--------------

The inclusion of the  Connect-Info attribute signaled in a  RADIUS
Accounting-Request with Acct-Status-Type set to Start, may be restricted by the
number of IEEE 802.11 frames over which the calculation are based. The NAS SHOULD 
NOT include a TxBitRate or RxBitRate where the measured value is only derived from 
management and/or EAPOL frames.  In other cases, i.e., where the Connect-Info 
attribute is signaled in RADIUS Accounting-Request messages with Acct-Status-Type 
set to Interim-Update or Stop, the NAS SHOULD combine multiple measurements into a 
single reported value:

* the reported transmit and receive bit rates SHOULD represent the maximum
values experienced since the last time the connect-info was signaled, i.e. the
algorithm SHOULD be set to "MAX".

* the received signal strength indicator (RSSI) SHOULD represent the average
RSSI value, where the average value calculated MAY be either a linear average or
an exponential weighted average, i.e. the algorithm SHOULD be set to "AVG-LIN"
or "AVG-EXP".

* frame loss rate and frame retry rate(s) SHOULD represent the accumulated ratio,
i.e. the algorithm SHOULD be set to "ACC".

~~~~~~~~~~

Connect-Info = "CONNECT RSSI:56(AVG-LIN 10M) TxBitRate:150.0(MAX 10M)
                RxBitRate:150.0(MAX 10M)"

Connect-Info = "CONNECT 400.00 Mbps 802.11ac RSSI:56(AVG-LIN 600S)
                TxBitRate:150.0(MAX 600S) RxBitRate:150.0(MAX 600S)
                FrameLoss:3(ACC 60S) FrameRetry:6(ACC 60S)
                RxFrameRetry:16(ACC 60S)"

Connect-Info = "CONNECT TxBitRate:150.0(MAX 30S)
                RxBitRate:120.5(MAX 30S) RSSI:-65(AVG-EXP 6-100)
                FrameLoss:2(ACC 30S) FrameRetry:4(ACC 30S)
                Global-OC:115(Channel:36) Global-OC:131(Channel:37)"

~~~~~~~~~~
{: #ci-example4 title="Example encodings of Connect-Info attribute in RADIUS Accounting-Request message"}

Processing of Connect-Info by the RADIUS Server {#Processing}
===============================================

A RADIUS server that interprets the Connect-Info attribute according to this
document may receive text that does not conform to the ABNF in {{abnf}}.
Causes include a defect in the sender, a defect in the receiver's own parser, an
extension the receiver does not recognize, or a client that does not
implement this syntax and sends other text. The Connect-Info
attribute carries optional, informational metrics, and a failure to interpret
it is not a reason to disrupt authentication, authorization or accounting.

A RADIUS server receiving a Connect-Info attribute follows these rules:

* The server SHOULD process each key-value attribute independently. A
  key-value attribute that the server does not recognize, or that it cannot
  parse, MUST be ignored, and processing continues with the remaining
  key-value attributes.

* If the attribute as a whole cannot be interpreted, for example because the
  text does not begin with "CONNECT", the server MUST ignore the entire
  attribute.

* Ignored content MUST be treated as if it had not been received. The server
  MAY retain the unparsed text as an opaque value for diagnostic logging. Any
  such retention is subject to the privacy considerations in {{Privacy}}.

* A failure to parse the attribute, or any part of it, MUST NOT in itself
  cause the server to reject an Access-Request or to treat the request as an
  authentication or authorization failure.

* A failure to parse the attribute in an Accounting-Request MUST NOT prevent
  the server from processing the accounting data in the request or from
  acknowledging it.

Because every metric defined in this document is optional, a RADIUS server
SHOULD NOT make the presence of a particular metric a condition of access.
How the server's policy treats a metric that is absent, or that was ignored
under the rules above, is a matter of local policy and is outside the scope of
this document.

This document does not define a way for a RADIUS server to signal that an
Access-Reject was caused by the connection conditions reported in Connect-Info,
for example a transient period of poor signal quality. To the RADIUS client
such a rejection is indistinguishable from a rejection for other reasons.
The general problem of conveying the reason for, and the expected duration of,
a rejection is discussed in {{I-D.ietf-radext-protocol-error}} and is out
of scope for this document.

Security Considerations {#Security}
==================

This document describes a syntax that enables a RADIUS client to provide a
RADIUS server with information pertaining to the operation of an IEEE 802.11
wireless network, including connection metrics such as RSSI.

* Implementations SHOULD ensure that Connect-Info attributes are transmitted
only over secure channels (e.g., using RADIUS secured with TLS), to protect
against unauthorized interception.

* Operators SHOULD have interconnection agreements or policies in place
governing the use, storage, and disclosure of connection metrics such as RSSI,
consistent with the privacy considerations discussed in {{Privacy}}.

Privacy Considerations {#Privacy}
==================

This section discusses the privacy implications of the Connect-Info attribute
using the terminology of {{RFC6973}}.

While the Connect-Info attribute is intended to convey non-personal,
network-operational information, some metrics - particularly RSSI - are
indirectly identifying: they can reveal information about the physical location
or movement of an end user relative to the access point. When correlated with
other data, such as known access point locations, RSSI values may enable
inference of a user's presence or proximity within a specific area. This
constitutes a privacy risk in the sense of identifiability and correlation
discussed in {{RFC6973}}, even though no directly identifying information
(e.g., MAC address, username) is itself carried in the attribute.

The primary mitigations available to limit this risk are:

* Data minimization: implementations SHOULD transmit only the connection metrics
needed for the intended operational purpose, and SHOULD avoid retaining RSSI
values for longer than necessary.

* Unlinkability: operators SHOULD avoid associating RSSI and similar metrics
with persistent user identifiers, to reduce the risk of correlating a user's
location or movement across sessions.


This document does not define a mechanism for end users to be informed of or
consent to the collection of these metrics; such notice and consent, where
required, are matters of operator policy and applicable law, and are out of
scope for this document.


IANA Considerations {#IANA}
==================

This document has no IANA Actions.



--- back


# Changelog {#Changelog}
{: numbered="false"}
*  00 - Adopted as RADEXT Working Group document (was draft-grayson-connectinfo-10).
Split security section into security and privacy sections.
*  01 - Addressed issues #1-#3: clarified reporting when operating with multiple
links (value is the aggregate across links), added optional link-id to Global-OC
ANBF as well as examples, fixed modulation rate range to 1-12 in ABNF,
clarified description of guard interval values, updated RATE ABNF to allow >
9999 Mbps, and updated WINDOW ABNF to allow > 999 seconds
*  02 - Correcting wrong fix applied to WINDOW and not SAMPLE in draft-01.
*  03 - Addressing WGLC comments.


# Acknowledgements {#Acknowledgements}
{: numbered="false"}

The authors would like to thank all the members of the WBA's Access Network
Metrics project team, as well as Iegor Sergieienkov and Seb Adamski, who have 
helped review and refine the Connect-Info syntax.
