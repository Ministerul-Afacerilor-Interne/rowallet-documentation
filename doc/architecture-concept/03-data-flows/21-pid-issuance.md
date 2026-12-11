# 3.2.1 PID Issuance

This section describes the issuance of the Romanian PID by the PID Provider, the Ministry of Internal Affairs — General Directorate for Persons' Records (DGEP, *Direcția Generală pentru Evidența Persoanelor*), based on [OpenID for Verifiable Credential Issuance (OpenID4VCI) 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) as issuance protocol, as required by the [RO PID Rulebook][ro-pid] (RO_PID_31 and RO_PID_33), profiled by [ETSI TS 119 472-3](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947203/).

The process implements the following protocol variants:

- wallet-initiated,
- same-device flow,
- [Wallet Instance Attestation](#wallet-instance-attestation) based on [Attestation-based Client Authentication](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-attestation-based-client-auth-07) (`attest_jwt_client_auth`) as the only method to authenticate the Wallet Instance
- authorization code flow with pushed authorization requests, which the PID Provider requires, and PKCE with the `S256` code challenge method only
- remote enrolment of the User with their Romanian electronic identity card (CEI, *Cartea electronică de identitate*), verified by the eID Server of the Ministry of Internal Affairs (MoIA) in the course of the authorization request, meeting the requirements for level of assurance high of [CIR 2015/1502](https://eur-lex.europa.eu/eli/reg_impl/2015/1502/oj)
- sender-constrained access and refresh tokens (DPoP) with nonces supplied by the PID Provider
- immediate issuance,
- batch issuance in each credential format under the same authorization, and refresh tokens to meet Verifier-Verifier unlinkability
- cryptographic holder binding with keys managed by the Remote WSCA (RWSCA) attested with the [Wallet Trust Evidence](../05-remote-wsca/01-remote-wsca.md#56-wallet-trust-evidence) (Key Attestation, `iso_18045_high`) for PID credentials and refresh tokens
- [ISO/IEC 18013-5](https://www.iso.org/standard/69084.html) (doctype `eu.europa.ec.eudi.pid.1` with the namespaces `eu.europa.ec.eudi.pid.1` and `eu.europa.ec.eudi.pid.ro.1`) and [SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/11/) (`vct` `urn:eudi:pid:ro:1`) as Credential formats

## The Romanian PID

The following rules of the [RO PID Rulebook][ro-pid] shape the issuance flow:

- **PID Provider**: DGEP is the sole PID Provider of the Romanian PID (RO_PID_01). In this chapter, the PID Provider (PP) is DGEP.
- **Eligibility**: the Rulebook governs the issuance of PIDs to Romanian citizens holding a CEI, who enrol remotely as described in this chapter. A User who does not hold a CEI cannot enrol remotely. Extending the availability of the RO Wallet to Romanian citizens holding other identity documents, and to foreign residents in Romania, is being assessed and considered for a subsequent development phase during 2027 (see the [RO Wallet Blueprint](https://ministerul-afacerilor-interne.github.io/rowallet-blueprint/content/ecosystem-vision-and-fundamentals/governance-and-operation-model/#empowering-citizens-and-residents-real-choices-for-self-determination-with-safeguards-in-the-digital-realm)); for a User holding a national identity card without a chip, the Rulebook foresees enrolment in person.
- **One PID per Wallet Unit**: a Wallet Unit holds at most one Romanian PID and does not request a new one while it holds one (RO_PID_01). A User who wants a new PID first [deletes](23-pid-deletion.md) the one they hold.
- **Source of the data**: the National Register of Persons (RNEP, *Registrul Național de Evidență a Persoanelor*) is the authoritative source of every PID attribute (RO_PID_04). The CEI is used for enrolment only and is not a source of attribute values. The attribute values are established against RNEP when the PID is issued; a later change recorded in RNEP does not alter the PID and does not revoke it (RO_PID_43).
- **Logical and technical PIDs**: an enrolment creates a *logical PID* with an administrative validity period of four years, ending on the day before the fourth anniversary of its issuance (RO_PID_13). The Wallet Instance holds it as batches of *technical PIDs* (*pp_pid_credential*), each valid for at most two months and ending before the next date on which an age assertion of the User would change value (RO_PID_38). Each technical PID is used only once (RO_PID_39). Batches are replenished with the refresh token without a new enrolment for as long as the logical PID is valid (RO_PID_42); when its administrative validity period ends, the User enrols again.
- **Revocation**: each technical PID carries a reference to a status list. The revocation of the Romanian PID is still under analysis in the Rulebook (Chapter 7) and is not described here.

## Data Flow

This section describes the data flow of the PID issuance in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter

### Sequence Diagram

The sequence diagram contains two flows marked as alternatives when they diverge:

1) The initial issuance of a refresh token and PID credentials, where the user enrols with their CEI. The yellow section describes steps that are only relevant for this flow.
2) The re-issuance of the PID credentials, where the authentication uses the refresh token. The blue section describes steps that are only relevant for this flow.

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

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$eID = green
!$details = blue
!$ROWallet = black

title
  PID Issuance

  <font color=$eID>$eID</font> sequence numbers for the CEI verification, which is described in appendix A.1 eID Flow
  <font color=$details>$details</font> sequence numbers for steps detailed in other diagrams
  solid line arrows represent technical functionality, dotted line arrows represent non-technical/user functionality
end title

actor u as "User"
participant wpb as "Wallet Provider Backend (WPB)"
participant wscd as "Remote WSCA (RWSCA)"
participant wi as "Wallet Instance / App (WI)"
participant pp as "PID Provider (PP)"
participant es as "eID Server"

autonumber "<b>(000)"

u --> wi : open wallet
u <--> wi : user authentication

alt #lightyellow Initial issuance
  u <--> wi : request issuance of PID, confirm the identification with the CEI, enter the CAN and the CEI authentication PIN

  wi <-> pp : tls() fetch and verify signed PID Issuer metadata //pp_meta_data//

  'WIA
  color($details)
  wi <-> wpb: tls() authenticate towards Wallet Provider Backend and receive fresh wallet attestation //wpb_wia//
  color($ROWallet)
  wi -> pp : tls() HTTP POST <challenge endpoint> request for client attestation challenge
  pp -> pp : generate random //pp_wia_pop_challenge//
  pp -> wi : tls() HTTP 200 <//pp_wia_pop_challenge//>
  wi -> wi : generate wallet attestation PoP //wi_wia_pop// using audience and //pp_wia_pop_challenge//

  'Auth Req
  wi -> wi : generate //wi_pkce_code_verifier// and //wi_pkce_code_challenge//
  wi -> pp : tls() HTTP POST <Pushed Authorization Request(//wpb_client_id//, //wpb_redirect_uri//, //wi_pkce_code_challenge//, //wpb_wia//, //wi_wia_pop//)>
  pp -> pp : verify //wpb_wia// and //wi_wia_pop// against the trust anchor configured for the Wallet Solution, validate //wpb_client_id//, create issuance session, generate //pp_par_request_uri//
  pp -> wi : tls() HTTP 201 //pp_par_request_uri//
  wi -> pp : tls() HTTP GET <Authorization Request(//pp_par_request_uri//)>

  'CEI verification
  pp -> wi : tls() HTTP 303 starting the CEI verification (//pp_finish_authorization_uri//)
  color($eID)
  u --> wi : user taps the CEI against the back of the device
  wi <-> es : tls() CEI verification (see appendix A.1 eID Flow)
  color($ROWallet)
  wi -> pp : tls() HTTP GET <//pp_finish_authorization_uri//>
  pp -> pp : if and only if the CEI verification bound to the issuance session succeeded: hold //pp_pid_data// established against RNEP with the issuance session, generate //pp_authorization_code// and //pp_dpop_nonce//
  pp -> wi : tls() HTTP 302 <Authorization Response(//pp_authorization_code//)>, DPoP-Nonce: //pp_dpop_nonce//

  color($details)
  wi <-> wscd : tls() Remote WSCA registration (if the WI has no account at the Remote WSCA yet)
  color($ROWallet)

  u <--> wi : ask user for consent to issue PID, user enters //user_rwsca_pin//
  color($details)
  wi -> wscd : tls() request Remote WSCA Initialize PIN and Start Session operation/ Start PIN session (//user_rwsca_pin//)
  wscd -> wscd : verify two factor authentication, optionally set the Remote WSCA PIN
  wscd -> wi : tls() respond with //rwsca_pin_session_token//

  wi -> wscd : tls() request Remote WSCA Create Key operation for refresh token
  wscd -> wscd : create (//rwscd_rt_pubk//, //rwscd_rt_prvk//) and related Wallet Trust Evidence //rwsca_wte// using //pp_dpop_nonce// and signed by //rwscd_wte_auth_prvk//
  wscd -> wi : tls() respond Create Key operation <//rwscd_rt_pubk//, //rwsca_bound_wrapped_key//, //rwsca_wte//>
  color($ROWallet)

  wi -> wi : prepare DPoP proof //wi_rt_dpop// for //rwscd_rt_prvk//, //pp_dpop_nonce// and //rwsca_wte//
  color($details)
  wi -> wscd : tls() request Remote WSCA Sign operation (hashed payload of //wi_rt_dpop//, //rwsca_bound_wrapped_key//)
  wscd -> wscd : sign (hashed payload of //wi_rt_dpop//, //rwscd_rt_prvk//)
  wscd -> wi : tls() respond Sign operation (signature of //wi_rt_dpop//)
  color($ROWallet)
  wi -> wi : assemble //wi_rt_dpop// from payload and signature

  'Token Req
  wi -> pp : tls() HTTP POST <Token Request(//pp_authorization_code//, //wi_pkce_code_verifier//, //wi_rt_dpop// with //rwsca_wte//)>
  pp -> pp : validate authorization code\nverify PKCE challenge\nverify //wi_rt_dpop// and //rwsca_wte//\ncreate //pp_seed_credential// from //pp_pid_data//\ngenerate //pp_access_token// and //pp_refresh_token// bound to //rwscd_rt_pubk// and a new //pp_dpop_nonce//
  pp -> wi : tls() HTTP 200 <Token Response(//pp_access_token//, //pp_refresh_token//, authorization_expires_in)>, DPoP-Nonce: //pp_dpop_nonce//

else #lightblue Re-issuance

  wi -> wi : re-issuance is triggered automatically by the wallet instance, reusing the //rwsca_pin_session_token// of the PID presentation in progress

  'WIA
  color($details)
  wi <-> wpb: tls() authenticate towards Wallet Provider Backend and receive fresh wallet attestation //wpb_wia//
  color($ROWallet)
  wi -> wi : generate wallet attestation PoP //wi_wia_pop// and prepare DPoP proof //wi_rt_dpop// without nonce
  color($details)
  wi <-> wscd : tls() Remote WSCA Sign operation for //wi_rt_dpop// with //rwscd_rt_prvk//
  color($ROWallet)
  wi -> pp : tls() HTTP POST <Token Request(//pp_refresh_token//, //wi_rt_dpop//, //wpb_wia//, //wi_wia_pop//)>
  pp -> wi : tls() HTTP 400 <Token Error Response(use_dpop_nonce)>, DPoP-Nonce: //pp_dpop_nonce//, OAuth-Client-Attestation-Challenge: //pp_wia_pop_challenge//
  wi -> wi : generate wallet attestation PoP //wi_wia_pop// using //pp_wia_pop_challenge// and prepare DPoP proof //wi_rt_dpop// using //pp_dpop_nonce//
  color($details)
  wi <-> wscd : tls() Remote WSCA Sign operation for //wi_rt_dpop// with //rwscd_rt_prvk//
  color($ROWallet)

  'Token Req
  wi -> pp : tls() HTTP POST <Token Request(//pp_refresh_token//, //wi_rt_dpop//, //wpb_wia//, //wi_wia_pop//)>
  pp -> pp : validate refresh token and its binding to //rwscd_rt_pubk//, verify wallet attestation //wpb_wia// and //wi_wia_pop//, verify that the logical PID has not been revoked, generate //pp_access_token// bound to //rwscd_rt_pubk// and a new //pp_dpop_nonce//
  pp -> wi : tls() HTTP 200 <Token Response(//pp_access_token//)>, DPoP-Nonce: //pp_dpop_nonce//

end

loop for each credential format: ISO/IEC 18013-5 (mdoc), then SD-JWT VC

  'Nonce Req
  wi -> pp : tls() HTTP POST <Nonce Request()>
  pp -> pp : create random //pp_c_nonce//
  pp -> wi : tls() HTTP 200 <Nonce Response(//pp_c_nonce//)>

  'Device keys
  color($details)
  wi -> wscd : tls() request Remote WSCA Create Key operation for device binding key pairs
  wscd -> wscd : create (//rwscd_pid_device_pubk[]//, //rwscd_pid_device_prvk[]//) and related Wallet Trust Evidence //rwsca_wte// using //pp_c_nonce// and signed by //rwscd_wte_auth_prvk//
  wscd -> wi : tls() respond Create Key operation <//rwscd_pid_device_pubk[]//, //rwsca_bound_wrapped_key[]//, //rwsca_wte//>
  color($ROWallet)

  'DPoP
  wi -> wi : prepare access token DPoP proof //wi_rt_dpop// for //rwscd_rt_prvk// and //pp_dpop_nonce//
  color($details)
  wi <-> wscd : tls() Remote WSCA Sign operation for //wi_rt_dpop// with //rwscd_rt_prvk//
  color($ROWallet)

  'Credential Req
  wi -> pp : tls() HTTP POST <Credential Request(//pp_access_token//, //wi_rt_dpop//, //rwsca_wte//)>
  pp -> pp : validate access token and //wi_rt_dpop//, verify Wallet Trust Evidence //rwsca_wte// against the trust anchor configured for the Wallet Solution
  pp -> pp : create batch of technical PIDs //pp_pid_credential[]// in the requested format with //pp_pid_data//, bound to //rwscd_pid_device_pubk[]//, each with its own status list reference, and signed with //pp_pid_auth_prvk//
  pp -> wi : tls() HTTP 200 <Credential Response(//pp_pid_credential[]//)>

end

wi -> wi : verify and store //pp_pid_credential[]//, //pp_refresh_token// and associated //rwsca_bound_wrapped_key//s

@enduml
```

### Detailed Description

| No  | Description |
|-----|----|
| 001 | The user opens/launches the Wallet Instance (App). |
| 002 | The wallet instance checks whether a platform authenticator is set up for the mobile device to protect it from unauthorized use. If no platform authenticator is set up, the user is asked to first set up a platform authenticator for the mobile device. |
| 003 | **Steps 003-036 only occur in the initial issuance.** <br/> The User explicitly requests a new PID, either because this is the very first PID issuance after installation of the WI, or because the administrative validity period of the previous logical PID has ended and the refresh token (*pp_refresh_token*) can no longer be used, so that the user is required to enrol again with their CEI. A WI that holds a Romanian PID does not offer this step; the user first has to [delete](23-pid-deletion.md) the PID it holds (RO_PID_01). <br/> Before the PAR, the WI asks the user to confirm the identification with their CEI and to enter the CAN and the CEI authentication PIN, as described in [A.1 eID Flow](../appendix/eidFlow.md#usage-within-the-wallet-app), because the identification that starts in step 015 is short-lived. |
| 004 | The Wallet Instance fetches OpenID4VCI Credential Issuer and Authorization Server metadata from the PID Provider to obtain relevant configuration parameters needed for the issuance. The WI and PP are always communicating via TLS and start a TLS session here. Before requesting a PID, the WI verifies that it is DGEP that is issuing (RO_PID_34): it requests the [signed metadata](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-issuer-metadata-p) (HTTP `Accept: application/jwt`) provided by the PID Provider and signed with *pp_access_cert_prvk*. The WI verifies the signed metadata with *pp_access_cert_pubk* contained in the *pp_access_cert* (encoded as `x5c` JOSE header, following [ETSI TS 119 411-8](https://www.etsi.org/deliver/etsi_ts/119400_119499/11941108/)), verifies that the certificate is valid, verifies the Certificate Revocation List (CRL) and verifies the certificate chain against the trust anchors of the Access Certificate Authorities in an Access Certificate Authority List of Trusted Entities. If this does not confirm that the PP is a PID Provider, the WI aborts the issuance. The Rulebook places no requirement on a registration certificate in the issuance of the PID; DGEP identifies itself to the WI by its access certificate. From the metadata, the WI takes: <ul><li>the `display` information of the PID Provider, with at least the locales `ro` and `en`</li><li>the batch size the PP issues in `batch_credential_issuance.batch_size`, which limits the number of device binding keys in a single Credential Request</li><li>that key attestations are required, by evaluating the `key_attestations_required` parameter within the `proof_types_supported` parameter, which contains an object with the value `iso_18045_high`</li></ul> |
| 005 | The WI fetches a fresh Wallet Instance Attestation ad-hoc from its Wallet Provider Backend as described in the [Create WIA](../04-wallet-provider-backend/01-wallet-provider-backend.md#422-create-wia) operation. A dedicated WIA is requested for each issuance. |
| 006 - 008 | The Wallet Instance requests a challenge from the PID Provider (PP) for the generation of the Wallet Instance Attestation PoP. The challenge guarantees freshness of the presentation to the PP. The process is described in detail in the [challenge retrieval](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-attestation-based-client-auth-06#name-challenge-retrieval) section of Attestation-Based Client Authentication. |
| 009 | The WI generates a proof of possession *wi_wia_pop* for the Wallet Instance Attestation *wpb_wia*, as detailed in the section [Wallet Instance Attestation](#wallet-instance-attestation) below. |
| 010 | The WI generates a PKCE Verifier *wi_pkce_code_verifier* as a random string and a matching PKCE Challenge *wi_pkce_code_challenge* as the SHA-256 hash of the *wi_pkce_code_verifier* (code challenge method `S256`, the only method the PP accepts). [Proof Key for Code Exchange (PKCE)](https://www.rfc-editor.org/rfc/rfc7636) ensures the binding between the Authorization Request and the Token Request. |
| 011 | The WI sends a [Pushed Authorization Request (PAR)](https://datatracker.ietf.org/doc/html/rfc9126), which the PP requires, to start the OpenID4VCI issuance flow, it contains: <ul><li>the OAuth Client identifier *wpb_client_id* as an identifier for the Wallet Solution (pre-configured by the Wallet app)</li><li>the redirect URI *wpb_redirect_uri*</li><li>the Wallet Attestation *wpb_wia* and its corresponding Proof of Possession *wi_wia_pop*</li><li>the PKCE Challenge *wi_pkce_code_challenge*</li></ul>The *wpb_client_id* should match to the subject of *wpb_wia*. The WI handles the redirects of the PP itself and does not hand them to the user agent (browser); the Authorization Response in step 020 is a redirect to *wpb_redirect_uri* that the WI reads directly. |
| 012 | The PP verifies the Wallet Instance Attestation (*wpb_wia*) and its Proof-of-Possession (*wi_wia_pop*) under `attest_jwt_client_auth`, validating the signing certificate in the `x5c` header against the trust anchor that the PP has configured for the Wallet Solution, and refuses the request if no trust anchor is configured or the verification fails (RO_PID_31, RO_PID_33). The PP thereby verifies that the WI belongs to a Wallet Solution it accepts; Romania publishes the list of accepted Wallet Solutions. PP generates an issuance session to store the *wi_pkce_code_challenge* and generates a *pp_par_request_uri* that refers to the issuance session. |
| 013 | The PP responds with the *pp_par_request_uri*.|
| 014 | The WI sends an Authorization Request by calling *pp_par_request_uri*. |
| 015 | The PP responds with an HTTP 303 that hands the flow over to the CEI verification. It conveys to the WI the *pp_finish_authorization_uri*, which points to the PP and the issuance session and which the WI calls once the CEI verification has ended. |
| 016 | The user taps their CEI against the back of the device on which the WI is installed. The consent, the CAN and the CEI authentication PIN were already collected in step 003. |
| 017 | The eID Server verifies the CEI, in the course of the authorization request that the WI began in step 011. The verification of the CEI is bound to the issuance session and to the Wallet Instance that receives the PID (RO_PID_31). The CEI verification is described in [A.1 eID Flow](../appendix/eidFlow.md). |
| 018 | After the CEI verification has ended, the WI calls the *pp_finish_authorization_uri*. |
| 019 | The PP checks the outcome of the CEI verification bound to this issuance session. If and only if the verification succeeded, the PP completes the authorization: it holds the PID attribute values *pp_pid_data* with the issuance session, established against RNEP (RO_PID_04, RO_PID_43), and generates the authorization code *pp_authorization_code* and a DPoP nonce *pp_dpop_nonce*. The PP does not issue a PID on the basis of a self-asserted identity, or of a document that is expired or reported lost or stolen. |
| 020 | The PP returns the [Authorization Response](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-successful-authorization-re) as an HTTP 302 redirect to *wpb_redirect_uri*, which contains the authorization code (*pp_authorization_code*), `iss` and `state`. The response carries *pp_dpop_nonce* in the `DPoP-Nonce` HTTP header, so that the WI can include it in the DPoP proof of the Token Request in step 034 without a further round trip. If the verification failed, the redirect carries an OAuth error instead of the authorization code. This Authorization Response in the context of OpenID4VCI is not to be confused with the OpenID4VP Authorization Response. |
| 021 | If the WI does not have an account at the Remote WSCA yet, i.e. in the very first PID issuance after installation of the WI, the WI registers at the RWSCA using the public key and the token received from the MDVM, establishing a persistent account with the RWSCA. The WI does not register at the RWSCA during the [wallet activation](11-wallet-activation.md), as the RWSCA is only required for the PID. See [Create Account operation](../05-remote-wsca/01-remote-wsca.md#521-create-account) for details. |
| 022 | The WI presents a consent screen to the user, displaying the identity of the PID Provider and the PID to be issued: <ul><li>information about the PID Provider from the `display` of the *pp_meta_data*, in the language of the user (`ro` or `en`), and from the verified *pp_access_cert*</li><li>information on the PID credential from the *pp_meta_data* (`credential_configurations_supported.credential_metadata.display`)<ul><li>the PID name (`name`)</li><li>optional display information (`logo`, `background_color`, `background_image`)</li></ul></li></ul> Based on this information, the user gives the final consent to receive and store the offered PID and enters/sets-up it's RWSCA-PIN (*user_rwsca_pin*). This single user authentication covers the whole first-time batch issuance in both formats, regardless of the size of the batch (RO_PID_39). |
| 023 - 025 | The WI checks if it has already set-up the [RWSCA-PIN](../05-remote-wsca/01-remote-wsca.md#55-rwsca-pin) for its account at the Remote WSCA:<ul><li>If the RWSCA-PIN has not been set yet, the WI prompts the user to set its RWSCA-PIN (*user_rwsca_pin*) to authorize operations with the Remote WSCA required for the issuance process. The WI uses the *user_rwsca_pin* to perform the [Initialize PIN and Start Session](../05-remote-wsca/01-remote-wsca.md#522-initialize-pin-and-start-pin-session) and receives a [PIN session token](../05-remote-wsca/01-remote-wsca.md#pin-session-token) (*rwsca_pin_session_token*)</li><li>If the RWSCA-PIN was already set up, the WI prompts the user to enter its RWSCA-PIN (*user_rwsca_pin*) and performs the [Start PIN session](../05-remote-wsca/01-remote-wsca.md#522-initialize-pin-and-start-pin-session) to receive a [PIN session token](../05-remote-wsca/01-remote-wsca.md#pin-session-token) (*rwsca_pin_session_token*)</li></ul>The WI uses the *rwsca_pin_session_token* for RWSCA operations that require user authentication, such as [Sign Data](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) in the following steps for the DPoP key. |
| 026 - 028 | The WI requests the Remote WSCA [Create Key operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) authenticating with the possession factor that was established during the [Remote WSCA registration](../05-remote-wsca/01-remote-wsca.md#521-create-account) in step 021 or in a previous initial issuance. The RWSCA supported by RWSCD generates the key pair (*rwscd_rt_prvk*, *rwscd_rt_pubk*) and a Wallet Trust Evidence (*rwsca_wte*) attesting exactly this one key and responds to the WI with the public key *rwscd_rt_pubk* and the corresponding *rwsca_wte*. The key to secure refresh tokens is created within the RWSCA/RWSCD instead of the WI, as the refresh token is authorizing issuance of the PID credentials and therefore requires high assurances that may not be met by WI. The Wallet Trust Evidence is ensuring that the key originates from the RWSCD and meets requirements to a certain attack potential resistance. The RWSCA uses *rwscd_wte_auth_prvk* to sign the WTE and issues the WTE on behalf of the Wallet Provider. The PID Provider verifies the authenticity of the WTE against the trust anchor it has configured for the Wallet Solution. |
| 029 | The WI prepares the [payload of the DPoP proof](https://datatracker.ietf.org/doc/html/rfc9449#name-dpop-proof-jwts) used for securely binding of the refresh token and the access token to the RWSCA (*wi_rt_dpop*). The DPoP Proof contains:<ul><li>the JOSE header `typ` containing the `dpop+jwt`</li><li>the JOSE header `alg` containing the [algorithm](../02-architecture/03-cryptography.md#232-cryptographic-key-algorithms-and-lifecycle) of *rwscd_rt_pubk*</li><li>the JOSE header `jwk` containing the JWK encoding of *rwscd_rt_pubk*</li><li>the payload claim `jti` containing a string of at least 96bits randomness</li><li>the payload claim `htm` containing the HTTP METHOD `POST`</li><li>the payload claim `htu` containing the target URI of the Authorization Server endpoint</li><li>the payload claim `iat` containing the current timestamp</li><li>the payload claim `nonce` containing *pp_dpop_nonce* received in step 020</li><li>the payload claim `key_attestation` containing the *rwsca_wte*</li></ul>. The WI prepares the hash of the DPoP Proof to generate an ECDSA signature.    |
| 030 - 032 | The WI requests the Remote WSCA [Sign operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) authenticating with two factor authentication (*wi_mdvm_auth_prvk* and *rwsca_pin_session_token*) to sign the hashed payload for *wi_rt_dpop* with *rwscd_rt_prvk* using ECDSA. The authentication of the WI ensures that only the associated account *rwsca_account_id* has access to the private key *rwscd_rt_prvk*. The RWSCA with support of the RWSCD then signs the hash ( without knowing the payload) of *wi_rt_dpop* using *rwscd_rt_prvk* and responds the signature to the WI. |
| 033 | The WI assembles *wi_rt_dpop* from the payload generated by WI and the signature provided by the RWSCA. |
| 034 | The WI sends a [Token Request](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-token-request) to exchange the authorization code for an access/refresh token, it contains: <ul><li>the authorization code (*pp_authorization_code*) binding it to the issuance session</li><li>the PKCE Code Verifier (*wi_pkce_code_verifier*) to proof that the Token Request and the Pushed Authorization Request originate from the same client</li><li>the DPoP Proof header (*wi_rt_dpop*) including the WTE (*rwsca_wte*) to provide a secure key for access/refresh token binding</li></ul> The Wallet Instance Attestation is not presented again in this request; the WI was authenticated with it in the Pushed Authorization Request (step 011), to which the authorization code and the PKCE Code Verifier are bound. |
| 035 | The PP validates the authorization code (*pp_authorization_code*), which is short-lived and single-use, and fetches the associated *pp_pid_data*. It further validates that the PKCE Code Verifier provided in the Token Request matches with the Code Challenge provided during Pushed Authorization Request and validates the provided DPoP Proof for correctness, including *pp_dpop_nonce*. The PP verifies the Key Attestation *rwsca_wte* carried in the `key_attestation` claim of the DPoP Proof: it has to attest exactly one key, the key of the DPoP Proof, with key storage and user authentication resistant to attackers with high attack potential (`iso_18045_high`), and its signing certificate has to validate against the trust anchor that the PP has configured for the Wallet Solution (RO_PID_33). The PP then creates the *pp_seed_credential* from *pp_pid_data*: a credential signed by the PP and encrypted with a key only the PP holds, so that the PP does not need to store the PID data itself. It generates an access token (*pp_access_token*), that shall be used for immediate issuance of PID credentials, and a refresh token (*pp_refresh_token*), that is used for re-issuance of PID credentials later. Both refresh token and access token are bound to the key (*rwscd_rt_pubk*) contained in the DPoP Proof (*wi_rt_dpop*). The refresh token is signed by the PP for integrity and authenticity, contains the encrypted *pp_seed_credential* and represents the logical PID at the PP: its expiry is the end of the administrative validity period of the logical PID. The PP registers the refresh token for the lifecycle management of the logical PID. The format of the refresh token is not a subject to standardization, as the producer and consumer of it is the PP. |
| 036 | **Steps 003-036 only occur in the initial issuance.** <br/> The PP responds with the [Token Response](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-successful-token-response) to the WI, containing the access token (*pp_access_token*), the refresh token (*pp_refresh_token*) and the refresh token's lifetime (`authorization_expires_in`) as defined in [OAuth 2.0 Refresh Token and Authorization Expiration](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-refresh-token-expiration-03#name-successful-response), and a new *pp_dpop_nonce* in the `DPoP-Nonce` HTTP header for the DPoP proofs at the Credential Endpoint. The `authorization_expires_in` indicates how long the *pp_refresh_token* can be used for re-issuance, that is, until the end of the administrative validity period of the logical PID, after which the user has to enrol again with their CEI. The WI must store a mapping between *pp_refresh_token* and the corresponding public key *rwscd_rt_pubk*, as the refresh token is opaque to the WI. |
| 037 | **Steps 037-047 only occur in the re-issuance with refresh token.** <br/> The WI starts the re-issuance flow because the user's previously issued technical PIDs are expired or used up (as they are one-time use), see [Batch Credential Refresh](22-remote-pid-presentation.md#batch-credential-refresh), or because the WI found that a technical PID it holds has been revoked while the logical PID remains valid (RO_PID_45). Replenishment is automatic and does not require any action by the user (RO_PID_42). As both the refresh token keys and the PID device binding keys require authentication towards the RWSCA with the RWSCA-PIN, the WI performs the re-issuance in the course of a PID presentation and reuses the *rwsca_pin_session_token* of that presentation, so that the user is not prompted again. |
| 038 | The WI fetches a fresh Wallet Instance Attestation, see 005. |
| 039 - 040 | The WI generates a proof of possession *wi_wia_pop* for the *wpb_wia* and prepares a DPoP proof *wi_rt_dpop* for *rwscd_rt_prvk* without a nonce, and signs it with the Remote WSCA Sign operation, see 029 - 033 (without the `key_attestation` claim). |
| 041 - 042 | The WI sends a Token Request with the refresh token. As the DPoP proof contains no nonce yet, the PP responds with an HTTP 400 `use_dpop_nonce` error that carries a fresh *pp_dpop_nonce* in the `DPoP-Nonce` HTTP header and a fresh *pp_wia_pop_challenge* in the `OAuth-Client-Attestation-Challenge` HTTP header. |
| 043 - 044 | The WI generates a new *wi_wia_pop* using *pp_wia_pop_challenge* and a new *wi_rt_dpop* using *pp_dpop_nonce*, and signs the latter with the Remote WSCA Sign operation, see 029 - 033. |
| 045 | The WI sends a [Token Request](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-token-request) to exchange the refresh token for an access token, it contains: <ul><li>the refresh token (*pp_refresh_token*)</li><li>the DPoP Proof header (*wi_rt_dpop*) to provide a proof of possession for the refresh token binding</li><li>the Wallet Attestation *wpb_wia* and its corresponding Proof of Possession *wi_wia_pop*</li></ul> |
| 046 | The PP verifies the integrity, authenticity and expiry of the refresh token (*pp_refresh_token*) and that the DPoP Proof (*wi_rt_dpop*) is signed with the key the refresh token is bound to (*rwscd_rt_pubk*). This ensures that every technical PID issued under an existing logical PID is issued to the same Wallet Instance as that logical PID (RO_PID_45). Furthermore, the PP verifies the wallet attestation and its PoP, as it does in every token request that uses a refresh token (RO_PID_33), and verifies that the logical PID has not been revoked. It then decrypts the *pp_seed_credential* to obtain *pp_pid_data* and generates an access token (*pp_access_token*), that shall be used for immediate issuance of PID credentials. The access token is bound again to the same key (*rwscd_rt_pubk*) of the DPoP Proof (*wi_rt_dpop*). The attribute values are those established when the logical PID was issued; a later change in RNEP does not alter them (RO_PID_43). If the administrative validity period of the logical PID has ended, the refresh token has expired and the PP refuses the request; the user has to enrol again. |
| 047 | **Steps 037-047 only occur in the re-issuance with refresh token.** <br/> The PP responds with the [Token Response](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-successful-token-response) to the WI, containing the access token (*pp_access_token*), and a new *pp_dpop_nonce* in the `DPoP-Nonce` HTTP header. The refresh token is not rotated; the WI keeps using the same *pp_refresh_token*. |
| 048 - 059 | **Steps 048-059 are performed once for each credential format**, first for ISO/IEC 18013-5 (mdoc) and then for SD-JWT VC, so that the WI receives a batch in each format under the same authorization (RO_PID_03). |
| 048 | The WI sends a [Nonce Request](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-nonce-request) to the Credential Issuer's Nonce Endpoint to obtain an [OpenID4VCI c_nonce](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#section-7.2-2.1). |
| 049 | The PP generates the random nonce *pp_c_nonce*, which is used to validate the freshness of device binding proofs and key attestations provided by WI at the Credential Endpoint. The nonce is not necessarily bound to the issuance session on the PP side, but may be a self-contained nonce with a limited lifetime, to increase scalability. |
| 050 | The PP responds with a [Nonce Response](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-nonce-response) containing *pp_c_nonce*. The DPoP nonce for the Credential Endpoint is not returned here: the WI uses the *pp_dpop_nonce* received with the Token Response (step 036 or 047). |
| 051 - 053 | The WI requests the RWSCA [Create Key operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) to generate the PID device binding keys and a Wallet Trust Evidence. The WI requests one distinct key for each technical PID, and no more keys than the batch size published by the PP (RO_PID_39, RO_PID_44). The request is authenticated with the possession factor that was established during [Remote WSCA registration](../05-remote-wsca/01-remote-wsca.md). The RWSCA supported by RWSCD generates the key pairs (*rwscd_pid_device_prvk[]*, *rwscd_pid_device_pubk[]*) and responds to the WI with the public keys (*rwscd_pid_device_pubk[]*), the corresponding wrapped keys blobs (*rwsca_bound_wrapped_key[]*) and a Wallet Trust Evidence (*rwsca_wte*) attesting that the private keys (*rwscd_pid_device_prvk[]*) are generated in and never leave the RWSCD (RO_PID_36). The RWSCA supported by the RWSCD uses *rwscd_wte_auth_prvk* to sign the WTE (*rwsca_wte*) and issues the WTE on behalf of the Wallet Provider. |
| 054 | The WI prepares the [payload of the DPoP proof](https://datatracker.ietf.org/doc/html/rfc9449#name-dpop-proof-jwts) used to proof the sender-constrained access token  (*wi_rt_dpop*). The DPoP Proof contains:<ul><li>the JOSE header `typ` containing the `dpop+jwt`</li><li>the JOSE header `alg` containing the [algorithm](../02-architecture/03-cryptography.md#232-cryptographic-key-algorithms-and-lifecycle) of *rwscd_rt_pubk*</li><li>the JOSE header `jwk` containing the JWK encoding of *rwscd_rt_pubk*</li><li>the payload claim `jti` containing a string of at least 96bits randomness</li><li>the payload claim `htm` containing the HTTP METHOD `POST`</li><li>the payload claim `htu` containing the target URI of the Credential Issuer endpoint</li><li>the payload claim `iat` containing the current timestamp</li><li>the payload claim `nonce` containing *pp_dpop_nonce* from the Token Response</li><li>the payload claim `ath` containing the hash of the access token *pp_access_token*</li></ul>. If the PP rejects a DPoP proof because *pp_dpop_nonce* has expired, the WI obtains a fresh nonce by sending a DPoP proof without nonce, which the PP answers with a `use_dpop_nonce` error carrying a new `DPoP-Nonce`. |
| 055 | The WI signs *wi_rt_dpop* with the Remote WSCA Sign operation and assembles it, see 030 - 033. |
| 056 | The WI sends a [Credential Request](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-credential-request) to exchange the access token for PID credentials in one format, it contains: <ul><li>the access token (*pp_access_token*) as the authorization for the issuance session</li><li>the DPoP Proof header (*wi_rt_dpop*) to provide a secure key for access token binding</li><li>the identifier of the requested credential configuration (mdoc or SD-JWT VC)</li><li>the proof_type `attestation` with the Wallet Trust Evidence (*rwsca_wte*) to proof the authenticity and attack potential resistance for the contained device binding public keys (*rwscd_pid_device_pubk[]*)</li></ul> The PP also supports the proof type `jwt` (RO_PID_33), which the WI does not use, as it carries no key attestation. |
| 057 | The PP verifies the access token (*pp_access_token*) and its corresponding DPoP Proof header (*wi_rt_dpop*). Furthermore it verifies the Wallet Trust Evidence (*rwsca_wte*) of the device binding keys: its signing certificate has to validate against the trust anchor that the PP has configured for the Wallet Solution, it has to contain *pp_c_nonce* and it has to attest key storage and user authentication resistant to attackers with high attack potential (`iso_18045_high`) (RO_PID_33, RO_PID_36). |
| 058 | The PP generates and signs a batch of technical PIDs (*pp_pid_credential[]*) in the requested format, one for each of the device binding keys *rwscd_pid_device_pubk[]* provided in the request (RO_PID_39): <ul><li>for ISO/IEC 18013-5: doctype `eu.europa.ec.eudi.pid.1`, with the attributes in the namespaces `eu.europa.ec.eudi.pid.1` and `eu.europa.ec.eudi.pid.ro.1`</li><li>for SD-JWT VC: `vct` `urn:eudi:pid:ro:1`, with every claim individually selectively disclosable (RO_PID_26)</li></ul> The attribute values are taken from *pp_pid_data*, from the issuance session or from the *pp_seed_credential* in the refresh token. Every technical PID in a batch carries the same attribute values and the same technical validity period, which does not exceed two months and ends before the next date on which an age assertion of the user would change value (RO_PID_38); elements that can be unique, such as salts and the key, are unique per technical PID (RO_PID_41). The PP obtains a status list reference for each technical PID and registers the batch with the logical PID for its lifecycle management. The PID credentials are signed with PP's signing key *pp_pid_auth_prvk*, which is held in a hardware security module operated by DGEP (RO_PID_54). |
| 059 | The PP responds with a [Credential Response](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-wg-draft.html#name-credential-response) containing the PID credentials (*pp_pid_credential[]*). |
| 060 | The WI verifies that the technical PIDs of each batch carry equal attribute values and the same technical validity period, and stores the PID credentials, the refresh token and the associated keys for future use. In the initial issuance, the WI additionally stores the expiration time of the refresh token (current time + `authorization_expires_in`).|

## Wallet Instance Attestation

For the issuance of a PID, the Wallet Instance must authenticate itself to the PID Provider using [attestation-based client authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/) to ensure that only authorized and legitimate Wallets can request PID data. To determine that this authentication mechanism is required, the Wallet Instance evaluates the PID Issuer metadata, specifically the `token_endpoint_auth_methods_supported` parameter which contains the value `attest_jwt_client_auth`, the only client authentication method the PID Provider accepts (RO_PID_33). The PID Provider verifies the WIA and its proof of possession in the Pushed Authorization Request and in every Token Request that uses a refresh token.

According to this client authentication method, a Wallet Instance Attestation (WIA) consists of two parts:

- a Client Attestation JWT (*wpb_wia*)
- a Client Attestation PoP JWT (*wi_wia_pop*)

For the Client Attestation JWT, the WI uses the *wpb_wia* [issued by the wallet backend](../04-wallet-provider-backend/01-wallet-provider-backend.md#45-wallet-instance-attestation).

For the Client Attestation PoP JWT, the WI uses the *wi_wia_pop*, attesting to the possession and usage of the WIA towards the Wallet Provider Backend. The format is defined in [Section 5.2 of attestation-based client authentication](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-attestation-based-client-auth-06#name-client-attestation-pop-jwt), it contains:

- JOSE Header `typ` with value `oauth-client-attestation-pop+jwt`
- JOSE Header `alg` indicating ECDSA NIST P-256
- JWT Claim `iss` referencing the client_id of the Wallet Provider Backend
- JWT Claim `aud` referencing the URL of the PID Issuer Authorization Server
- JWT Claim `jti` containing a UUIDv4
- JWT Claim `iat`: current time, indicating the issuance date of the PoP
- JWT Claim `challenge`: optional challenge *pp_wia_pop_challenge*, provided by the PID Provider

Below is a non-normative example of a *wi_wia_pop*:

Protected headers:
```json
{
  "typ": "oauth-client-attestation-pop+jwt",
  "alg": "ES256"
}
```
Payload:
```json
{
  "iss": "https://wpb.ro-wallet.example",
  "aud": "https://pid-provider.dgep.example/",
  "jti": "d25d00ab-552b-46fc-ae19-98f440f25064",
  "iat": 1750742508,
  "challenge": "M9x4SLDuwq9kdcpkPWQ3MitGIWAL7ZSNR8TtT3thYvtL"
}
```

Signed by *wi_wia_prvk*

[ro-pid]: https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid/blob/master/RO_PID.md
