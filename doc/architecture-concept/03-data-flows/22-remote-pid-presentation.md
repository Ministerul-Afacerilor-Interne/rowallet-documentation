# 3.2.2 Remote PID Presentation

This section describes the remote PID presentation process based on [OpenID for Verifiable Presentations (OpenID4VP) 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) as presentation protocol, profiled by [OpenID HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html) and [ETSI TS 119 472-2](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947202/).

The process implements the following protocol variants:

- same-device flow to ensure session fixation (in future iterations, cross-device PID presentations may be supported through the W3C Digital Credentials API)
- redirect-based flow with [custom URL schemes](11-wallet-activation.md#wallet-invocation) (not W3C Digital Credentials API as specified in Annex A)
- cryptographic holder binding with keys managed by the Remote WSCA (RWSCA) for PID credentials
- one-time policy of batch-issued credentials to meet Verifier-Verifier unlinkability
- [ISO/IEC 18013-5](https://www.iso.org/standard/69084.html) and [SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/11/) as Credential formats; both encodings of the Romanian PID are presented remotely, as the [RO PID Rulebook][ro-pid] provides for no presentation of the Romanian PID in proximity (RO_PID_48)

The [RO PID Rulebook][ro-pid] governs presentation and selective disclosure in its Section 5.3. Its Section 5.4, on the restrictions on requesting the CNP and on the retention of the portrait by Relying Parties, is withdrawn pending decision; until it is settled, this flow follows the ARF on those points. The following rules of the Rulebook bear on presentation:

- every Wallet Unit and every Relying Party that requests a Romanian PID supports its remote presentation using OpenID4VP as profiled by HAIP; the Rulebook provides for no presentation in proximity and none mediated by the W3C Digital Credentials API, and server retrieval as specified in ISO/IEC 18013-5 is not supported (RO_PID_48);
- the WI does not present any attribute of the PID until it has authenticated the user, presents only the attributes the user has approved, and never presents an attribute that the Relying Party did not request or that the user declined, even where it is mandatory (RO_PID_47);
- where a Relying Party requests the `portrait`, the WI warns the user that the request involves biometric data, and the user's approval has to be explicit (RO_PID_47);
- the WI never uses a PID private key to sign transactional data received from a Relying Party (RO_PID_49);
- each technical PID is single-use and is presented only once (RO_PID_39);
- a Wallet Instance that holds no unused technical PID and cannot obtain a new batch refuses every request for the PID (RO_PID_40);
- every claim of the SD-JWT VC encoding is individually selectively disclosable (RO_PID_26), and the user may refuse to present any requested attribute, including a mandatory one;
- the WI makes evident to the user that the PID contains a `portrait` attribute whose value is empty (RO_PID_24).

## Data Flow

This section describes the data flow of the remote PID presentation in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter.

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

'Macro for number colors
!function color($c="black")
!return 'autonumber resume "<font color=' + $c + '><b>(000)"'
!endfunction

'definitions for colors
!$details = blue
!$DEWallet = black

title
  Remote PID Presentation

  <font color=$details>$details</font> sequence numbers for steps detailed in other diagrams
  solid line arrows represent technical functionality, dotted line arrows represent non-technical/user functionality
end title

autonumber "<b>(000)"

actor u as "User"
participant b as "User Device Browser"
participant rp as "Relying Party (RP)"
participant wi as "Wallet Instance App (WI)"
participant wscd as "Remote WSCA (RWSCA)"

u --> b : browse Relying Parties website
b -> rp : tls() HTTP GET <rp-website>

rp -> rp : generate //rp_openid4vp_state// , //rp_key_binding_nonce// and encryption keys (//rp_response_enc_prvk//, //rp_response_enc_pubk//)
rp -> rp : create OpenID4VP Authorization Request //rp_openid4vp_request//: (//rp_client_id//, //rp_openid4vp_state//, //rp_dcql_query//, //rp_key_binding_nonce//, //rp_response_enc_pubk//, //rp_response_uri//, //rp_access_cert//, //rp_registration_cert//)
rp -> rp : sign //rp_openid4vp_request// with //rp_access_cert_prvk//
rp -> rp : store //rp_openid4vp_request// for PAR under //rp_request_uri//
rp -> rp : create //rp_cookie_id// and bind it to //rp_openid4vp_request//

rp -> b : tls() HTTP 200 <custom URL scheme linked //rp_request_uri//, Set-Cookie: //rp_cookie_id//>
u --> b : initiate presentation of PID
b -> wi : launch WI with custom URL scheme (eu-eaap://, haip-vp:// or openid4vp://)

wi -> rp : tls() HTTP GET <//rp_request_uri//>
rp --> wi : tls() HTTP 200 <//rp_openid4vp_request//>

wi -> wi : verify //rp_openid4vp_request// using //rp_access_cert// and //rp_registration_cert//, match //rp_dcql_query// against the claims registered in //rp_registration_cert//
wi -> wi : check if stored credentials match //rp_dcql_query// and whether batch //pp_pid_credential// is exhausted or expired

' Consent and user PIN
wi --> u : ask user for consent to present PID to Relying Party
u --> wi : enter //user_rwsca_pin//

color($details)
wi -> wi : optionally trigger PID re-issuance using //pp_refresh_token// if batch //pp_pid_credential// is exhausted or expired
color($DEWallet)

'Prepare presentation locally
wi -> wi : apply selective disclosure to //pp_pid_credential// according to //rp_dcql_query//
wi -> wi : generate //wi_key_binding_data// from //rp_key_binding_nonce//, //rp_client_id// and SD-JWT/mdoc-specific data
wi -> wi : generate //wi_key_binding_data_hash// from //wi_key_binding_data//

'RWSCA Start PIN session operation
color($details)
wi -> wscd : tls() request Remote WSCA Start PIN Session operation(//user_rwsca_pin//)
wscd -> wscd : verify two factor authentication
wscd -> wi : tls() respond Start PIN session operation //rwsca_pin_session_token//

'RWSCA Sign Data operation
wi -> wscd : tls() request Remote WSCA Sign operation (//wi_key_binding_data_hash//, //rwsca_bound_wrapped_key//)

wscd -> wscd : sign(//wi_key_binding_data_hash//, //rwscd_pid_device_prvk//)
wscd -> wi : tls() respond Sign operation //rwscd_key_binding_signature//
color($DEWallet)

wi -> wi : assemble //wi_pid_presentation// from selectively disclosed //pp_pid_credential//, //wi_key_binding_data// and //rwscd_key_binding_signature//
wi -> wi : generate encryption keys (//wi_response_enc_prvk//, //wi_response_enc_pubk//)
wi -> wi : encrypt //wi_pid_presentation// using keys derived from ECDH(//wi_response_enc_prvk//, //rp_response_enc_pubk//)
wi -> wi : create //wi_openid4vp_response// from //wi_pid_presentation// and //rp_openid4vp_state//
wi -> wi : delete presented one-time-use //pp_pid_credential// and corresponding //rwsca_bound_wrapped_key//

wi -> rp : tls() HTTP POST <Authorization Response (//wi_openid4vp_response//)>

rp -> rp : match OpenID4VP session using //rp_openid4vp_state// and store encrypted //wi_pid_presentation//
rp -> rp : create unique //rp_redirect_uri// and bind it to OpenID4VP session of //rp_openid4vp_state//

rp -> wi : tls() HTTP 200 <//rp_redirect_uri//>

wi -> b : launch browser with <//rp_redirect_uri//>

b -> rp : tls() HTTP GET <//rp_redirect_uri//>, Cookie: //rp_cookie_id//

rp -> rp : verify that the provided //rp_cookie_id// matches to the session bound to //rp_redirect_uri//
rp -> rp : decrypt //wi_pid_presentation// using keys derived from ECDH(//wi_response_enc_pubk//, //rp_response_enc_prvk//)
rp -> rp : verify //wi_pid_presentation// using //pp_pid_auth_pubk// and //rwscd_pid_device_pubk//, verify key binding against //rp_client_id// and //rp_key_binding_nonce//
rp -> rp : extract selectively disclosed //pp_pid_data//


rp -> b : tls() HTTP 200 <continue with authenticated user>

color($details)
wi -> wi : check remaining number and expiry of batch //pp_pid_credential//, optionally trigger PID re-issuance using //pp_refresh_token// and reuse //rwsca_pin_session_token//
color($DEWallet)

@enduml
```

### Detailed Description

| No  | Description |
|-----|----|
| 001 | The user browses to a Relying Party (RP) website using the browser on its Wallet Instance (WI). |
| 002 | The browser calls the Relying Party website, most likely using one or multiple HTTP GET requests. One of these requests triggers the Relying Party's server to generate the OpenID4VP Authorization Request as described in steps 003-008. |
| 003 | The RP generates random values for *rp_openid4vp_state* and *rp_key_binding_nonce* with sufficient entropy and an ephemeral response encryption key pair (*rp_response_enc_prvk*, *rp_response_enc_pubk*) used for additional application-level encryption with response mode [`direct_post.jwt`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-mode-direct_postjw). |
| 004 - 005 | The RP creates the OpenID4VP [Authorization Request](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-authorization-request) *rp_openid4vp_request* as a JWT-Secured Authorization Request (JAR) using [RFC9101](https://www.rfc-editor.org/info/rfc9101) including:<ul><li> The *rp_key_binding_nonce* encoded as [`nonce`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.2-2.2) that acts as a challenge for the key-binding of the PID presentation in step 019.</li><li>The *rp_openid4vp_state* encoded as [`state`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.2-2.10) that is responded back by the Wallet to let the RP match the session in step 033.</li><li>The *rp_response_enc_pubk* encoded as [`client_metadata.jwks`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.1-2.4.2.1) in the Authorization Request.</li><li>The *rp_client_id* encoded as [`client_id`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.2-2.8) that acts as an identifier for the RP</li><li>The *rp_access_cert* encoded as `x5c` JOSE header (following [ETSI TS 119 411-8](https://www.etsi.org/deliver/etsi_ts/119400_119499/11941108/)) that provides the access certificate of the RP provided by the Relying Party Registrar, which is also being used as the signing certificate.</li><li>The *rp_registration_cert* encoded as [`verifier_info`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-verifier-info) (following [ETSI TS 119 475](https://www.etsi.org/deliver/etsi_ts/119400_119499/119475/)) that provides the registration certificate of the RP provided by the Relying Party Registrar, conveying the RP's identity, the purpose of the request and the RP's registered data request.</li><li>The *rp_dcql_query* encoded as [`dcql_query`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#dcql_query) that describes the credentials requested by the RP, i.e. the PID and its attributes, in SD-JWT VC format (`dc+sd-jwt`), in mdoc format (`mso_mdoc`)</li><li>the `response_mode` is always [`direct_post.jwt`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-mode-direct_postjw)</li><li>The *rp_response_uri* encoded as [`response_uri`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-8.2-7.2) that provides the POST endpoint for the response</li></ul> The RP then signs the Authorization Request *rp_openid4vp_request* with *rp_access_cert_prvk*. |
| 006 | The RP stores *rp_openid4vp_request* as a Pushed Authorization Request according to [RFC9126](https://datatracker.ietf.org/doc/html/rfc9126) under *rp_request_uri*. |
| 007 | The RP creates an HTTP session ID cookie *rp_cookie_id* and binds it to *rp_openid4vp_request*. |
| 008 | The RP returns the *rp_request_uri* and sets the *rp_cookie_id* (using `Set-Cookie` HTTP headers). The request is embedded into the HTML code of the website, likely as a button using one of the custom URL schemes `eu-eaap://`, `haip-vp://` or `openid4vp://` for [wallet invocation](11-wallet-activation.md#wallet-invocation). |
| 009 - 010 | The user initiates the PID presentation on the RP's website, likely by pushing a button. The WI is launched by the operating system, passing the *rp_request_uri* as a parameter within the custom URL. |
| 011 - 012 | The WI requests the *rp_request_uri* as a Pushed Authorization Request using a HTTP GET call according to [RFC9126](https://datatracker.ietf.org/doc/html/rfc9126). The RP responds with the *rp_openid4vp_request* as a Pushed Authorization Response that corresponds to the *rp_request_uri*. |
| 013 | The WI validates the fetched *rp_openid4vp_request* by:<ul><li>verifying the JWS using the *rp_access_cert_pubk* from the *rp_access_cert* from the `x5c` header</li><li>verifying the certificate chain against the root certificate of the Access Certificate Provider</li><li>verifying the Certificate Revocation List (CRL) of *rp_access_cert*</li><li>verifying the JWS of the *rp_registration_cert*</li><li>verifying the certificate chain against the root certificate of the Registration Certificate Provider</li><li>verifying the Token Status List of the *rp_registration_cert*</li><li>matching the requested *rp_dcql_query* against the `claims` parameter of the *rp_registration_cert* and rejecting the request if it asks for attributes beyond the registered ones, thereby protecting the user against over-asking</li><li>extracting the RP's identity and purpose from the *rp_registration_cert* to be displayed to the user in step 015 - 016.</li></ul> |
| 014 | The WI matches the available, stored credentials (i.e. the PID and optionally additional credentials) against the RP's requested credentials from *rp_dcql_query*. The following situations may appear:<ul><li>the available credentials do not match the query and the WI has no information to get the requested credential(s) ad-hoc. The WI shows an error and aborts the flow.</li><li>the available credentials do not match the query but the WI has information how to get the requested credential(s) ad-hoc, e.g. through PID issuance or other EAAs from the Credential Catalogue. The WI halts the flow and offers the user to issue the missing credential(s).</li><li>the available credentials have exactly 1 match with the query. The WI continues for the user's consent</li><li>the available credentials have more than 1 match with the query. The WI prepares the options to be displayed to and chosen by the user and continues for the user's consent.</li></ul> The WI selects one unused *pp_pid_credential* in the format matching the *rp_dcql_query* and the corresponding *rwsca_bound_wrapped_key* from the batch for further processing; it never selects a technical PID it has already presented (RO_PID_39). The WI also checks whether the batch of the selected *pp_pid_credential* is exhausted or expired and, if so, flags that a batch refresh is required in step 017. The exact threshold values and conditions are described in [Batch Credential Refresh](#batch-credential-refresh). If the WI holds no unused, unexpired *pp_pid_credential* and cannot obtain a new batch in step 017, e.g. for want of connectivity or because the administrative validity period of the logical PID has ended, it refuses the request of the RP (RO_PID_40). |
| 015 - 016 | The WI presents a consent screen to the user, displaying the identity of the Relying Party, the requested attributes, the purpose, and stored display information about *pp_pid_credential*: <ul><li>information about the RP from the *rp_registration_cert*<ul><li>the trade name (`name`)</li><li>the legal name (`sub_ln`)</li><li>the identifier (`sub`)</li><li>the country (`country`)</li><li>the URI to the privacy policy (`privacy_policy`)</li><li>the URI for support, can be either email or website address (`support_uri`)</li><li>the intended use of the RP for requesting this data (`purpose`)</li></ul></li><li>display information of the PID stored during [PID issuance](21-pid-issuance.md) from the *pp_meta_data* (`credential_configurations_supported.credential_metadata.display`)<ul><li>the PID name (`name`)</li><li>optional display information (`logo`, `background_color`, `background_image`)</li></ul></li><li>the requested, selectively disclosed attributes of the PID from the *rp_dcql_query*<ul><li>language-specific claim names from the *pp_meta_data* (`credential_configurations_supported.credential_metadata.claims`)</li><li>claim values from the *pp_pid_credential*</li><li>the indication that the `portrait` attribute is present and its value is empty (RO_PID_24)</li></ul></li></ul> The user may deselect any requested attribute, including a mandatory one, and the WI then does not disclose it. Based on this information, the WI asks the user for consent to present its PID (or parts of it, and potentially other credentials) to the Relying Party. If there is more than 1 match to the *rp_dcql_query*, the WI offers the user to choose between the options. The user consents by entering their *user_rwsca_pin* required to authorize the signing of the PID presentation with keys secured by the RWSCA/RWSCD. Collecting consent and the *user_rwsca_pin* at this early point allows the WI to also authorize a potential batch refresh in the following step without prompting the user again. If the user denies the presentation, the WI sends an OpenID4VP error response with the error code `access_denied` to the *rp_response_uri* and aborts the flow. |

| 017 (optional) | If step 014 flagged that the batch of *pp_pid_credential* is exhausted or expired, the WI triggers a [PID re-issuance flow](21-pid-issuance.md) using the *pp_refresh_token* to obtain a fresh batch before continuing, reusing the user authentication just collected in step 015 - 016. Otherwise, this step is skipped. |
| 018 | The WI prepares the PID presentation and applies the selective disclosure to *pp_pid_credential* according to *rp_dcql_query*:<ul><li>for mdoc: by removing unnecessary `IssuerSignedItemBytes` from the `IssuerNameSpaces`</li><li>for SD-JWT VC: by removing unnecessary Disclosures</li></ul>This is the first preparation step that matches flow of the Remote WSCA [Sign operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account). |
| 019 | The WI generates *wi_key_binding_data*:<ul><li>for SD-JWT VC: the payload of the Key Binding JWT (KB-JWT) with<ul><li>`nonce` set to the exact value of *rp_key_binding_nonce* from the *rp_openid4vp_request*</li><li>`aud` set to the *rp_client_id*</li><li>`iat` set to the current time</li><li>`sd_hash` set to the hash of *pp_pid_credential* and the selected disclosures</li></ul></li><li>for mdoc: the `DeviceAuthentication` structure according to ISO/IEC 18013-5 §9.1.3, where `SessionTranscript` is the [OpenID4VP SessionTranscript](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-handover-and-sessiontranscr) using *rp_client_id*, *rp_key_binding_nonce*, *rp_response_enc_pubk* and *rp_response_uri*. |
| 020 | The WI generates the hash *wi_key_binding_data_hash* from the *wi_key_binding_data*, as only the hash is passed to the Remote WSCA for signing. |
| 021 - 023 | The WI requests the Remote WSCA [Start Session PIN](../05-remote-wsca/01-remote-wsca.md#522-initialize-pin-and-start-pin-session) authenticating with two factor authentication (*wi_mdvm_auth_prvk* and *wi_rwsca_pin_prvk* derived from *user_rwsca_pin*). The RWSCA returns the [PIN session token](../05-remote-wsca/01-remote-wsca.md#pin-session-token) (*rwsca_pin_session_token*) that attests the user authentication. The WI then deletes the *user_rwsca_pin* and the derived *wi_rwsca_pin_prvk*. |
| 024 - 026 | The WI sends the Remote WSCA [Sign operation](../05-remote-wsca/01-remote-wsca.md#523-create-key-sign-data-and-delete-account) authenticating with the possession factor *wi_mdvm_auth_prvk* and the *rwsca_pin_session_token* as a proof of user authentication to sign *wi_key_binding_data_hash* with the *rwscd_pid_device_prvk* belonging to *rwsca_bound_wrapped_key* associated to the particular *pp_pid_credential*. The RWSCA ensures, based on the two factor authentication, that only the account which has created the *rwscd_pid_device_prvk* is allowed to use this key for a signing operation. The RWSCA supported by RWSCD then signs the hashed input data *wi_key_binding_data_hash* (without knowing the payload) of *wi_key_binding_data* using *rwscd_pid_device_prvk* and responds the signature *rwscd_key_binding_signature* to the WI. If the presentation process was finished successfully and no further re-issuance is required, the cached *rwsca_pin_session_token* should be flushed, as explained in the [PIN Session token](../05-remote-wsca/01-remote-wsca.md#pin-session-token) section. |
| 027 | The WI assembles the PID presentation *wi_pid_presentation* from *pp_pid_credential*, *wi_key_binding_data* and *rwscd_key_binding_signature* and embeds it into the [`vp_token` structure](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-8.1-2.2) under the credential query identifier of the *rp_dcql_query*:<ul><li>for mdoc: using *pp_pid_credential* as `issuerAuth` and using *wi_key_binding_data* and *rwscd_key_binding_signature* to assemble `deviceSigned`</li><li>for SD-JWT VC: using *pp_pid_credential* as `Issuer-signed SD-JWT`, selective `Disclosures` and using *wi_key_binding_data* and *rwscd_key_binding_signature* to assemble `KB-JWT`.</li></ul> |

| 028 - 029 | The WI generates an ephemeral response encryption key pair (*wi_response_enc_prvk*, *wi_response_enc_pubk* used for additional application-level encryption with response mode [`direct_post.jwt`](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-mode-direct_postjw). The WI then encrypts *wi_pid_presentation* using keys derived from Elliptic Curve Diffie-Hellman using *wi_response_enc_prvk* and *rp_response_enc_pubk* using JWE. |
| 030 | The WI creates the *wi_openid4vp_response* from the encrypted *wi_pid_presentation* and the unencrypted *rp_openid4vp_state*. |
| 031 | The WI deletes the presented *pp_pid_credential* and the corresponding *rwsca_bound_wrapped_key*, as the WI follows a one-time-use policy to enable unlinkability. |
| 032 | The WI sends the OpenID4VP Authorization Response *wi_openid4vp_response* as a HTTP POST request to the RP's *rp_response_uri*. |
| 033 | The RP matches the OpenID4VP session using *rp_openid4vp_state* and store the encrypted *wi_pid_presentation* without validating it yet. The RP must perform a redirect to the WI's browser first to [prevent session fixation attacks](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-session-fixation). |
| 034 - 035 | The RP therefore creates a unique *rp_redirect_uri* and binds it to the OpenID4VP session of *rp_openid4vp_state* and responds to the WI with a HTTP 200 containing the *rp_redirect_uri*. |
| 036 - 037 | The WI launches the user device browser with *rp_redirect_uri*. The browser then makes the HTTP GET request to *rp_redirect_uri*. As the browser has been in this session before, it provides the *rp_cookie_id*. |
| 038 | The RP matches the browser session using the provided *rp_cookie_id* and can securely map it to the OpenID4VP session bound to *rp_redirect_uri*. |
| 039 | The RP decrypts the stored *wi_openid4vp_response* from Step 030 using keys derived from Elliptic Curve Diffie-Hellman using *wi_response_enc_pubk* and *rp_response_enc_prvk*, equivalent to what WI did in Step 029. |
| 040 - 041 | The RP verifies the contents of the *wi_pid_presentation* and extracts the selectively disclosed *pp_pid_data*:<ul><li>for OpenID4VP: [vp_token validation](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) and [HAIP Section 5 requirements](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html#name-openid-for-verifiable-prese)</li><li>the *pp_pid_credential* is verified using *pp_pid_auth_pubk*, obtained from the trust anchors of DGEP in the List of Trusted Entities of PID Providers (RO_PID_53):<ul><li>for mdoc: Section 9.1.2 issuer data authentication and Section 9.1.3 mdoc authentication of ISO18013-5</li><li>for SD-JWT: [Section 7 of SD-JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-selective-disclosure-jwt-22#name-verification-and-processing)</li></ul></li><li>the key binding of *rwscd_pid_device_pubk* and the binding to the OpenID4VP session of *rp_openid4vp_state* is verified:<ul><li>for SD-JWT VC: the KB-JWT `aud` equals *rp_client_id* and the KB-JWT `nonce` equals *rp_key_binding_nonce*</li><li>for mdoc: the `DeviceAuth` is verified over the `SessionTranscript` that the RP rebuilds from *rp_client_id*, *rp_key_binding_nonce*, the JWK thumbprint of *rp_response_enc_pubk* and *rp_response_uri*</li></ul></li><li>the revocation status of *pp_pid_credential* using the Token Status List</li></ul>The RP should not permanently store the signed *pp_pid_credential*, but only the unsigned PID attributes. |

| 042 | The RP responds to the WI in the browser session. |
| 043 | After the presentation, the WI evaluates the remaining batch of one-time-use *pp_pid_credential*, as one credential is consumed and deleted per presentation (see step 031). The WI optionally triggers a [PID re-issuance flow](21-pid-issuance.md) using the *pp_refresh_token* to refill the batch if either:<ul><li>the number of remaining *pp_pid_credential* in the batch has fallen to the threshold, or</li><li>the remaining *pp_pid_credential* are close to their expiry</li></ul>The exact threshold values are described in [Batch Credential Refresh](#batch-credential-refresh). As re-issuance with the refresh token requires user authentication towards the RWSCA, the WI may reuse the still cached *rwsca_pin_session_token* from this presentation (see step 023) to refill the batch without prompting the user for the *user_rwsca_pin* again. |

## Batch Credential Refresh

The WI uses the PID as a batch of one-time-use *pp_pid_credential* (technical PIDs, Method A of the ARF, RO_PID_44), requests a batch size of `5` for each format during PID issuance, never more than the batch size the PID Provider publishes in `batch_credential_issuance.batch_size`, and consumes exactly one credential per PID presentation (see step 031). For a PID, the WI stores a long-lived refresh token and the batch of credentials that is refreshed through it:

- the **refresh token**, which represents the logical PID, authorizes a batch refresh via [PID re-issuance](21-pid-issuance.md) and is retained across batch refreshes:
    - the *pp_refresh_token* itself
    - the *rwsca_bound_wrapped_key* for *rwscd_rt_prvk* for DPoP-binding the refresh token
    - the expiry of the *pp_refresh_token*, which is the end of the administrative validity period of the logical PID (four years, ending on the day before the fourth anniversary of its issuance, RO_PID_13)
- the **batch**, which is fully replaced on each refresh:
    - a list of *pp_pid_credential* in both SD-JWT VC and mdoc format, each with the same dataset and expiry but with different *rwscd_pid_device_pubk*
    - a list of *rwsca_bound_wrapped_key* for *rwscd_pid_device_prvk* for each *pp_pid_credential*

If the WI refreshes a batch of *pp_pid_credential*, it must delete all remaining credentials and only keep the new batch to ensure they have a homogeneous data set and the same expiry date. The refresh token is not part of the batch and is retained during a batch refresh. When the administrative validity period of the logical PID ends, the *pp_refresh_token* expires, replenishment ceases and the user has to enrol again with their CEI through a new [PID issuance](21-pid-issuance.md).

A batch can no longer be presented in three situations:

- **Expiry**: the *pp_pid_credential* are expired, determined by the `exp` claim for SD-JWT VC and the `validityInfo.validUntil` claim for mdoc. The technical validity period of a *pp_pid_credential* does not exceed two months (RO_PID_38).
- **Exhaustion**: all *pp_pid_credential* of a batch have been consumed.
- **Revocation**: the WI found that a *pp_pid_credential* has been revoked while the logical PID remains valid. The WI then requests a re-issuance without waiting for the user (RO_PID_45). The revocation of the Romanian PID is still under analysis in the Rulebook.

Replenishment is automatic and does not require any action by the user, for as long as the logical PID is valid and not revoked (RO_PID_42). The lower limits below are set by the WI itself, as the Rulebook leaves them to the Wallet Unit. As re-issuance requires user authentication towards the RWSCA, the WI performs it in the course of a PID presentation, for which the user has already entered the *user_rwsca_pin*. The WI evaluates the batch before a PID presentation (step 017) and after a PID presentation (step 043). The WI triggers a [PID re-issuance flow](21-pid-issuance.md) using the *pp_refresh_token* whenever one of the following refresh conditions is met:

- **Expiry**:
    - before a PID presentation (step 017): *pp_pid_credential* is expired (as it may not be presented in time to be evaluated as valid by the Relying Party)
    - after a PID presentation (step 043): *pp_pid_credential* expires within `10 days` (to avoid a time-consuming refresh before the next PID presentation, while a hidden refresh afterwards will not be noticed by the user)
- **Exhaustion**:
    - before a PID presentation (step 017): remaining count of *pp_pid_credential* of the requested format is `0`
    - after a PID presentation (step 043): remaining count of *pp_pid_credential* of either format is `1` or fewer
- **Revocation**: before or after a PID presentation, the WI has found a *pp_pid_credential* of the batch revoked

The *user_rwsca_pin* should only be entered once by the user and the WI should utilize the *rwsca_pin_session_token* for the subsequent operations. If a re-issuance fails or is refused, the WI keeps the PID it already holds and retries after an appropriate delay (RO_PID_45).

[ro-pid]: https://github.com/Ministerul-Afacerilor-Interne/rowallet-pid/blob/master/RO_PID.md
