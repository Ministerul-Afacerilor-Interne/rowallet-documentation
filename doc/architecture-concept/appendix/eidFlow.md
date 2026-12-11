# A.1 eID Flow

This document provides guidance on the electronic identification of the user with the Romanian electronic identity card (CEI, *Cartea electronică de identitate*) within the [PID issuance](../03-data-flows/21-pid-issuance.md), where it is the means of remote enrolment at level of assurance high ([RO PID Rulebook][ro-pid], RO_PID_02 and RO_PID_31). The PID issuance shows the identification with the CEI as a single step; this document details it at the level the Wallet Instance (WI) needs. It does not describe the internals of the eID Client or of the eID Server, which the Ministry of Internal Affairs (MoIA) operates.

## eID Client

The WI contains an eID Client (see [Wallet Instance](../02-architecture/01-decomposition.md#214-wallet-instance-wi)) that performs the identification with the CEI. After the Pushed Authorization Request (PAR), the WI hands the authorization request to the eID Client, which runs the whole identification as a single operation: it starts the authorization at the PID Provider (PP), communicates with the eID Server and reads the CEI over NFC. It returns to the WI the outcome (on failure, the kind of error, the action to take and, after a wrong CEI authentication PIN, the number of remaining attempts) and the *pp_finish_authorization_uri*, the address at the PP with which the WI continues the PID issuance.

The WI provides the eID Client with what it needs to authenticate the WI towards the eID Server, and with the [CAN and the CEI authentication PIN](#the-cei) entered by the user. The private key of the WI never leaves the secure hardware.

## The CEI

The WI does not process the internal structure of the CEI chip. The following information is provided to clarify the terminology used below. The CEI chip contains, among other things:

- the personal and biometric data of the holder, protected by cryptographic security mechanisms in accordance with ICAO Doc 9303
- an authentication certificate issued by DGEP; electronic authentication requires a 4-digit PIN, the CEI authentication PIN
- an advanced electronic signature certificate issued by DGEP; electronic signing requires a separate 6-digit PIN, and the WI does not use this certificate

The CEI has the following access mechanisms:

| mechanism                         | source                                      | used for                                                      | limitations                                                      |
| --------------------------------- | ------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------- |
| CAN (Card Access Number)          | printed on the card                         | opening the secure channel to the chip                        | none; anyone holding the card can read the CAN                   |
| CEI authentication PIN (4 digits) | chosen by the holder when receiving the CEI | electronic authentication with the authentication certificate | retry counter; the card blocks the PIN when the counter runs out |

Furthermore, there are some limitations that the WI has to take into account:

- the WI can neither unblock nor change the CEI authentication PIN; once blocked, it has to be unblocked outside the Wallet
- the CEI is used for enrolment only and is not a source of PID attribute values; all values come from the National Register of Persons (RNEP, RO_PID_04)
- a user who does not hold a CEI, for example one holding a national identity card without a chip, cannot enrol remotely (RO_PID_31)

## Identification Flow

The following sequence diagram summarizes the identification with the CEI within the PID issuance:

```plantuml
@startuml

'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 500
'Align text on arrows to center
skinparam sequenceMessageAlign center

'Macro for colored [TLS] block
!function tls()
!return "<color #118888>[TLS]</color>"
!endfunction

title
  Identification with the CEI within the PID Issuance

  solid line arrows represent technical functionality, dotted line arrows represent non-technical/user functionality
end title

actor u as "User"
participant ci as "CEI"
participant wi as "Wallet Instance / App (WI)\nwith eID Client"
participant pp as "PID Provider (PP)"
participant es as "eID Server"
participant rnep as "RNEP"

autonumber "<b>(000)"

u <--> wi : user confirms the identification with their CEI, enters the CAN and the CEI authentication PIN
wi <-> pp : tls() Pushed Authorization Request, see PID issuance
wi -> pp : tls() Authorization Request
pp -> wi : tls() HTTP 303 with a short-lived reference to the identification and //pp_finish_authorization_uri//
wi -> es : tls() start the identification as an attested WI
es -> wi : tls() challenge for the card
wi -> wi : check the challenge
u --> ci : user taps the CEI against the back of the device, once
wi <-> ci : read the personal data and check their integrity
wi <-> ci : verify the CEI authentication PIN, the card signs the challenge with its authentication key
wi -> es : tls() card authentication data
es -> es : verify the CEI, including the authenticity of its data
es <-> rnep : look up the holder and the document

alt identification succeeded
  es -> pp : tls() identification result with the attribute values of RNEP
  es -> wi : tls() outcome, without personal data
  wi -> pp : tls() HTTP GET <//pp_finish_authorization_uri//>, the PID issuance continues
else identification failed at any step
  wi --> u : inform the user about the error, see Usage within the Wallet App
end

@enduml
```

In summary:

- the CEI is presented once: the WI asks for the CAN and the CEI authentication PIN before the user taps the card, and the whole card interaction happens within this single tap
- the integrity of the personal data is checked before the CEI authentication PIN is verified, so a card with inconsistent data uses up no PIN attempt
- the card is evidence, not the source of the PID values: the eID Server compares the personal data of the card with RNEP, and the PID carries the values of RNEP (RO_PID_04)
- the WI never receives personal data from the eID Server: the eID Server delivers the result directly to the PP
- the WI calls the *pp_finish_authorization_uri* that it received from the PP, never a URL received from the eID Server; the PP decides on the outcome of the authorization

## Usage within the Wallet App

The calls to the eID Client need to be aligned with the user flow (UX) and UI screens. The WI should:

- before sending the PAR, ask the user to confirm the identification with their CEI and to enter the CAN and the CEI authentication PIN, informing them that the eID Server verifies the CEI so that DGEP, the PID Provider, can issue the PID, that the PID values are taken from RNEP and not from the card, and where to find the information on the processing of their personal data that the controller provides ([GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Articles 12 and 13)
- end the PID issuance if the user does not confirm
- tell the user not to remove the card during the card interaction (steps 009 and 010 of the diagram above), and display progress
- call the *pp_finish_authorization_uri* after a successful outcome, and also when no outcome arrives after the card data was sent, as the result may already have reached the PP
- tell the user about errors and failures of the identification, without naming the data that could not be confirmed
- after a wrong CAN, a wrong CEI authentication PIN (showing the remaining attempts) or a lost NFC connection, ask for the CAN or the CEI authentication PIN again and start the [PID issuance](../03-data-flows/21-pid-issuance.md) again with a new PAR; the earlier issuance session simply expires
- if the NFC connection is lost during the verification of the CEI authentication PIN, the attempt may already be used up: ask the user to confirm before trying the CEI authentication PIN again
- when the CEI authentication PIN is blocked, tell the user that it has to be unblocked outside the Wallet; for any other error, follow the action returned by the eID Client (retry, retry later after the waiting time it returns, or end the identification); the WI adds no automatic retries of its own
- never store or log the CAN, the CEI authentication PIN or the data read from the card, and clear the CAN and the CEI authentication PIN from memory as soon as the identification has ended

## NFC

Reading the CEI requires NFC, so NFC is a mandatory device feature. Devices that do not support NFC should be excluded:

- on iOS: iPhone 7 and later with iOS 13 or later can read the CEI; the app declares the ISO 7816 application identifiers it selects
- on Android: utilize `uses-feature` in [Android manifest](https://developer.android.com/develop/connectivity/nfc/nfc#manifest)

Finding the correct position for the CEI can be difficult, because the NFC antenna is in different places on different devices. The WI should therefore show the user where to hold the CEI:

- on iOS: the NFC antenna is at the top on all recent iPhones
- on Android: the position of the NFC antenna varies across devices
    - use [NfcAntennaInfo API](https://developer.android.com/reference/android/nfc/NfcAntennaInfo) supported since Android 14 (API level 34), unfortunately this is still quite new
    - use a database of common phones and match the device name to display the antenna information, for example [Samsung](https://www.samsung.com/hk_en/nfc-support/#devicelist), [Google Pixel](https://support.google.com/pixelphone/answer/7157629) and [some](https://seritag.com/learn/nfc-enabled-phones/) [others](https://stackoverflow.com/a/74071181/3382542)
    - a card that is already on the antenna when reading starts may not be detected; in that case, ask the user to remove the card and tap it again

[ro-pid]: https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid/blob/master/RO_PID.md
