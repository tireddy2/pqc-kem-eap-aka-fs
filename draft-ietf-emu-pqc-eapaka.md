---
title: "Post-Quantum Key Encapsulation Mechanisms (PQ KEMs) in EAP-AKA prime"
abbrev: "PQ KEMs in EAP-AKA prime"
category: std

docname: draft-ietf-emu-pqc-eapaka-06
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "EMU"
keyword:
 - PQC
 - EAP-AKA'


venue:
  group: "emu"
  type: "Working Group"
  mail: "emu@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/emu/"


stand_alone: yes
pi: [toc, sortrefs, symrefs, strict, comments, docmapping]

author:
 -
    fullname: Tirumaleswar Reddy
    organization: Nokia
    city: Bangalore
    region: Karnataka
    country: India
    email: "kondtir@gmail.com"
 -
    fullname: Aritra Banerjee
    organization: Nokia
    city: London
    country: United Kingdom
    email: "aritra.banerjee@nokia.com"

normative:
  RFC9048:
  RFC9678:  
  RFC9958:
  RFC3748:
  RFC9794:

informative:
  RFC5216:

  PQCAPI:
     title: "PQC - API notes"
     target: https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/example-files/api-notes.pdf
     date: false
  FIPS203:
     title: "FIPS-203: Module-Lattice-based Key-Encapsulation Mechanism Standard"
     target: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf
     date: false
  CDM:
      title: "Keeping Up with the KEMs: Stronger Security Notions for KEMs and automated analysis of KEM-based protocols"
      target: https://eprint.iacr.org/2023/1933.pdf 
      date: false
  NISTFINAL:
    title: "NIST Releases First 3 Finalized Post-Quantum Encryption Standards"
    target: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
  
--- abstract

Forward Secrecy for the Extensible Authentication Protocol Method for Authentication and Key Agreement (EAP-AKA' FS) is specified in {{RFC9678}}. It updates {{RFC9048}} with an optional extension that
provides ephemeral key exchange using the traditional Ephemeral Elliptic Curve Diffie-Hellman (ECDHE) key agreement algorithm. This extension enables perfect forward secrecy (PFS). However, it is susceptible to future threats from Cryptographically Relevant Quantum Computers, which could potentially compromise a traditional ephemeral public key. If the adversary has also obtained knowledge of the long-term key and ephemeral public key, it could compromise session keys generated as part of the authentication run in EAP-AKA'.

This draft aims to enhance the security of EAP-AKA' FS protocol by making it quantum-safe using Post-Quantum Key Encapsulation Mechanisms (PQ KEMs).

--- middle

# Introduction

The Improved Extensible Authentication Protocol Method for 3GPP Mobile Network Authentication and Key Agreement (EAP-AKA') is specified in {{RFC9048}}. Forward Secrecy for EAP-AKA' (EAP-AKA' FS), defined in {{RFC9678}}, adds an optional ephemeral key exchange. This prevents an attacker who subsequently obtains the long-term key from deriving session keys established in previous protocol runs from previously recorded protocol messages. EAP-AKA' FS also mitigates passive attacks, such as large-scale pervasive monitoring, against future sessions after compromise of the long-term key. An adversary that has obtained the long-term key may still attempt active attacks by participating in or modifying subsequent protocol exchanges.

Nevertheless, EAP-AKA' FS uses traditional public-key algorithms (e.g., ECDH) which will be broken by a Cryptographically Relevant Quantum Computer (CRQC) using Shor's algorithm. The presence of a CRQC would render state-of-the-art, traditional public-key algorithms deployed today obsolete and insecure, since the assumptions about the intractability of the mathematical problems for these algorithms that offer confident levels of security today no longer apply in the presence of a CRQC. A CRQC could recover the SHARED_SECRET from the ECDHE public keys (Section 6.3 of {{RFC9678}}). If the adversary has also obtained knowledge of the long-term key, it could then compute CK', IK', and the SHARED_SECRET, and any derived output keys. This means that the CRQC would disable the forward security capability provided by {{RFC9678}}.

Researchers have developed Post-Quantum Key Encapsulation Mechanisms (PQ KEMs) to provide secure key establishment resistant against an adversary with access to a quantum computer.

NIST has standardized PQC algorithms, with more expected to be standardized in the future ({{NISTFINAL}}). As these algorithms are designed to provide security against both classical and quantum adversaries, this document specifies the use of a PQ KEM instead of ECDHE for establishing the additional shared secret used to provide post-quantum forward secrecy in EAP-AKA'. This protects session keys against a passive adversary that obtains the long-term key and has a CRQC. It does not protect against an active adversary that holds the long-term key.

The protocol construction can be used with other post-quantum Key Encapsulation Mechanisms (PQ KEMs). However, the public key and ciphertext must each fit, with the 4-octet attribute header, within 65,535 octets, which is the maximum attribute size supported by the fragmentation mechanism. This excludes PQ KEMs such as Classic McEliece. This document specifies its use with ML-KEM. ML-KEM provides a one-pass (store-and-forward) cryptographic method for an originator to securely transmit keying material to a recipient using the recipient’s ML-KEM public key. Three parameter sets for ML-KEM are defined in {{FIPS203}}, namely ML-KEM-512, ML-KEM-768, and ML-KEM-1024, listed in order of increasing security strength and decreasing performance.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Terminology

This document makes use of the terms defined in {{RFC9794}}. The following terms are repeatedly used in this specification:

- KEM: Key Encapsulation Mechanism
- PQ KEM: Post-Quantum Key Encapsulation Mechanism
- ML-KEM: Module-Lattice-based Key Encapsulation Mechanism

For the purposes of this document, it is helpful to be able to divide cryptographic algorithms into two classes:

"Traditional asymmetric cryptographic algorithm":  An asymmetric cryptographic algorithm based on integer factorisation, finite field discrete logarithms or elliptic curve discrete logarithms, or related mathematical problems. 

"Post-quantum asymmetric cryptographic algorithm":  An asymmetric cryptographic algorithm that is believed to be secure against attacks using quantum computers as well as classical computers. Post-quantum algorithms can also be called quantum-resistant or quantum-safe algorithms. Examples of Post-Quantum Algorithm include ML-KEM.

For brevity, this document may use "traditional algorithm" and "post-quantum algorithm", respectively, when the context is unambiguous.

# Background on EAP-AKA' with forward secrecy

In EAP-AKA', The authentication vector (AV) contains a random part RAND, an authenticator part AUTN used for authenticating the network to the USIM, an expected result part XRES, a 128-bit session key for integrity check IK, and a 128-bit session key for encryption CK.

As described in {{RFC9678}}, the server has the EAP identity of the peer. The server asks the Authentication Database (AD) to run AKA algorithm to generate RAND, AUTN, XRES, CK and IK. Further it also derives CK’ and IK’ keys which are tied to a particular network name. The server now generates the ephemeral key pair and sends the public key of that key pair and the first EAP method message to the peer. In this EAP message, AT_PUB_ECDHE (carries public key) and the AT_KDF_FS (carries other FS related parameters). Both of these might be ignored if USIM doesn’t support the Forward Secrecy extension. The peer checks if it wants to have a Forward extension in EAP AKA'. If yes, then it will eventually respond with AT_PUB_ECDHE and MAC. If not, it will ignore AT_PUB_ECDHE. If the peer wants to participate in FS extension, it will then generate its ECDH key pair, calculate a shared key based on its private key and server public key. The server will receive the RES from peer and AT_PUB_ECDHE. The shared key will be generated both in the peer and the server with key pairs exchanged, and later master key is also generated.

~~~
MK_ECDHE = PRF'(IK'| CK'|SHARED_SECRET,"EAP-AKA' FS"|Identity)
~~~

## Key Encapsulation Mechanisms

For the purposes of this document, we consider a Key Encapsulation Mechanism (KEM) to be any asymmetric cryptographic scheme comprised of algorithms satisfying the following interfaces {{PQCAPI}}.  

* def kemKeyGen() -> (pk, sk)
* def kemEncaps(pk) -> (ct, ss)
* def kemDecaps(ct, sk) -> ss

where pk is public key, sk is secret key, ct is the ciphertext representing an encapsulated key, and ss is shared secret.

KEMs are typically used in cases where two parties, hereby referred to as the "encapsulator" and the "decapsulator", wish to establish a shared secret via public key cryptography, where the decapsulator has an asymmetric key pair and has previously shared the public key with the encapsulator.

# Design Rationales {#rational}

The PQ KEM used in this document MUST be IND-CCA2 secure (As discussed in Section 9.2.1 in {{RFC9958}}).

Note that during the transition from traditional to post-quantum algorithms, there may be a desire or a requirement for protocols that incorporate both types of algorithms until the post-quantum algorithms are fully trusted. The use of PQ/T hybrid KEMs with EAP-AKA' is specified in {{?I-D.ietf-emu-hybrid-pqc-eapaka}}.

# PQ KEM Enhancements by Design

This document specifies the following changes and enhancements to enable the use of PQ KEMs in EAP-AKA':

- A new attribute, AT_PUB_KEM, is defined to carry the PQ KEM public key from the EAP server. 

- A new attribute, AT_KEM_CT, is defined to carry the ciphertext (ct) generated by the PQ KEM Encapsulation function from the EAP peer.

- The AT_KDF_FS attribute is updated to indicate the PQ KEM for generating the Master Key MK_PQ_SHARED_SECRET.

- Multiple AT_KDF_FS attributes are included in the EAP-Request to handle the EAP peer not supporting PQ KEM.

- A server that offers ECDHE lists it first in AT_KDF_FS so that legacy peers are not affected. A peer that supports this specification requests the PQ KEM as described in {{negotiation}}.

- EAP-AKA and EAP-AKA′ FS do not define a native attribute-level   fragmentation mechanism. As PQC public keys and ciphertexts may  exceed the EAP MTU, this specification defines an explicit   attribute-level fragmentation mechanism (AT_FRAGMENT) to support transport of large attribute values.

# Message Fragmentation and Reassembly

EAP-AKA and EAP-AKA' FS do not natively define fragmentation.  This specification therefore defines
attribute-level fragmentation for attributes whose total length may exceed the EAP MTU.

This specification defines an attribute-level fragmentation mechanism similar to the lock-step acknowledgment model used by EAP-TLS {{RFC5216}}. Fragmentation applies to the entire attribute, including the attribute header and value.

At most one fragmented attribute exchange (i.e., one fragmented attribute transmission in progress in either direction) MUST be active at any time.

## Fragmentation Attribute {#fragment}

When an attribute is fragmented, the sender divides the unfragmented attribute into two or more fragments. Each fragment contains a consecutive, non-overlapping sequence of octets from
the original attribute. The first fragment contains the first octets of the attribute and MUST begin with the attribute Type and Length fields. Each subsequent fragment contains the next sequence of octets from the original attribute.

The receiver reconstructs the original attribute by concatenating the Fragment Data fields from all fragments in the order received, excluding any per-fragment alignment padding. The reassembled attribute MUST NOT be processed until reassembly has completed and its length equals Total Attribute Length.

The Fragmentation attribute has the following format:

~~~ artwork
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |  AT_FRAGMENT  |    Reserved   |           Length              |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     Flags     |    Reserved   |     Total Attribute Length    |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                                                               |
   |                    Fragment Data (variable)                   |
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
Length:

A 2-octet unsigned integer indicating the length of this
AT_FRAGMENT attribute in multiples of 4 octets, including the
Type, Reserved, Length, Flags, Total Attribute Length, Fragment
Data, and any alignment padding. The total length of the AT_FRAGMENT attribute
in octets is obtained by multiplying this field by 4.

Each AT_FRAGMENT attribute MUST have a Length that is a
multiple of 4 octets.

Flags (1 octet):

The Flags field contains the following bits:

~~~ artwork
   0 1 2 3 4 5 6 7
  +-+-+-+-+-+-+-+-+
  |S|M|  Reserved |
  +-+-+-+-+-+-+-+-+
~~~


- S (First Fragment)

  Indicates that this is the first fragment of a fragmented attribute.
  This bit MUST be set on the first fragment and MUST NOT be set on
  subsequent fragments.

- M (More Fragments)
  Indicates that additional fragments follow.  
  This bit MUST be set on all fragments except the last.

- Reserved  
  MUST be set to zero on transmission and ignored on receipt.

Total Attribute Length (2 octets)

The Total Attribute Length field specifies the total length, in octets,
of the unfragmented attribute, including its Type, Reserved, Length,
Value fields, and any padding. It is encoded as an unsigned 16-bit
integer in network byte order.

This field MUST be present in all fragments belonging to the same
fragmented attribute. The value of Total Attribute Length MUST be
identical in all fragments. If the Total Attribute Length value differs
across fragments, does not correspond to the length indicated by the
Length field of the attribute being fragmented (e.g., AT_PUB_KEM), or
exceeds a locally configured limit, the receiver MUST treat this as a
protocol error and abort the authentication exchange.

Note that Length and Total Attribute Length use different units.
Length is encoded in units of four octets following EAP-AKA
conventions, whereas Total Attribute Length is encoded directly in
octets.

Total Attribute Length MUST be at least large enough
to contain the minimal header of the fragmented
attribute. Total Attribute Length MUST NOT exceed the locally
configured maximum fragment reassembly size.


## Fragmentation Procedure

* When an EAP peer receives an EAP-Request containing an attribute
  fragment with the M bit set, it MUST respond with an EAP-Response of
  the same EAP type. This EAP-Response MUST NOT contain any attributes
  and serves as a fragment acknowledgment.
 
* When an EAP server receives an EAP-Response containing an attribute
  fragment with the M bit set, it MUST respond with an EAP-Request of
  the same EAP type. This EAP-Request MUST NOT contain any attributes
  and serves as a fragment acknowledgment.

* The sender MUST NOT transmit the next fragment until the
  corresponding acknowledgment has been received.

* If the sender knows the EAP MTU, each fragment MUST be as large as
  that MTU allows. Otherwise, the sender MUST assume an EAP MTU of
  1020 octets, the minimum in Section 3.1 of {{RFC3748}}.


## Correlating Fragments and Acknowledgments

The EAP Identifier field is used to correlate fragments and
acknowledgments, as specified in Section 4.1 of {{!RFC3748}}:
 
* The Identifier in an EAP-Response MUST match the Identifier of the
  EAP-Request it responds to (Section 4.1 of {{!RFC3748}}).
 
* Fragment acknowledgments sent by the EAP peer MUST echo the
  Identifier of the fragment being acknowledged (Section 4.1 of
  {{!RFC3748}}).
 
* Retransmitted fragments MUST reuse the same Identifier value as the
  original transmission (Sections 4.1 and 4.3 of {{!RFC3748}}).
 
* Each new EAP-Request carrying a fragment or a fragment
  acknowledgment MUST use a new Identifier value (Section 4.1 of
  {{!RFC3748}}).

## Reassembly

The receiver MUST reassemble attribute fragments strictly in the order
received and MUST NOT process the fragmented attribute until all
fragments have been successfully received and validated.

The final fragment is identified by the M bit being cleared (M = 0). The
receiver MUST acknowledge each fragment with the M bit set, using the
lock-step procedure defined for fragmentation. The next EAP message of
the exchange is the response to the final fragment.

During the fragmentation phase (i.e., while the M bit is set in
AT_FRAGMENT), the EAP peer MUST respond to each
EAP-Request/AKA'-Challenge fragment with an
EAP-Response/AKA'-Challenge message containing a zero-length attribute
payload. These responses serve solely as transport-level acknowledgments
and MUST NOT trigger any AKA' cryptographic processing.

The EAP peer MUST NOT initiate USIM processing (e.g., passing RAND and AUTN to the USIM) 
while attribute fragmentation is in progress. USIM processing has to occur only 
after the final fragment (M = 0) has been received and the complete attribute 
set has been successfully reassembled and validated. At that point, the peer will
invoke the AKA' algorithm using the RAND and AUTN values contained in the 
reassembled message.

If a fragment is lost or corrupted, normal EAP retransmission procedures
apply. Retransmitted fragments MUST use the same EAP Identifier value
as the original transmission.

The receiver MUST verify that:

- The first fragment has the S bit set and subsequent fragments do not; and
- The cumulative length of all received Fragment Data fields equals the
  Total Attribute Length.

Any inconsistency in fragmentation state (including unexpected S or M bit usage, receipt of a new initial fragment while reassembly is in
progress, length mismatch, or malformed sequencing) MUST be treated
as a protocol error, and the authentication exchange MUST be
aborted. If reassembly cannot be successfully completed after a bounded
number of retransmissions, the authentication exchange MUST be
aborted.

For a fragmented message, AT_MAC is carried only in the packet containing the final fragment. AT_MAC is calculated as specified in Section 10.15 of {{RFC4187}} over that packet, with the message-specific data being all earlier packets carrying fragments of that message, concatenated in transmission order.

Processing of data contained in reassembled fragmented attributes MUST
occur only after successful AT_MAC verification. Fragmentation therefore
does not alter the integrity protection scope of the EAP packet.

## Fragment Ordering and Flow Control

Fragment transmission follows a lock-step request/response model. The sender MUST NOT transmit fragment N+1 until the EAP exchange acknowledging fragment N has completed. Consequently, at most one unacknowledged fragment exists in a fragmented attribute exchange at any time.

Explicit fragment sequence numbers are therefore not required. The receiver determines fragment ordering from the current reassembly state and the EAP Request/Response exchange. Loss of a fragment or its acknowledgment is handled using the EAP retransmission procedures defined in {{RFC3748}}.

This specification intentionally does not support pipelining multiple fragments or cumulative acknowledgments. Such mechanisms would require additional sequencing, buffering, loss-recovery, and flow-control procedures and would introduce an additional transport mechanism within EAP. The lock-step mechanism instead follows the EAP Request/Response model and limits the amount of unacknowledged fragmented data maintained by either endpoint.

## Applicability

This fragmentation mechanism applies to any attribute within this EAP method whose encoded length exceeds the EAP MTU (e.g., AT_PUB_KEM or AT_KEM_CT). Attributes that fit within a single EAP packet MUST be sent unfragmented.

AKA'-Identity messages are not protected by AT_MAC, because no keys exist yet. AT_CHECKCODE ({{RFC4187}}) carries a hash of all AKA'-Identity messages in the later AKA'-Challenge messages, which are protected by AT_MAC. Each side compares the received hash with its own, so any modification of the AKA'-Identity messages causes authentication to fail.

If AT_FRAGMENT is not used in AKA'-Identity messages, this document does not change the use of AT_CHECKCODE; it remains optional as specified in {{RFC4187}}.

If AT_FRAGMENT is used in any AKA'-Identity message, AT_CHECKCODE MUST be included in the EAP-Request/AKA'-Challenge carrying AT_PUB_KEM and in the EAP-Response/AKA'-Challenge carrying AT_RES. Section 10.13 of {{RFC4187}} requires this because AT_FRAGMENT is an attribute not defined in {{RFC4187}}.

The following diagram details how the fragmentation works for both request and response:

~~~ artwork
Peer                                               Server
 |                                                     |
 |                 <- EAP-Request / Identity (Id=1)    |
 |                                                     |
 | EAP-Response / Identity (Id=1) ->                   |
 |                                                     |
 |             <- EAP-Request / AKA'-Challenge (Id=2)  |
 |                (unfragmented attributes)            |
 |                                                     |
 | EAP-Response / AKA'-Challenge (Id=2) ->             |
 |   (AT_KDF_FS change request)                        |
 |                                                     |
 |========== Server-Initiated Fragmentation ===========|
 |                                                     |
 |             <- EAP-Request / AKA'-Challenge (Id=3)  |
 |                (Fragment 1: S=1, M=1)               |
 |                                                     |
 | EAP-Response / AKA'-Challenge (Id=3) ->             |
 |   (ACK, no attributes)                              |
 |                                                     |
 |             <- EAP-Request / AKA'-Challenge (Id=4)  |
 |                (Fragment 2: M=1)                    |
 |                                                     |
 | EAP-Response / AKA'-Challenge (Id=4) ->             |
 |   (ACK, no attributes)                              |
 |                                                     |
 |             <- EAP-Request / AKA'-Challenge (Id=5)  |
 |                (Fragment 3: M=0, last fragment)     |
 |                                                     |
 |=========== Peer-Initiated Fragmentation ============|
 |                                                     |
 | EAP-Response / AKA'-Challenge (Id=5) ->             |
 |   (Fragment 1: S=1, M=1)                            |
 |                                                     |
 |             <- EAP-Request / AKA'-Challenge (Id=6)  |
 |                (ACK, no attributes)                 |
 |                                                     |
 | EAP-Response / AKA'-Challenge (Id=6) ->             |
 |   (Fragment 2: M=0, last fragment)                  |
 |                                                     |
 |             <- EAP-Success (Id=6)                   |
 |                                                     |
~~~

The term “ACK” in the above figure is used for illustrative purpose to describe an EAP-Request or EAP-Response of the same EAP method type that contains no attributes and is sent solely to acknowledge receipt of a fragment.

# Protocol Construction

The above section outlines how the fragmentation works. This section defines the construction for PQ KEM in EAP-AKA' FS and the other params that are sent via EAP Req/Resp AKA'-Challenge.
 
## Protocol Call Flow


     USIM           Peer                        Server              AD
      |              |                            |                |
      |              |           EAP-Req/Identity |                |
      |              |<---------------------------+                |
      |              |                            |                |
      |              | EAP-Resp/Identity          |                |
      |              | (Privacy-Friendly)         |                |
      |              +--------------------------->|                |
      |      +-------+----------------------------+----------------+--+
      |      | Server now has an identity for the peer. The server    |
      |      | then asks the help of AD to run AKA algorithms,        |
      |      | generating RAND, AUTN, XRES, CK, IK. Typically, the    |
      |      | AD performs the first part of key derivations so that  |
      |      | the authentication server gets the CK' and IK' keys    |
      |      | already tied to a particular network name.             |
      |      +-------+----------------------------+----------------+--+
      |              |                            |                |
      |              |                            | ID, key deriv. |
      |              |                            | function,      |
      |              |                            | network name   |
      |              |                            +--------------->|
      |              |                            |                |
      |              |                            |    RAND, AUTN, |
      |              |                            | XRES, CK', IK' |
      |              |                            |<---------------+
      |      +-------+----------------------------+----------------+--+
      |      | Server now has the needed authentication vector. It    |
      |      | generates an ECDHE key pair and a PQ KEM key pair. It  |
      |      | lists an ECDHE value first in AT_KDF_FS, followed by   |
      |      | the PQ KEM values, and includes AT_PUB_ECDHE but not   |
      |      | AT_PUB_KEM.                                            |
      |      +-------+----------------------------+----------------+--+
      |              |                            |                |
      |              | EAP-Req/AKA'-Challenge     |                |
      |              | AT_RAND, AT_AUTN, AT_KDF,  |                |
      |              | AT_KDF_INPUT,              |                |
      |              | AT_KDF_FS (ECDHE),         |                |
      |              | AT_KDF_FS (PQ KEM),        |                |
      |              | AT_PUB_ECDHE, AT_MAC       |                |
      |              |<---------------------------+                |
    +--+--------------+----------------------------+---------+     |
    | The peer checks if it wants to do the FS extension. A  |     |
    | peer that does not support RFC 9678 ignores AT_KDF_FS  |     |
    | and AT_PUB_ECDHE and continues per RFC 9048. A peer    |     |
    | that supports RFC 9678 but not this document continues |     |
    | with ECDHE per RFC 9678. A peer that supports this     |     |
    | document requests the PQ KEM value using the change    |     |
    | procedure in Section 6.2 of RFC 9678. It does not run  |     |
    | the AKA algorithm on this message.                     |     |
    +--+--------------+----------------------------+---------+     |
      |              |                            |                |
      |              | EAP-Resp/AKA'-Challenge    |                |
      |              | AT_KDF_FS (PQ KEM)         |                |
      |              +--------------------------->|                |
      |      +-------+----------------------------+----------------+--+
      |      | The server re-sends the challenge with the selected    |
      |      | PQ KEM value first in AT_KDF_FS, followed by the       |
      |      | original list, and includes AT_PUB_KEM instead of      |
      |      | AT_PUB_ECDHE.                                          |
      |      +-------+----------------------------+----------------+--+
      |              |                            |                |
      |              | EAP-Req/AKA'-Challenge     |                |
      |              | AT_RAND, AT_AUTN, AT_KDF,  |                |
      |              | AT_KDF_INPUT,              |                |
      |              | AT_KDF_FS (PQ KEM),        |                |
      |              | AT_KDF_FS (ECDHE),         |                |
      |              | AT_KDF_FS (PQ KEM),        |                |
      |              | AT_PUB_KEM, AT_MAC         |                |
      |              |<---------------------------+                |
    +--+--------------+----------------------------+---------+     |
    | The peer queries the auth parameters from the USIM     |     |
    | card.                                                  |     |
    +--+--------------+----------------------------+---------+     |
      |              |                            |                |
      |   RAND, AUTN |                            |                |
      |<-------------+                            |                |
      |              |                            |                |
      | CK, IK, RES  |                            |                |
      +------------->|                            |                |
    +--+--------------+----------------------------+---------+     |
    | The peer verifies AT_MAC and checks that the AT_KDF_FS |     |
    | list differs from the original list only by the        |     |
    | requested change (Section 6.2 of RFC 9678). It then    |     |
    | calculates the PQ KEM shared secret from the server's  |     |
    | PQ KEM public key, derives all EAP-AKA' key values,    |     |
    | and constructs a full response.                        |     |
    +--+--------------+----------------------------+---------+     |
      |              |                            |                |
      |              |EAP-Resp/AKA'-Challenge     |                |
      |              | AT_RES, AT_KEM_CT,         |                |
      |              | AT_MAC                     |                |
      |              +--------------------------->|                |
      |      +-------+----------------------------+----------------+--+
      |      | The server now has all the necessary values. It        |
      |      | generates the PQ KEM shared secret and checks the RES  |
      |      | and MAC values received in AT_RES and AT_MAC,          |
      |      | respectively. Success requires both to be found        |
      |      | correct. Note that when this document is used,         |
      |      | the keys generated from EAP-AKA' are based on CK, IK,  |
      |      | and PQ KEM shared secret value. When the PQ KEM        |
      |      | extension is successfully negotiated, compromise of    |
      |      | the AKA long-term key alone does not enable an         |
      |      | adversary to derive MK_PQ_SHARED_SECRET from a         |
      |      | previously recorded protocol exchange. Deriving this   |
      |      | key additionally requires the PQ KEM shared secret ss, |
      |      | whose confidentiality relies on the security of the    |
      |      | negotiated PQ KEM.                                     |
      |      +-------+----------------------------+----------------+--+
      |              |                            |                |
      |              |                EAP-Success |                |
      |              |<---------------------------+                |
      |              |                            |                |
      

## Key Steps in protocol construction

We outline the following key steps in the protocol:

- Server generates the PQ KEM public key(pk), private key (sk) pair. The server obtains the Authentication Vector (AV) from the AD. The server PQ KEM key pair is derived as:

~~~
   (pk, sk) = kemKeyGen()
~~~

- The server will store the expected response XRES, the PQ KEM private key sk. The server will forward the authenticator part (AUTN) of the AV to peer along with pk.

- The USIM will validate the AUTN received, also verifies the MAC. After the verification is successful and if the peer also supports the forward secrecy, peer will invoke kemEncaps using pk:

~~~
   (ct, ss) = kemEncaps(pk) 
~~~

"ct" is the ciphertext from kemEncaps whereas "ss" is shared secret key. 

- The peer will send the Authentication result RES and ct to the server.

- The server will verify the RES with XRES. The server uses the ciphertext ct and the PQ KEM private key sk to decapsulate the shared secret:

~~~
   ss = kemDecaps(ct, sk)
~~~

If kemDecaps() fails, the server MUST behave as if authentication failed.

The decapsulated ss from kemDecaps is the shared secret key derived from kemEncaps. The peer and the server first generate the MK_PQ_SHARED_SECRET and subsequently generate MSK, EMSK as shown below:

~~~
   MK = PRF'(IK'|CK',"EAP-AKA'"|Identity)
   MK_PQ_SHARED_SECRET = PRF'(IK'|CK'|ss,"EAP-AKA' FS PQ"| Length(Identity) | Identity | Length(ct) | ct)
   K_encr = MK[0..127]
   K_aut = MK[128..383]
   K_re = MK_PQ_SHARED_SECRET [0..255] 
   MSK = MK_PQ_SHARED_SECRET [256..767] 
   EMSK = MK_PQ_SHARED_SECRET [768..1279]
~~~

where, pk is PQ KEM public key from the EAP server, ct is the ciphertext from the kemEncaps and it is triggered by the EAP peer only. Identity is as defined in Section 3.3 of {{RFC9048}}. Length(X) is the length of X in octets, encoded as a 2-octet unsigned integer in network byte order. The label "EAP-AKA' FS PQ" separates MK_PQ_SHARED_SECRET from MK_ECDHE (Section 6.3 of {{RFC9678}}).


# Extensions to EAP-AKA' FS

The public key and ciphertext sizes of a PQ KEM are fixed. The
receiver MUST abort the authentication exchange if the Value of
AT_PUB_KEM or AT_KEM_CT, excluding padding, does not match the size
for the negotiated PQ KEM.

## AT_PUB_KEM {#pqkem}

   The format of the AT_PUB_KEM attribute is shown below.

~~~
      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
     | AT_PUB_KEM    |   Reserved    |         Length                |
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
     |                                                               |
     |                       Value (variable)                        |
     |                                                               |
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
      
   The fields are as follows:

   AT_PUB_KEM:
   
   This is set to TBA1 by IANA.

   Reserved:
   A 1-byte field reserved for future use. Including this field ensures that the fixed header (Type, Reserved, Length) is 4 bytes long, maintaining 4-byte alignment for the following Value field. The Reserved field MUST be set to 0 on transmission and ignored on receipt.

   Length:
   
   A 2-byte unsigned integer indicating the length of this attribute in multiples of 4 octets, including the Type, Reserved, Length, and Value fields, as well as any padding.

   The total length of the attribute in octets is obtained by multiplying this field by 4.

   This differs from the attribute format used in EAP-AKA {{!RFC4187}}, where the Length field is 1 byte. The modification is necessary because PQ KEM public keys, such as those defined in ML-KEM-1024, will be 1568 bytes, which would exceed the 1024-byte limit imposed by the original EAP-AKA format.

   Value: 

      *  EAP-Request: It contains the public key, which is the PQ KEM public key from the EAP server.

   Because the length of the attribute must be a multiple of 4 bytes, the sender pads the Value field with zero bytes when necessary. To retain the security of the keys, the sender SHALL generate a fresh value for each run of the protocol.

## AT_KEM_CT {#pqct}

   The format of the AT_KEM_CT attribute is shown below.

~~~
      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
     | AT_KEM_CT     |   Reserved    |         Length                |
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
     |                                                               |
     |                   Value (variable)                            |
     |                                                               |
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
      
   The fields are as follows:

   AT_KEM_CT:
   
   This is set to TBA2 by IANA.

   Reserved:
   A 1-byte field reserved for future use. The Reserved field MUST be set to 0 on transmission and ignored on receipt.

   Length:

   A 2-byte unsigned integer indicating the length of this attribute in multiples of 4 octets, including the Type, Reserved, Length, and Value fields, as well as any padding.

   The total length of the attribute in octets is obtained by multiplying this field by 4.
   
   This differs from the format used in EAP-AKA {{!RFC4187}}, where the Length field is 1 byte. The change is necessary because ciphertexts produced by PQ KEM algorithms, such as 1568 bytes in ML-KEM-1024 will exceed the 1024 byte limit imposed by the original EAP-AKA attribute format.

   Value:
      
      *  EAP-Response: It contains the ciphertext (ct) from the PQ KEM Encapsulation function from the EAP peer.


   Because the length of the attribute must be a multiple of 4 bytes, the sender pads the Value field with zero bytes when necessary. To retain the security of the keys, the sender SHALL generate a fresh value for each run of the protocol.

## AT_KDF_FS {#kdfs}

The AT_KDF_FS attribute is defined in Section 6.2 of {{RFC9678}} and is used to negotiate the forward-secrecy key derivation function. This document reuses the AT_KDF_FS attribute without modifying its attribute format. This document extends the "EAP-AKA' AT_KDF_FS Key Derivation Function Values" registry with values identifying the PQ KEM-based key derivation functions defined in this specification.

The server indicates its supported forward-secrecy key derivation functions using AT_KDF_FS as specified in {{RFC9678}}. When multiple AT_KDF_FS attributes are included, their ordering indicates the server's preference, as specified by {{RFC9678}}.

A peer supporting this specification selects a mutually supported PQ KEM-based key derivation function according to the negotiation procedure defined in {{RFC9678}}. Selection of a PQ KEM-based value indicates use of the corresponding PQ KEM and the MK_PQ_SHARED_SECRET key derivation defined in this document.

If no mutually supported PQ KEM-based value is selected, the endpoints follow the negotiation and fallback behavior defined by {{RFC9678}} and {{RFC9048}}, as applicable.

# Capability Negotiation {#negotiation}

Support for PQ KEM is negotiated using the AT_KDF_FS attribute.

AT_PUB_KEM, AT_KEM_CT, and AT_FRAGMENT use an extended attribute header format
that is incompatible with legacy EAP-AKA and EAP-AKA' implementations.
Therefore, AT_PUB_KEM and AT_KEM_CT MUST NOT be sent, and AT_FRAGMENT
MUST NOT be sent in AKA'-Challenge messages, unless a mutually
supported PQ KEM has been successfully negotiated via AT_KDF_FS, or
the server does not offer ECDHE.

When the server offers ECDHE, it lists an ECDHE value first in
AT_KDF_FS, followed by the AT_KDF_FS values for the PQ KEMs
({{kdfs}}), and includes AT_PUB_ECDHE but not AT_PUB_KEM. A peer that
supports this specification and one of the offered PQ KEMs MUST request
it using the change procedure in Section 6.2 of {{RFC9678}}.
The server then re-sends the AKA'-Challenge with AT_PUB_KEM.

A server that does not offer ECDHE lists the AT_KDF_FS value for its
preferred PQ KEM first and includes AT_PUB_KEM, using AT_FRAGMENT if needed,
in the first EAP-Request/AKA'-Challenge, as specified in {{RFC9678}}.
Legacy and {{RFC9678}}-only peers cannot parse AT_PUB_KEM and fail
authentication with such a server.

Either side MAY require a PQ KEM by local policy. A server that
requires a PQ KEM and finds that the peer did not select one MUST
behave as if authentication failed.

A peer that requires a PQ KEM MUST behave as if AUTN were incorrect
(Section 6.5.4 of {{RFC9678}}) in either of these cases:

* AT_KDF_FS contains no PQ KEM value.

* An EAP-Request/AKA'-Challenge lists a PQ KEM value first in
  AT_KDF_FS but does not include AT_PUB_KEM.

# ML-KEM

ML-KEM offers several parameter sets with varying levels of security and performance trade-offs. This document specifies the use of the ML-KEM algorithm at three security levels: ML-KEM-512, ML-KEM-768, and ML-KEM-1024. The main security property for KEMs standardized in the NIST Post-Quantum Cryptography Standardization Project is indistinguishability under adaptive chosen ciphertext attacks (IND-CCA2) (see Section 9.2.1 of {{RFC9958}}). The public/private key sizes, ciphertext sizes, and PQ security levels of ML-KEM are detailed in Section 11 of {{RFC9958}}.

# Security Considerations

An adversary that records the exchange and later obtains the
long-term key cannot derive MSK or EMSK, even with a CRQC. The same
holds for an adversary that obtains the long-term key first and then
passively observes the exchange. An adversary that holds the
long-term key and actively takes part in the exchange can impersonate
the network. This document does not prevent that.

The security of the PQ KEM algorithm depends on a high-quality pseudo-random number generator. For further discussion on random number generation, see {{?RFC4086}}.

A PQ KEM key pair MUST be used in only one EAP session. Then compromise of one session does not affect any other session, which forward secrecy requires.

AT_MAC protects the AT_KDF_FS offer and the peer's selection, because the final EAP-Request/AKA'-Challenge carries both the selected value and the original list (Section 6.2 of {{RFC9678}}). An attacker that holds the long-term key can still remove the PQ KEM offer. Deployments that need protection against this MUST require a PQ KEM by local policy.

Implementations MUST enforce a locally configured maximum Total Attribute Length for fragmented attributes. If the Total Attribute Length exceeds this limit, the attribute MUST be rejected and the authentication exchange aborted. This limit has to be chosen to mitigate DoS attack with support for large PQC key material.

The pseudo-random function (PRF') binds the shared secret to the ciphertext (ct), achieving MAL-BIND-K-CT. The ML-KEM already achieves LEAK-BIND-K-PK as the hash of the PQ KEM public key is an input to the computation of the shared secret (ss) (line 1 of ML-KEM.Encaps_Internal algorithm in {{FIPS203}}). This suffices because the server generates its own key pair.  These computational binding properties for KEMs are defined in {{CDM}}.

## Selecting ML-KEM Variants

ML-KEM is believed to be IND-CCA2 secure based on multiple analyses. The ML-KEM variant and its underlying components should be selected consistently with the desired security level. For further clarity on the sizes and security levels of ML-KEM variants, please refer to the tables in Sections 11 and 12 of {{RFC9958}}.

# IANA Considerations

   Three new Attribute Type values (TBA1, TBA2, and TBA3) are requested
   from IANA for AT_PUB_KEM ({{pqkem}}), AT_KEM_CT ({{pqct}}), and
   AT_FRAGMENT ({{fragment}}) in the "Attribute Types (Non-Skippable
   Attributes 0-127)" registry under the "EAP-AKA and EAP-SIM
   Parameters" group.
 
   IANA is requested to update the registry "EAP-AKA' AT_KDF_FS
   Key Derivation Function Values" with the PQ KEM algorithm entries:

~~~
   +=========+===============================+=========================+
   | Value   | Description                   | Reference               |
   +=========+===============================+=========================+
   | TBA4    | EAP-AKA' with MLKEM512        | [TBD BY IANA: THIS RFC] |
   +=========+===============================+=========================+
   | TBA5    | EAP-AKA' with MLKEM768        | [TBD BY IANA: THIS RFC] |
   +=========+===============================+=========================+
   | TBA6    | EAP-AKA' with MLKEM1024       | [TBD BY IANA: THIS RFC] |
   +=========+===============================+=========================+
~~~

--- back

# Acknowledgements

This draft leverages text from {{RFC9678}}. The authors thank Wang Guilin, John Mattsson, Heikki Vatiainen and Alan DeKok for their contributions to this specification.
