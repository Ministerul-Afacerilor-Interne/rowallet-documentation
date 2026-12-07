# 3.2.3 PID Deletion

This flow describes the PID deletion process. The WI enables the user to delete the Romanian PID at any time (RO_PID_46 of the [RO PID Rulebook][ro-pid]).

## Design Decision

The PID deletion is triggered either because the user specifically wants to delete its PID or all of the WI's data, or because the user blocked or forgot its RWSCA-PIN. The user also deletes the PID before enrolling for a new one, as a Wallet Instance holds at most one Romanian PID (RO_PID_01), e.g. to obtain a PID carrying a value that has changed in RNEP since the PID was issued (RO_PID_43). In all cases, the UI shall clearly communicate the consequences:

- the PID credentials are deleted, used and unused
- the user has to set up a new RWSCA-PIN
- the user has to enrol again with their CEI through a new [PID issuance](21-pid-issuance.md) before any identification using the PID

The WI first deletes its Remote WSCA account using [Delete Account operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account), which securely destroys the private keys bound to the technical PIDs and the refresh token, and then deletes all local data associated to the PID in the WI.

The deletion is local to the Wallet Instance and its Remote WSCA account:

- the WI does not notify the PID Provider (DGEP) that the user has deleted the PID (RO_PID_46)
- the deletion does not revoke the logical PID; DGEP is not told, no status list changes, and the logical PID remains valid for the remainder of its administrative validity period
- the WI ceases replenishment for the deleted PID and does not request a further batch for it, unless the user asks for the PID again through a new PID issuance

## Data Flow

This section describes the data flow of the PID deletion in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter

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

'Macro for colored [TLS] block
!function tls()
!return "<color #118888>[TLS]</color>"
!endfunction

actor u as "User"
participant rwsca as "Remote WSCA (RWSCA)"
participant wi as "Wallet Instance / App (WI)"

autonumber "<b>(000)"

title PID deletion

u --> wi : request to delete PID

'Delete RWSCA account first
u <--> wi : user consent
wi -> rwsca : tls() request Remote WSCA Delete Account operation for //rwsca_account_id//
rwsca -> rwsca : delete //rwsca_account_id// and associated data
rwsca -> wi : tls() respond Delete Account operation <ok>

'Delete local keys and artifacts
wi -> wi : delete //pp_refresh_token//, //pp_pid_credential[]//, //rwsca_account_id//, //wi_rwsca_pin_salt//, //rwsca_bound_wrapped_key[]//

@enduml
```

### Detailed Description

| No  | Description |
|-----|----|
| 001 | The user clicks/triggers to delete its PID. The UI should communicate the user the impact and consequences of this operation. |
| 002 | The user consents to delete the PID. |
| 003 - 005 | The WI requests the Remote WSCA [Delete Account operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) authenticating only with the possession factor that was established during [Create Account operation](../05-remote-wsca/01-remote-wsca.md#521-create-account). The Remote WSCA deletes all data related to the account *rwsca_account_id* from its [RWSCA Account Database](../05-remote-wsca/01-remote-wsca.md#54-rwsca-account-database), including the two-factor authentication public keys and the RWSCA-PIN retry counter. The Remote WSCA responds and acknowledges the deletion of the account. |
| 006 | The WI deletes all data related to the PID and the RWSCA account; no request is sent to the PID Provider. This includes:<ul><li>*rwsca_account_id* and the *wi_rwsca_pin_salt*</li><li>refresh token *pp_refresh_token* and the related *rwsca_bound_wrapped_key* for DPoP</li><li>all the remaining PID Batch credentials *pp_pid_credential*s and the related *rwsca_bound_wrapped_key* for device binding keys</li></ul>Note that *wi_mdvm_auth_prvk* is the possession factor for the RWSCA, but is not deleted, as its lifecycle is determined by the MDVM service. |

[ro-pid]: https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid/blob/master/RO_PID.md
