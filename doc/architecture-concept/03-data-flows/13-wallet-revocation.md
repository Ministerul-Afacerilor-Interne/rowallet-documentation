# 3.1.3  Wallet Revocation
<!-- RO modification: RO decision on the scope of revocation added; the revocation code is stored by clipboard or share sheet instead of PDF and password manager, both revocation flows adapted (steps renumbered); colour macro `$DEWallet` renamed to `$default`. -->

The revocation of a Wallet Instance may happen for various reasons:

- the user revokes its Wallet Instance, e.g. because it lost its device
- the MDVM revokes a Wallet Instance due to security reasons of the device or wallet app
- the Wallet Provider revokes the RWSCA due to security reasons

The RO Wallet takes over this revocation, including the [revocation code](#revocation-code) for a lost or stolen device. A change of the PID data, e.g. of the name, does not trigger a revocation: the existing PID becomes outdated but stays valid, and it is left to the user to request a new PID.

## Wallet Revocation by the User

A common use case for revocation of the Wallet Instance is that the user has lost its device and wants to prevent any mis-use. A loss of the user's device alone is not a security problem, as the [platform authentication](11-wallet-activation.md#platform-authenticator) protects the unlocking of the wallet app and the [Remote WSCA PIN](../05-remote-wsca/01-remote-wsca.md#55-rwsca-pin) additionally protects the PID. However, the user must have additional means to prevent the mis-use of the wallet and its contained credentials, in case the platform authentication and/or RWSCA-PIN are leaked or known by adversaries.

For these reasons, a revocation mechanism is established between the user and the Wallet Provider Backend (WPB) during wallet activation. The revocation mechanism must be independent from the Wallet Instance ("out-of-band"), as it is assumed that the user has no access to its device. The setup of the wallet revocation mechanism takes place during the [Wallet Activation](11-wallet-activation.md). The WPB stores the information for out-of-band authentication of the user in its WPB account database. The available revocation mechanisms are:

- [revocation code](#revocation-code)

The Wallet Provider Backend (WPB) provides a website, where the user can authenticate with the revocation mechanism established during wallet activation. The WPB tries to verify and associate the authentication to a specific Wallet Instance in its WPB account database. If the WPB successfully matches the incoming revocation request to a Wallet Instance, it takes the following actions:

- signaling to the Wallet Instance to [self-lock](#wallet-instance-self-locking) and delete all local data
- signaling to the PID/EAA Providers by setting the status of the [Wallet Instance Attestation](../04-wallet-provider-backend/01-wallet-provider-backend.md#45-wallet-instance-attestation) to revoked that will trigger the [revocation chaining](#revocation-chaining).
- signaling to the other backends (MDVM and RWSCA) to mark the Wallet Instance as revoked as well, see [revocation propagation between backends](#revocation-propagation-between-backends).

### Revocation code

For the revocation code mechanism the WPB generates a random secret (*wpb_wi_revocation_secret*) with sufficient entropy during [wallet activation](11-wallet-activation.md). The WPB stores the hash of *wpb_wi_revocation_secret* in the WPB account database. Storing the hash ensures that potential database leaks do not allow to revoke arbitrary Wallet Instances. The WPB uses the raw *wpb_wi_revocation_secret* and encodes it as a single string using [Bech32](https://en.bitcoin.it/wiki/BIP_0173). Bech32 encoding combines base32 encoding (with a good tradeoff between size and user convenience to avoid similar characters) and BCH error detection/correction (in case users need to type the revocation code manually). The resulting revocation code *wpb_wi_revocation_code* is returned to the WI. An example for the Bech32-encoded *wpb_wi_revocation_code*:
```
rev1hg6cezmwhl00pk54ysfaggpx5ys44ks9
```

In the user interface, the revocation code is called the blocking key ("cheie de blocare"). The user is instructed about the revocation mechanism and the website for wallet revocation. The WI offers the user different options to store the code:

- copy the code to the clipboard
- share the code through the share sheet of the mobile operating system, e.g. to a messenger, e-mail, notes app or password manager

If the user wants to revoke the WI, it has to open the WPB's revocation website. The user is once more explained the consequences of wallet revocation. The website contains a single text input form for the Bech32-encoded *wpb_wi_revocation_code*, where the user types or pastes the code from the place where it stored it.

The WPB will decode the *wpb_wi_revocation_code*, identify the account by *wpb_wi_id* and verify the revocation request by *wpb_wi_revocation_secret* and proceed to take actions to revoke the WI.

The user's revocation code is created during wallet activation. It can not be changed, but the user may go to the settings to view the revocation code again. Later iterations of the WI may allow to renew the revocation code, but is currently not supported.

### Revocation Setup

The following section describes the flow for the setup of user-initiated wallet revocation using the revocation code.

```plantuml
@startuml
'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 500
'Align text on arrows to center
skinparam sequenceMessageAlign center
'padding between boxes
skinparam BoxPadding 100

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$details = blue
!$default = black

title
  Wallet Revocation Setup
end title

autonumber "<b>(000)"

participant user as "User"
participant wi as "Wallet Instance / App (WI)"
participant wpb as "Wallet Provider Backend (WPB)"

color($details)
wi <-> wpb: Wallet Registration returns //wpb_wi_revocation_code//
color($default)

wi -> user : show introduction/options for wallet revocation

wi <-> user : offer and chose options to copy or store the //wpb_wi_revocation_code//
alt clipboard
  wi -> wi : copy //wpb_wi_revocation_code// to the mobile OS clipboard
else share
  wi -> wi : compose a text with the URL of the revocation website and the //wpb_wi_revocation_code//
  wi -> user : open the share sheet of the mobile OS to pass the text to an app chosen by the user
end

@enduml
```

The following table describes the steps of the sequence diagram in more detail:

| No  | Description |
|-----|----|
| 001 | The *wpb_wi_revocation_code* is generated by the WPB and returned to the WI during [Wallet Registration](../04-wallet-provider-backend/01-wallet-provider-backend.md#421-create-account) (see Steps 011 - 014 of the Create Account operation). The [revocation code](#revocation-code) section describes its generation and encoding in more detail. |
| 002 | The WI shows the user an introduction to the wallet revocation mechanism and the options to store the *wpb_wi_revocation_code*. |
| 003 | The WI offers multiple options to the user to store the *wpb_wi_revocation_code*. This includes:<ul><li>copying the information to the Android/iOS clipboard</li><li>sharing the information through the Android/iOS share sheet</li></ul> The WI should only let the user proceed the wallet activation (app onboarding), if it clicked at least one of these options (yet the WI does not validate if the user actually stored the revocation code). |
| 004 | The first option is to store the *wpb_wi_revocation_code* to the clipboard of the mobile operating system. iOS implementations must use [UIPasteBoard](https://developer.apple.com/documentation/uikit/uipasteboard) with `localOnly` and `expirationDate` of 60 seconds. Android implementations must follow the [secure clipboard handling](https://developer.android.com/privacy-and-security/risks/secure-clipboard-handling) using `ClipDescription.EXTRA_IS_SENSITIVE`, the data is flushed automatically after some time. The text copied to the clipboard gives a brief introduction and also provide the URL to the revocation website. The *wpb_wi_revocation_code* should also be visible, so users may take a screenshot instead. |
| 005 - 006 | The WI composes a text that gives a brief introduction to the wallet revocation scenario and provides the URL of the revocation website and the *wpb_wi_revocation_code*. The WI passes the text to the share sheet of the mobile operating system ([`ACTION_SEND`](https://developer.android.com/training/sharing/send) on Android, [ShareLink](https://developer.apple.com/documentation/swiftui/sharelink) on iOS), where the user chooses the target app. |

<!-- RO modification: the PDF and password manager options are replaced by the share sheet; steps renumbered. -->

### Wallet Revocation

The following section describes the flow for the wallet revocation initiated by the user. The flow ends with the publication of a revocation event to the revocation queue. The revocation operations that the backends execute upon fetching the event are described as dedicated Revoke Account operations of the [WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#424-revoke-account), the [MDVM](../06-mdvm/02-mdvm-flows.md#623-revoke-account) and the [RWSCA](../05-remote-wsca/01-remote-wsca.md#524-revoke-account).

```plantuml
@startuml
'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 500
'Align text on arrows to center
skinparam sequenceMessageAlign center
'padding between boxes
skinparam BoxPadding 100

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$details = blue
!$default = black

title
  Wallet Revocation
end title

autonumber "<b>(000)"

participant user as "User"
participant ws as "Wallet Provider Website /\n User Agent"
participant wpb as "Wallet Provider Backend (WPB)"
participant db as "WPB account database"
queue mq as "Message Queue"

user --> ws : user opens the website for wallet revocation
user --> ws : user types or pastes //wpb_wi_revocation_code//
ws -> ws : check //wpb_wi_revocation_code// error detection locally

ws <-> wpb : rate limiting / PoW challenge + solution

ws -> wpb : </wbRevocationEndpoint>(//wpb_wi_revocation_code//)
wpb -> db : decode //wpb_wi_revocation_code// to //wpb_wi_revocation_secret//, calculate hash(//wpb_wi_revocation_secret//) and look-up database to identify //wpb_wi_id// and //mdvm_wi_id//
wpb -> mq : publish revocation event containing the //mdvm_wi_id//
wpb -> ws : return success response for the revocation request
ws -> user : display confirmation of successful wallet revocation

@enduml
```

The following table describes the steps of the sequence diagram in more detail:

| No  | Description |
|-----|----|
| 001 - 002 | The user opens the WPB's revocation website, manually or from the link in the shared text. The user types or pastes the *wpb_wi_revocation_code* from external storage, such as messenger, e-mail, notes app, password manager or physical notes. |
| 003 | The browser website locally checks the entered Bech32-encoding of *wpb_wi_revocation_code* for error detection. |
| 004 | The WPB's revocation endpoint is public and is therefore protected against automated abuse and application-layer denial-of-service through rate limiting. As the endpoint is unauthenticated, the WPB applies per-IP rate limits and throttles repeated requests. Protections may be added by non-interactive challenges issued by the WPB , e.g. Proof-of-Work (PoW) captcha. These measures protect endpoint availability; they are not required to prevent guessing of the *wpb_wi_revocation_code*. |
| 005 | The browser sends a request to the WPB's revocation endpoint containing the *wpb_wi_revocation_code* and the challenge solution. |
| 006 | The WPB decodes the *wpb_wi_revocation_code* to recover the *wpb_wi_revocation_secret* and calculates its [SHA-256](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) hash in the same way as during [wallet registration](../04-wallet-provider-backend/01-wallet-provider-backend.md#421-create-account) and performs a look-up against the WPB account database to identify whether the hash matches against a valid *wpb_wi_id*. If no entry was found, the WPB endpoint returns an error. The WPB also retrieves the *mdvm_wi_id* stored for the *wpb_wi_id*, which is used to propagate the revocation to the other backends. |
| 007 | The WPB publishes a revocation event to the revocation queue. The event contains the *mdvm_wi_id*, which identifies the Wallet Instance across all backends, see [revocation propagation between backends](#revocation-propagation-between-backends) for details. All three backends fetch the event and execute their respective Revoke Account operation ([WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#424-revoke-account), [MDVM](../06-mdvm/02-mdvm-flows.md#623-revoke-account) and [RWSCA](../05-remote-wsca/01-remote-wsca.md#524-revoke-account)) to block the account. |
| 008 - 009 | Once the WPB has verified the revocation request and published the revocation event, it returns a success response to the revocation website, which displays a confirmation of the successful wallet revocation to the user. The revocation operations of the backends are executed asynchronously to this response. |

<!-- RO modification: the PDF and password manager branches are removed; steps renumbered. -->

## Wallet Revocation by the MDVM

If the Mobile Device Vulnerability Management (MDVM) determines that revocation actions are required, this can be triggered by two conditions:

1. The MDVM identifies a new vulnerability, requiring revocation for all Wallet Instances associated with affected device classes.
2. During the renewal of an MDVM token, a security issue is detected for an individual device.

In both cases, the MDVM identifies the affected Wallet Instances. For device class–based vulnerabilities, this includes all Wallet Instances matching the vulnerable device class. For individual device issues, only the specific affected Wallet Instance is targeted.

The MDVM marks the affected accounts as revoked by setting their *mdvm_wi_state* to REVOKED and then requests the execution of revocation actions at the other two backends by publishing revocation events containing the *mdvm_wi_id* of the affected Wallet Instances to the revocation queue, see [revocation propagation between backends](#revocation-propagation-between-backends). Upon fetching these events, the WPB and the RWSCA execute their respective Revoke Account operations ([WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#424-revoke-account) and [RWSCA](../05-remote-wsca/01-remote-wsca.md#524-revoke-account)) to block the accounts.

```plantuml
@startuml
'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 500
'Align text on arrows to center
skinparam sequenceMessageAlign center
'padding between boxes
skinparam BoxPadding 100

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$details = blue
!$default = black

title
  Wallet Revocation
end title

autonumber "<b>(000)"

participant wi as "Wallet Instance / App (WI)"
participant mdvm as "Mobile Device Vulnerability Management (MDVM)"
queue mq as "Message Queue"

alt device class vulnerability
  mdvm -> mdvm : detect new vulnerability
  mdvm -> mdvm : iterate through MDVM database to filter for effected Wallet Instances
else indivdual device compromise
  wi -> mdvm : attempt MDVM token renewal
  mdvm -> mdvm : detect indivdual device compromise
end

mdvm -> mdvm : mark //mdvm_wi_state// as REVOKED for each effected //mdvm_wi_id//

mdvm -> mq : publish revocation events containing the //mdvm_wi_id// of the affected Wallet Instances

@enduml
```

The following table describes the steps of the sequence diagram in more detail:

| No  | Description |
|-----|----|
| 001 - 002 | The MDVM filters the MDVM account database for all Wallet Instances that are effected by known vulnerabilities. |
| 003 - 004 | The WI attempts to get a new MDVM token ([Android](../06-mdvm/02-mdvm-android.md#renewal-of-mdvm-token) or [iOS](../06-mdvm/02-mdvm-ios.md#renewal-of-mdvm-token)). During validation of MDVM signals, the MDVM detects a compromise of the WI's mobile device. |
| 005 | The MDVM marks the affected accounts as revoked by setting their *mdvm_wi_state* to REVOKED. This ensures that the revoked Wallet Instances can no longer renew their MDVM token, see the [MDVM renewal flows](../06-mdvm/02-mdvm-flows.md). |
| 006 | The MDVM publishes one revocation event per affected Wallet Instance to the revocation queue. Each event contains the *mdvm_wi_id*, which identifies the Wallet Instance across all backends, see [revocation propagation between backends](#revocation-propagation-between-backends) for details. Upon fetching these events, the WPB and the RWSCA execute their respective Revoke Account operations ([WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#424-revoke-account) and [RWSCA](../05-remote-wsca/01-remote-wsca.md#524-revoke-account)) to block the accounts. |

## Wallet Revocation by the Wallet Provider

The Wallet Provider performs revocation actions if a security incident affecting the trustworthiness of the cryptographic keys managed by the RWSCA, e.g. for the following reasons:

- a compromise of the WSCD hardware or firmware renders the managed keys untrustworthy.
- a vulnerability in the WSCA code compromises the integrity of key operations performed by the RWSCA.
- a compromise of the operating environment undermines the security guarantees of the RWSCA.

In all cases, the WTEs attesting to the keys managed by the RWSCA must be revoked to ensure that PID Providers can no longer rely on credentials bound to them. As the WTE currently does not contain status information, this is done by informing the PID Provider to revoke the WTE signing certificate containing *rwscd_wte_auth_pubk* out of band. This revokes all WTEs of the RWSCA at once, which is adequate as a compromise of the RWSCA would affect all RWSCA user accounts. Once the PID Provider has received the information, he revokes the refresh tokens and PID credentials as part of the [revocation chaining](#revocation-chaining).

### Revocation Chaining

!!! note "Romanian PID"
    How DGEP, as PID Provider, revokes the Romanian PID, including its part in the revocation chaining described in this section and in the revocation of WTEs by the Wallet Provider above, is to be set out in Chapter 7 of the [RO PID Rulebook](https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid/blob/master/RO_PID.md), which is under analysis. Until it is settled, this section describes the reference mechanism and not the procedure of DGEP. At issuance, the Rulebook does not adopt the checks that the Wallet Instance and the WSCD have not been revoked (RO_PID_31, RO_PID_33); see [PID Issuance](21-pid-issuance.md).

Revocation chaining in the EUDI Wallet ecosystem refers to a linkage of the status of the Wallet Instance Attestation (WIA) and the validity of the Wallet Trust Evidence (WTE) to the credentials bound to them. This mechanism ensures that PID credentials are revoked after a wallet revocation has been conducted, e.g. initiated either by the [user](#wallet-revocation-by-the-user) or the [MDVM](#wallet-revocation-by-the-mdvm). Revocation chaining is mandatory for the PID Providers (see CIR 2024/2977 Article 5 4. b), therefore Wallet Providers are required to offer revocation status information through issued WIAs. The following section describes the different stages of revocation chaining.

The following picture summarizes the process:
![](13-revocation-chaining.excalidraw.png)

During PID issuance, the WI requests a WIA from the Wallet Provider Backend (WPB) and a WTE from the Remote WSCA (RWSCA). The WPB maintains the status of the WIA representing the validity of this specific WI in its database, while the validity of the WTE is given until the Wallet Provider informs the PID Provider about its revocation. The PID Provider issues PID Batch Credentials each containing unique status information for revocation and stores a mapping of the WIA status and the WTE signing certificate to the issued PID Batch Credential statuses in its database. The PID Provider is required to regularly check the WIA status for all its issued PID Batch Credentials and Refresh Tokens. As the WTE currently does not contain status information, a revocation of the WTE signing certificate is communicated manually by the Wallet Provider.

If an individual Wallet Instance is revoked by the [user](#wallet-revocation-by-the-user) or due to security issues of the individual device or a vulnerability of the entire device class by the [MDVM](#wallet-revocation-by-the-mdvm), the WPB revokes all WIAs associated with that specific WI by updating and publishing the Token Status List. As soon as the PID Provider recognizes the revocation of a WIA that was used during issuance through the WPB's Token Status List, it has to revoke the associated PID Batch Credentials as well.

If the Wallet Secure Cryptographic Application (WSCA) is revoked by the [Wallet Provider](#wallet-revocation-by-the-wallet-provider) due to compromise or security vulnerability, the Wallet Provider revokes all WTEs associated with that WSCA by manually informing the PID Provider. While a Token Status List index of a WIA corresponds to a particular WI, the revocation of a WTE covers the entire WSCA. As soon as the PID Provider has received this information, it has to revoke the Refresh Tokens and PID Batch Credentials associated with the WTE signing certificate as well.

The revocation is "chained" from the Wallet Provider to the PID Provider. The Relying Party only verifies the revocation status of the PID credential and thus does not need to manage or understand the security status communicated by WIA and WTE. Once the PID has been revoked as part of this chaining process, the revocation is permanent and cannot be reversed. The revocation chaining mechanism operates entirely through trustworthy backend systems and is therefore effective even if the Wallet Instance is compromised or manipulated.

While the primary subject of the revocation chaining is the PID, the mechanism may be used by EAA Providers to get additional security guarantees for their issued EAA credentials. EAA Providers benefit from wallet revocation initiated by the [user](#wallet-revocation-by-the-user) and by the [MDVM](#wallet-revocation-by-the-mdvm) for device class vulnerabilities.

### Wallet Instance Self-locking

The Push Notification Service (PNS) sends a signal to the WI to self-lock and delete sensitive data. This mechanism is used for multiple purposes:

- it ensures that access to the Wallet Instance (app) is blocked and sensitive data is deleted. It is important to understand that this mechanism is not intended to block attackers with high attack potential, which is ensured by [revocation chaining](#revocation-chaining), however the mechanism is deemed sufficient for low assurance use cases
- it complements [revocation chaining](#revocation-chaining), which revokes credentials, but not the wallet app itself
- in case of revocation by the [MDVM](#wallet-revocation-by-the-mdvm), the user is notified about the revocation and may react depending on the reason of revocation, e.g. by installing app or OS updates

Push notifications are strictly opt-in, see the [PNS design decisions](../07-push-notification-service/01-push-notification-service.md#design-decisions) for the rationale. Users who decline the opt-in still learn of a revocation via the regular renewal of the *mdvm_token*, but lose the proactive, out-of-session signal. The self-lock is a best-effort feature for user experience and data hygiene, not a hard security control: the security of the revocation itself is established by [revocation chaining](#revocation-chaining) through trustworthy backend systems.

The revocation signal is delivered to the WI through the PNS's [Send Push Notification](../07-push-notification-service/01-push-notification-service.md#722-send-push-notification) operation, triggered by a push notification event that the MDVM's [Revoke Account](../06-mdvm/02-mdvm-flows.md#623-revoke-account) operation publishes to the [push notification queue](../08-message-queue/01-message-queue.md#82-push-notification-queue); see that operation for the delivery mechanism and priority configuration.

The push notification message itself contains only minimal data and acts as a signal for the WI to fetch and confirm actions from the backend by authenticated requests (pull). The WI confirms the revocation by attempting a renewal of its *mdvm_token* ([Android](../06-mdvm/02-mdvm-android.md#renewal-of-mdvm-token) or [iOS](../06-mdvm/02-mdvm-ios.md#renewal-of-mdvm-token)): the MDVM rejects the renewal for a revoked account with an explicit REVOKED error, which the WI treats as the confirmation to self-lock. The WI must only self-lock upon the explicit REVOKED error, never upon transient failures such as network errors.

#### Sequence Diagram

```plantuml
@startuml
'Ensure messages are not too wide
skinparam maxMessageSize 200
skinparam wrapWidth 500
'Align text on arrows to center
skinparam sequenceMessageAlign center
'padding between boxes
skinparam BoxPadding 100

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$details = blue
!$default = black

title
  Wallet Instance Self-locking

  <font color=$details>$details</font> sequence numbers for steps detailed in other diagrams
end title

autonumber "<b>(000)"

participant user as "User"
participant wi as "Wallet Instance / App (WI)"
participant mdvm as "Mobile Device\nVulnerability Management\n(MDVM)"
participant pns as "Push Notification Service (PNS)"
participant mpp as "Mobile Platform Provider (MPP)\nFirebase Cloud Messaging"

color($details)
pns -> mpp : trigger push notification (//mpp_registration_token//)
mpp -> wi : push notification (revocation signal)
color($default)

wi -> wi : set //wi_revocation_check_flag//

color($details)
wi <-> mdvm : renewal of //mdvm_token// is rejected with REVOKED error
color($default)

wi -> wi : self-lock the UI by setting //wi_self_lock_flag//, then clear //wi_revocation_check_flag//
wi -> wi : delete all local data except //wi_self_lock_flag//
wi -> user : show a revocation message to the user
wi -> wi : reset to initial state, finally clear //wi_self_lock_flag//

@enduml
```

#### Detailed Description

| No  | Description |
|-----|----|
| 001 - 002 | The MDVM's [Revoke Account](../06-mdvm/02-mdvm-flows.md#623-revoke-account) operation publishes a push notification event to the [push notification queue](../08-message-queue/01-message-queue.md#82-push-notification-queue), which triggers the PNS's [Send Push Notification](../07-push-notification-service/01-push-notification-service.md#722-send-push-notification) operation to deliver the push notification to the WI through the MPP; see that operation for the delivery mechanism and priority configuration. The push notification carries only a minimal revocation signal and no security-relevant payload, since authoritative actions are performed by the WI through the subsequent authenticated pull request in step 004. |
| 003 | The WI sets *wi_revocation_check_flag* before it attempts the renewal in step 004. The WI often cannot complete the renewal in the background: the operating system may not wake the app for the push notification or may terminate it early, the keys and local data required for the renewal may not be accessible while the device is locked (see [encryption at rest](11-wallet-activation.md#encryption-at-rest)), or the device may be offline. In these cases, *wi_revocation_check_flag* remains set and the WI completes the renewal at the next [subsequent start-up](11-wallet-activation.md#subsequent-start-up), blocking its use until the MDVM answered conclusively. For the same reason, the WI stores *wi_revocation_check_flag* unencrypted, as it could otherwise not set it while *wi_data_enc_symk* is not accessible. The flag contains no personal data, and manipulating it only affects the best-effort self-lock, not the revocation itself. |
| 004 | The WI attempts to renew its *mdvm_token* ([Android](../06-mdvm/02-mdvm-android.md#renewal-of-mdvm-token) or [iOS](../06-mdvm/02-mdvm-ios.md#renewal-of-mdvm-token)). The MDVM rejects the renewal with an explicit REVOKED error, as the revocation has been propagated to the MDVM through the revocation queue or originated there. The WI treats only this explicit error as the confirmation of the revocation; transient failures such as network errors must not trigger the self-lock, and if the renewal still succeeds within the propagation race window of a user-initiated revocation, the WI retries after a short delay. If the renewal still succeeds after the retry, the WI is not revoked and clears *wi_revocation_check_flag*. After the REVOKED error, the WI clears it in step 005. Users who did not opt in to push notifications reach this step through the regular *mdvm_token* renewal, at the latest on the first app launch after the current *mdvm_token* has expired, instead of steps 001 - 003. |
| 005 | The WI immediately self-locks the user interface to prevent any further user interaction with the wallet app and aborts any ongoing flows, such as credential issuance or presentation. The self-lock is enforced before any user-visible message and before deletion of local data, to ensure that no operation can be performed on the credentials between revocation detection and data deletion. The WI persists the self-lock by setting *wi_self_lock_flag* and only then clears *wi_revocation_check_flag*, so that the self-lock remains in place until the reset in step 008, even if the app is terminated in between, e.g. when the WI confirmed the revocation in the background. In this case, the WI continues with step 006 at the next [subsequent start-up](11-wallet-activation.md#subsequent-start-up). While *wi_self_lock_flag* is set, the WI sends no requests to the backends of the Wallet Provider, in particular it does not register again as a new Wallet Instance. The WI stores *wi_self_lock_flag* unencrypted, as it has to remain readable after the WI deleted the local data and key material in step 006, and as the WI checks it in the background before any request to the backends, while *wi_data_enc_symk* may not be accessible. |
| 006 | The WI deletes all locally stored sensitive data, including issued credentials, cached attestations, key material protected by the [platform authenticator](11-wallet-activation.md#platform-authenticator), and any persistent state associated with the wallet account, except *wi_self_lock_flag*. The data needed for the revocation message in step 007 is retained in memory and is not part of the persistent state being deleted. |
| 007 | The WI shows a revocation message to the user, informing them that the Wallet Instance has been revoked. Where available, the message includes context about the reason for revocation (e.g. user-initiated revocation, MDVM-triggered revocation due to an individual device compromise, or revocation due to a device class vulnerability), so that the user can take appropriate follow-up steps such as installing app or OS updates, if applicable. |
| 008 | After the user acknowledged the revocation message, the WI resets itself to the initial state, equivalent to the state after downloading the app. As the last step of the reset, the WI clears *wi_self_lock_flag*, which lifts the self-lock of step 005, and the WI is ready to start the initial start-up of the [wallet activation](11-wallet-activation.md#initial-start-up). Note that a new wallet activation may fail if the self-lock was caused by an MDVM-triggered revocation. |

## Revocation Propagation between Backends

A Wallet Instance is registered independently at all three backends (MDVM, WPB and RWSCA), each maintaining its own account record. When a Wallet Instance is revoked by the [user](#wallet-revocation-by-the-user) or by the [MDVM](#wallet-revocation-by-the-mdvm), the revocation is propagated to the other two backends, so that each backend can independently reject any further interaction with the revoked Wallet Instance.

The identifier shared across all backends is the *mdvm_wi_id*. The [MDVM](../06-mdvm/02-mdvm-flows.md) generates it as its account identifier during MDVM registration and embeds it in every *mdvm_token*. The [WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#421-create-account) and the [RWSCA](../05-remote-wsca/01-remote-wsca.md#521-create-account) take it from the verified *mdvm_token* when the Wallet Instance creates its account and store it next to their own account identifiers (*wpb_wi_id* and *rwsca_account_id*), the [PNS](../07-push-notification-service/01-push-notification-service.md#721-create-update-and-delete-account) uses it as its account identifier. It therefore serves as the join key for propagating revocations between backends.

For this purpose, the backends share the [revocation queue](../08-message-queue/01-message-queue.md#81-revocation-queue) hosted on the Message Queue (MQ). When a revocation is triggered, the initiating backend (WPB or MDVM) publishes one revocation event per affected Wallet Instance to the queue. All backends continuously fetch the revocation events from the queue. On consumption, each backend executes its dedicated Revoke Account operation ([WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#424-revoke-account), [MDVM](../06-mdvm/02-mdvm-flows.md#623-revoke-account) and [RWSCA](../05-remote-wsca/01-remote-wsca.md#524-revoke-account)): it looks up the affected account using the *mdvm_wi_id* and marks the corresponding internal state (*mdvm_wi_state*, *wpb_wi_state* or *rwsca_account_state*) as REVOKED, thereby blocking the account. Each backend then rejects further user authentication for the revoked account. The identification of Wallet Instances through the *mdvm_wi_id*, the delivery guarantees of the queue and the idempotent processing of revocation events are described in the [Message Queue chapter](../08-message-queue/01-message-queue.md).