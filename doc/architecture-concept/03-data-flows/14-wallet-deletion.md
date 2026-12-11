# 3.1.4 Wallet Deletion
<!-- RO modification: key deletion on uninstall distinguished for Android and iOS; the advice to discard the revocation code no longer refers to the PDF file and password manager; colour macro `$DEWallet` renamed to `$default`. -->

This flow describes the deletion of the Wallet Instance, which consists of two independent parts: the user deletes the Wallet Instance app from the device and the accounts at the backends are deleted according to the data retention policy.

## Design Decisions

The Wallet Deletion is performed by the user deleting (uninstalling) the Wallet Instance app. The mobile operating system deletes the app storage. The keys of the app in the local Hardware Key Store (HKS) include the possession factor *wi_mdvm_auth_prvk*, the holder binding keys *wi_eaa_device_prvk* and the encryption at rest key *wi_data_enc_symk*. On Android, the operating system deletes them together with the app. On iOS, the Keychain entries survive the uninstall, so the WI deletes them on its first start-up after a reinstall. As all sensitive data of the WI is encrypted with *wi_data_enc_symk* (see [encryption at rest](11-wallet-activation.md#encryption-at-rest)), any residual data, e.g. in a backup, cannot be decrypted without the app. The WI offers no separate deletion flow in the app.

The user is additionally advised to discard the [revocation code](13-wallet-revocation.md#revocation-code) *wpb_wi_revocation_code*, i.e. to delete it wherever the user stored it, e.g. the message, note or password manager entry it was shared to, as it is no longer needed once the wallet is deleted.

As the uninstall of the app is not reported to the app by the operating system, the WI cannot request the deletion of its accounts at the point in time when the user deletes the wallet. Instead, the account records at the backends are subject to a data retention policy and are deleted once the Wallet Instance has been inactive for the retention period, see [backend deletion](#backend-deletion).

The Wallet Deletion has to be distinguished from the [Wallet Revocation](13-wallet-revocation.md):

- the revocation is an out-of-band mechanism for the case that the user has lost the access to its device. It blocks the accounts at the backends and the credentials are revoked at the PID/EAA Providers through [revocation chaining](13-wallet-revocation.md#revocation-chaining).
- the deletion removes the Wallet Instance and all of its local data from the device. The PID/EAA Providers do not learn about the deletion and no [revocation chaining](13-wallet-revocation.md#revocation-chaining) is triggered, so the credentials are not revoked. This is not a security problem, as the deletion of the app deletes the *rwsca_bound_wrapped_key*s and leaves no app that can use the device binding keys in the local HKS, so that no remaining copy of a credential could be presented anymore.

## Backend Deletion

The Wallet Instance holds an account at each of the four backends (MDVM, WPB, RWSCA and PNS), which are deleted based on the last activity of the Wallet Instance. The MDVM stores a last-seen timestamp for each account in its [MDVM account database](../06-mdvm/02-mdvm-flows.md#mdvm-account-database), which is updated on every successful MDVM operation of the WI. To keep the last-seen timestamp up-to-date, the WI renews its *mdvm_token* on [app start-up](11-wallet-activation.md#subsequent-start-up), if the last successful renewal is older than one month (without this renewal, the timestamp would only reflect the last use of a backend operation, e.g. an PID/EAA issuance or PID presentation, but EAA presentations do not require backend interaction). The **retention period is 2 years** without any contact of the Wallet Instance. This accounts for un-used and revoked Wallet Instances alike.

The MDVM regularly scans its account database for accounts that exceeded the retention period and publishes a purge event for each of them to the [purge queue](../08-message-queue/01-message-queue.md#83-purge-queue). All four backends consume these events and execute their respective Purge Account operations ([WPB](../04-wallet-provider-backend/01-wallet-provider-backend.md#423-purge-account), [RWSCA](../05-remote-wsca/01-remote-wsca.md#525-purge-account), [MDVM](../06-mdvm/02-mdvm-flows.md#624-purge-account) and [PNS](../07-push-notification-service/01-push-notification-service.md#723-purge-account)), analogous to the [revocation propagation between backends](13-wallet-revocation.md#revocation-propagation-between-backends).

## Data Flow

This section describes the data flow of the deletion of the backend accounts in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter

### Sequence Diagram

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
  Backend Deletion
end title

autonumber "<b>(000)"

participant mdvm as "Mobile Device Vulnerability Management (MDVM)"
participant db as "MDVM account database"
queue mq as "Message Queue (MQ)"

mdvm <-> db : scan for accounts that exceeded the retention period
mdvm -> mq : publish purge events containing the //mdvm_wi_id// of the affected Wallet Instances

@enduml
```

### Detailed Description

| No  | Description |
|-----|-------------|
| 001 | The MDVM regularly scans the [MDVM account database](../06-mdvm/02-mdvm-flows.md#mdvm-account-database) for accounts whose last-seen timestamp, or whose timestamp of the revocation event for accounts with a REVOKED *mdvm_wi_state*, is older than the retention period of 24 months, see [backend deletion](#backend-deletion). |
| 002 | The MDVM publishes one purge event per affected Wallet Instance to the [purge queue](../08-message-queue/01-message-queue.md#83-purge-queue). Each event contains the *mdvm_wi_id*, which identifies the Wallet Instance across all backends, see [message queue](../08-message-queue/01-message-queue.md) for details on the identification of Wallet Instances between the backends.                   |
