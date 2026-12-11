# 3.1.1 Wallet Activation

This flow describes the wallet initialization process for the initial start-up of the wallet app after installation including the wallet activation.

## Design Decisions

In the Wallet Activation process, the Wallet Instance (WI) initializes security-relevant components and establishes connections to its backend services, such that it is ready for use.

The Wallet Instance (WI) and the Wallet Provider Backend (WPB) collaboratively needs to ensure the security capabilities and current state of the device it is running on with the aim to enable level of assurance high for the [PID Issuance](21-pid-issuance.md). To achieve this, the WI registers at the WPB and performs security verifications using mobile platform mechanisms to get a wallet attestation issued. If the security posture of the user device or WI is insufficient, the wallet activation will be aborted.

!!! note "Integrity verification and runtime protection"
    The wallet activation verifies the integrity of the Wallet App and the user device with the [Mobile Application Integrity Verification](../02-architecture/01-decomposition.md#217-mobile-device-vulnerability-management-service-mdvm) of the MDVM: when the WI registers at the MDVM in step 008 of the [initial start-up](#initial-start-up), it presents attestations of the platform mechanisms of the Mobile Platform Provider, the Google Play Integrity API on Android and Apple App Attest on iOS, which the MDVM verifies. These attestations prove the integrity at the time of the registration, but do not monitor the user device and the WI while the app is running.

    A local runtime protection that monitors the user device and the WI while the app is running is to be decided for the RO Wallet. Until then, the wallet activation does not include it.
<!-- RO modification: the Runtime Application Self-Protection (RASP) module of the German design is removed from the wallet activation; the RO solution for local runtime protection is to be decided. The note distinguishes it from the Mobile Application Integrity Verification of 2.1.7 (Google Play Integrity API, Apple App Attest), which the MDVM performs at registration during the wallet activation. -->

The WI fetches [feature flags](#feature-flags) from the Feature Flag Service (FFS) of the Wallet Provider at start-up. Feature flags allow the Wallet Provider to change the configuration of all Wallet Instances without an app release, e.g. to set a minimum app version, so that the WI asks users of outdated app versions to update the app.

The processes of wallet activation additionally involve the user:

- the user is shown the introduction screens explaining the features and functionalities of the wallet app
- the user is required to set up the platform authenticator of the mobile operating system for device unlock, if they have not already done so
- the user is informed about the processing of personal data in the privacy notice and is asked to accept the terms of use, before any data specific to the WI is sent to the backends of the Wallet Provider
- the user is asked to opt in to push notifications, e.g. to be notified about a wallet revocation
- the user is asked to set up a method to revoke the means of authentication provided with the wallet, e.g. in case if the device is lost

The WI does not register with Remote WSCA (RWSCA) within the wallet activation, but only during the initial [PID issuance](21-pid-issuance.md), as the RWSCA is only required for the PID. Moreover, it is advantageous to delay the setup of RWSCA-PIN to the PID issuance, such that users connect the RWSCA-PIN with the PID credential. In a feature-complete wallet, user's first use case may not involve the PID and thus a RWSCA-PIN may not be necessary from the start.

## Initial Start-up

This section described the data flow of the initial start-up of the Wallet Instance in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter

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
!$default = black

title
  Initial Start-up

  <font color=$details>$details</font> sequence numbers for steps detailed in other diagrams
  solid line arrows represent technical functionality, dotted line arrows represent non-technical/user functionality
end title

autonumber "<b>(000)"

participant user as "User"
participant wi as "Wallet Instance / App (WI)"
participant ffs as "Feature Flag Service (FFS)"
participant mdvm as "Mobile Device Vulnerability Management (MDVM)"
participant wpb as "Wallet Provider Backend (WPB)"
participant pns as "Push Notification Service (PNS)"

user --> wi : open wallet

wi <-> ffs : fetch feature flags
wi -> wi : check minimum app version

wi <--> user : show introduction screens

wi -> wi : check platform authenticator setup
wi -> wi : create //wi_data_enc_symk// for local data encryption

wi <--> user : show privacy notice and ask user to accept terms of use

color($details)
wi <-> mdvm : MDVM registration
wi <-> wpb : WPB registration
color($default)

wi <--> user : introduce push notifications and ask user to opt in

color($details)
opt user opted in to push notifications
  wi <-> pns : register push notifications
end

wi <--> user : introduce wallet revocation and ask user to store the //wpb_wi_revocation_code//
@enduml
```

### Detailed Description

| No  | Description |
|-----|-------------|
| 001 | The user opens/launches the Wallet Instance / App. |
| 002 | The WI fetches the [feature flags](#feature-flags) from the Feature Flag Service (FFS). The request only contains a static API key that is identical for all installations of the app on a platform and environment, but no data specific to the WI or the user, and can therefore happen before the user accepted the terms of use. The WI stores the feature flags locally and unencrypted. |
| 003 | The WI compares its app version with the `minimum_app_version` provided by the feature flags. If the app version is lower, the WI blocks the wallet activation and directs the user to the app store to update the app. This ensures that the user does not go through the wallet activation before being asked to update. The check is not a security control, as the MDVM rejects the registration of outdated app versions independently of the feature flags. |
| 004 | The WI shows screens for introduction or new features to the user. These screens should only be shown once after the initial launch of the app or once following an update. |
| 005 | The WI checks that the platform authenticator of the operating system (Android/iOS) is set-up for device unlock. The check does not actually trigger the user to perform the authentication, as the user previously authenticated when unlocking the device. If the platform authenticator is not set-up, the user is directed to the settings page of the operating system. The wallet initialization only continues, once the platform authenticator is successfully set up. See [Platform Authenticator](#platform-authenticator) for details. |
| 006 | The WI generates a new cryptographic key *wi_data_enc_symk* that is bound to the Platform Authenticator and is used to encrypt all local data at the Wallet Instance. See [Encryption at Rest](#encryption-at-rest) for details. |
| 007 | The WI shows a summary of the terms of use and the privacy notice to the user, both of which the user can read in full in the WI, and asks the user to accept the terms of use. The privacy notice informs the user about the processing of personal data, starting with the registration at the MDVM and the WPB in the following steps, and is therefore shown before any data specific to the WI is sent to the backends of the Wallet Provider. The privacy notice is for information only and is not accepted, as the processing is not based on consent. The wallet activation only continues once the user accepted the terms of use. See [Terms of Use and Privacy Notice](#terms-of-use-and-privacy-notice) for details. |
| 008 | The WI registers at the MDVM, proofing the security posture of the user device and the wallet app towards the Wallet Provider and establishing a persistent, hardware-backed cryptographic key pair for authentication towards the Wallet Provider. The MDVM creates an account for the WI and issues an initial token attesting the public key. See the [Android flow](../06-mdvm/02-mdvm-android.md#mdvm-registration) and [iOS flow](../06-mdvm/02-mdvm-ios.md#mdvm-registration) of the MDVM registration for details. |
| 009 | The WI registers at the WPB using the public key and the token received from the MDVM, establishing a persistent account with the WPB. The WPB returns the *wpb_wi_revocation_code* for the wallet revocation set up in step 012. See [Wallet Registration](../04-wallet-provider-backend/01-wallet-provider-backend.md#421-create-account) for details. |
| 010 | The WI asks the user to opt in to push notifications, which are used to notify about a wallet revocation, and to trigger the [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking). Push notifications are strictly opt-in, as they introduce a dependency on Google/Apple infrastructure and expose metadata to the Mobile Platform Provider (MPP). If the user declines, the WI still detects a revocation through the regular renewal of the *mdvm_token*, which the MDVM rejects for a revoked account (see [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking)), losing only the proactive, out-of-session signal. |
| 011 | If the user opted in, the WI retrieves an *mpp_registration_token* from the MPP's push notification service and registers it at the Push Notification Service (PNS), see [Create Account](../07-push-notification-service/01-push-notification-service.md#721-create-update-and-delete-account) for details. The WI stores the timestamp of the registration locally. |
| 012 | The WI sets up the [user-initiated wallet revocation](13-wallet-revocation.md#wallet-revocation-by-the-user): it introduces the user to the wallet revocation and asks the user to store the *wpb_wi_revocation_code* received in step 009, by copying it to the clipboard or sharing it through the share sheet of the mobile operating system. The WI only lets the user proceed once the user chose at least one of these options. See [Revocation Setup](13-wallet-revocation.md#revocation-setup) for details. |

<!-- RO modification: step 002 "initialize RASP SDK" removed from the diagram and the table, the RO solution for local runtime protection being to be decided; the following steps are renumbered and the step references in 009 and 012 updated; in step 012, the revocation code is stored by clipboard or share sheet instead of PDF and password manager, following the RO decision in 3.1.3 Wallet Revocation; the colour macro `$DEWallet` is renamed to `$default`. -->

## Subsequent Start-up

This section described the data flow of subsequent start-ups of the Wallet Instance in a sequence diagram and a more detailed table. *Artifacts in italics* are further explained in the [data register](../02-architecture/02-data-register.md) chapter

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
!$default = black

title
  Subsequent Start-ups

  <font color=$details>$details</font> sequence numbers for steps detailed in other diagrams
  solid line arrows represent technical functionality, dotted line arrows represent non-technical/user functionality
end title

autonumber "<b>(000)"

participant user as "User"
participant wi as "Wallet Instance / App (WI)"
participant ffs as "Feature Flag Service (FFS)"
participant mdvm as "Mobile Device Vulnerability Management (MDVM)"
participant pns as "Push Notification Service (PNS)"

user --> wi : open wallet

opt no feature flags stored or last fetch older than 24 hours
  wi <-> ffs : fetch feature flags
end
wi -> wi : check minimum app version

wi -> wi : check platform authenticator setup
wi -> wi : check local data decryption with //wi_data_enc_symk//

wi -> wi : check //wi_self_lock_flag//

color($details)
opt //wi_revocation_check_flag// is set
  wi <-> mdvm : renewal of //mdvm_token//
end
opt last renewal of //mdvm_token// older than one month
  wi <-> mdvm : renewal of //mdvm_token//
end
opt user opted in to push notifications and last renewal older than one month
  wi <-> pns : renewal of //mpp_registration_token//
end
@enduml
```

### Detailed Description

| No  | Description |
|-----|-------------|
| 001 | The user opens/launches the Wallet Instance / App. |
| 002 | The WI checks the locally stored timestamp of the last successful fetch of the [feature flags](#feature-flags). If no feature flags are stored or the last fetch is older than 24 hours, the WI fetches the feature flags from the FFS and stores them locally. |
| 003 | The WI compares its app version with the `minimum_app_version` provided by the feature flags. If the app version is lower, the WI blocks further use and directs the user to the app store to update the app. As the WI stores the feature flags unencrypted, it can evaluate them before the platform authenticator check. |
| 004 - 005 | The WI checks that the platform authenticator of the operating system (Android/iOS) is set-up for device unlock. The check does not actually trigger the user to perform the authentication, as the user previously authenticated when unlocking the device. If the platform authenticator was reset and local data decryption with *wi_data_enc_symk* fails, the WI instructs the user to set-up the wallet again. |
| 006 | The WI checks whether *wi_self_lock_flag* is set, i.e. whether the WI confirmed a revocation, but the user did not yet acknowledge it, e.g. because the WI confirmed the revocation in the background. If it is set, the WI blocks any further use and continues with step 006 of the [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking): it completes the deletion of local data, shows the revocation message and resets itself after the user acknowledged it. The WI checks *wi_self_lock_flag* after the platform authenticator, as without the platform authenticator the WI has to be set up again anyway. |
| 007 | The WI checks whether *wi_revocation_check_flag* is set, i.e. whether the WI received a revocation push notification but could not confirm the revocation in the background, see [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking). If it is set, the WI blocks any further use and renews the *mdvm_token* ([Android](../06-mdvm/02-mdvm-android.md#renewal-of-mdvm-token) or [iOS](../06-mdvm/02-mdvm-ios.md#renewal-of-mdvm-token)), even if the current *mdvm_token* is still valid. If the MDVM rejects the renewal with the REVOKED error, the WI self-locks and continues with step 005 of the [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking). If the renewal succeeds, the WI is not revoked, clears *wi_revocation_check_flag* and continues the start-up. If the MDVM does not answer conclusively, e.g. because the device is offline or the MDVM responds with a server error, *wi_revocation_check_flag* remains set and the WI keeps blocking its use: it asks the user to connect to the internet to verify the status of the wallet and repeats the renewal, e.g. when the user retries or the app returns to the foreground. As only a revocation push notification sets *wi_revocation_check_flag*, the WI is most likely revoked, and the block prevents the use of a revoked WI while offline. The block deletes no data and is lifted by a successful renewal, as the WI only self-locks upon the explicit REVOKED error. |
| 008 | The WI checks the timestamp of the last successful renewal of its *mdvm_token* ([Android](../06-mdvm/02-mdvm-android.md#renewal-of-mdvm-token) or [iOS](../06-mdvm/02-mdvm-ios.md#renewal-of-mdvm-token)). If the last renewal is older than one month, the WI renews the *mdvm_token*, even though no operation requires it at this point in time. This keeps the last-seen timestamp at the MDVM up-to-date, which is the basis for the retention-based [backend deletion](14-wallet-deletion.md#backend-deletion), and it bounds the time until a revocation is detected for users that did not opt in to push notifications, see [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking). Independent of this interval, the WI renews the *mdvm_token* whenever an operation towards a backend requires a valid one. |
| 009 | If the user opted in to push notifications during the [initial start-up](#initial-start-up), the WI checks the locally stored timestamp of the last [Update Account](../07-push-notification-service/01-push-notification-service.md#721-create-update-and-delete-account) operation. If the last registration is older than one month, the WI fetches the current *mpp_registration_token* from the MPP and updates it at the Push Notification Service (PNS), updating the timestamp on both sides. The monthly interval avoids calling the MPP and the PNS on every start-up, while ensuring that the *mpp_registration_token* stored at the PNS does not become stale, which would render push notifications undeliverable. |

<!-- RO modification: step 002 "initialize RASP SDK" removed from the diagram and the table, the RO solution for local runtime protection being to be decided; the following steps are renumbered; the colour macro `$DEWallet` is renamed to `$default`. -->

## Platform Authenticator

The Platform Authenticator is the user authentication mechanism provided by the mobile operating system to unlock the device. On Android, this covers biometrics (fingerprint, face) as well as the knowledge factor (PIN, pattern, password). On iOS, this covers Touch ID, Face ID and the device passcode.

The WI relies on the Platform Authenticator for binding local keys and data to the user. Cryptographic keys generated in the hardware-backed keystore ([Android Keystore](https://developer.android.com/privacy-and-security/keystore), [iOS Keychain](https://developer.apple.com/documentation/security/keychain-services)/[Secure Enclave](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/web)) are configured such that they can only be used while the Platform Authenticator is set up, and are destroyed by the operating system when the user removes it. The WI does not prompt the user to authenticate against the Platform Authenticator during app launch as the device unlock that preceded opening the app is sufficient. Explicit user authentication is requested for certain operations, such as EAA keybinding.

## Encryption at Rest

The Wallet Instance uses the Hardware-backed KeyStore (HKS) to store cryptographic keys, but stores non-cryptographic, sensitive assets in the app context of the user's device. To protect the integrity and confidentiality of this data, the WI stores data encrypted by a key in the WI's hardware-backed keystore (HKS). This is to ensure that this data is not stored unencrypted in backups of the device and that this data is not accessible unencrypted when the wallet app is not active. The key *wi_data_enc_symk* is generated during the very first wallet start-up and is used throughout the WI's lifecycle for encryption of all local data assets. The key is bound to the Platform Authenticator, thus the data encryption is tied to the user authentication of the device, but the user is not prompted for authentication during app launch. If the Platform Authenticator is removed, the *wi_data_enc_symk* is destroyed and the WI becomes inaccessible. The lifecycle and algorithm for *wi_data_enc_symk* is specified in the [cryptography chapter](../02-architecture/03-cryptography.md#232-cryptographic-key-algorithms-and-lifecycle). Sensitive assets that are stored long-term encrypted in the Wallet Instance are labeled as "LE" in the Wallet Instance (WI) column of the data register. Examples for these sensitive assets are PID credentials (*pp_pid_credential*) and associated metadata, as well as the transaction history.

The WI stores the *wi_revocation_check_flag*, *wi_self_lock_flag* and the [feature flags](#feature-flags) unencrypted (labeled as "L"). The WI checks feature flags before local encryption keys are used and the WI accesses them in the background upon a revocation push notification, while *wi_data_enc_symk* may not be accessible, see [Wallet Instance self-locking](13-wallet-revocation.md#wallet-instance-self-locking).

### Android

On Android, *wi_data_enc_symk* is an AES-256-GCM key generated in the Android Keystore, in StrongBox if the device has one and in the Trusted Execution Environment (TEE) otherwise. The WI rejects and deletes the key if the Android Keystore reports that it is not stored in secure hardware. The key is bound to the Platform Authenticator via [`KeyGenParameterSpec.Builder`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder) with [`setUserAuthenticationRequired()`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder#setUserAuthenticationRequired(boolean)) to require the user authentication against the Platform Authenticator before the key can be used and [`setUserAuthenticationParameters()`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder#setUserAuthenticationParameters(int,%20int)) to accept both biometrics ([`AUTH_BIOMETRIC_STRONG`](https://developer.android.com/reference/android/security/keystore/KeyProperties#AUTH_BIOMETRIC_STRONG)) and knowledge factor ([`AUTH_DEVICE_CREDENTIAL`](https://developer.android.com/reference/android/security/keystore/KeyProperties#AUTH_DEVICE_CREDENTIAL), i.e. PIN/pattern/password) for the Platform Authenticator. Additionally, a 4-hour authentication validity window is set to enforce a fresh user authentication after the timeout.

The WI uses two encrypted stores:

- **Encrypted preferences**: The WI stores settings and small values in [EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences), with *wi_data_enc_symk* as the master key. *wi_data_enc_symk* encrypts the [Tink](https://developers.google.com/tink) keysets that encrypt the preferences. The keys of the preferences are encrypted with AES-256-SIV, a deterministic scheme, so the WI can still look up a preference by its encrypted key. The values are encrypted with AES-256-GCM.
- **Encrypted database**: The WI stores credentials such as *pp_pid_credential* and their metadata, the key metadata of the Android Keystore Secure Area, and the transaction history in a [SQLCipher for Android](https://www.zetetic.net/sqlcipher/sqlcipher-for-android/) database. The database file is in the app's no-backup directory. SQLCipher 4 encrypts each database page with AES-256-CBC using a random IV per page and authenticates it with HMAC-SHA512 (encrypt-then-MAC). SQLCipher derives the database key from a 256-bit random passphrase with PBKDF2-HMAC-SHA512 (256,000 iterations). The WI generates this passphrase with `SecureRandom` on first use and stores it in the encrypted preferences, so *wi_data_enc_symk* protects it.

### iOS

On iOS, *wi_data_enc_symk* is generated in the iOS Keychain with the accessibility attribute [`kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly`](https://developer.apple.com/documentation/security/ksecattraccessiblewhenpasscodesetthisdeviceonly). This ensures that the key only becomes available after the device has been unlocked at least once since boot and is bound to a device that has a passcode/biometric set up. If the user removes the Platform Authenticator, the key is deleted by the operating system ("Disabling the device passcode causes all items in this class to be deleted."). It also ensures the key is excluded from iCloud Keychain and device backups, so the encrypted data cannot be restored on a different device. Unlike Android, iOS does not expose a per-key authentication validity window, the OS treats the device unlock as sufficient authentication for the lifetime of the session.

For the data encryption, the WI uses the Keychain directly with the given accessibility flag.

## Terms of Use and Privacy Notice

The use of the WI requires the user to accept the terms of use during the [initial start-up](#initial-start-up), before the WI registers at the backends of the Wallet Provider. The privacy notice is shown for information only. The Wallet Provider publishes the terms of use and the privacy notice, which the WI shows as a webview. Their addresses will be added to this section once the Wallet Provider has published them.

## Feature Flags

Feature flags let the Wallet Provider change the configuration of all Wallet Instances without an app release.

The WI uses a static API key per platform and environment, compiled into the app. It is not a secret and does not identify the WI or the user, so all WIs of a platform and environment receive the same feature flags. Unlike the responses of the other backends of the Wallet Provider, the response of the FFS is only protected by TLS without CA pinning. Hence, feature flags must not be used to switch off security controls of the WI.

If a fetch fails, the WI uses the stored configuration values and the built-in default for any flag without a value. The values are not confidential and not security-relevant, as the MDVM enforces the minimum app version independently, so the WI stores them unencrypted. This lets it check the minimum app version before the platform authenticator check and before *wi_data_enc_symk* exists.

## Wallet Invocation

Relying Parties and EAA Providers invoke the Wallet Instance with [custom URL schemes](#custom-url-schemes) or [claimed HTTPS URIs](#claimed-https-uris), either through a link on the same device or through a QR code scanned by the WI in cross-device flows. The WI registers the following URIs with the operating system:

| URI                                     | Type              | Message                                     | Flow                                                                                                               | Specification                                                                                                                                                 |
|-----------------------------------------|-------------------|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `eu-eaap://`                            | Custom URL scheme | Authorization Request                       | [Remote PID presentation](22-remote-pid-presentation.md), [Remote EAA presentation](32-remote-eaa-presentation.md) | [ETSI TS 119 472-2](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947202/)                                                                             |
| `haip-vp://`                            | Custom URL scheme | Authorization Request                       | [Remote PID presentation](22-remote-pid-presentation.md), [Remote EAA presentation](32-remote-eaa-presentation.md) | [OpenID HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html#name-openid-for-verifiable-presentations-via-redirects) |
| `openid4vp://`                          | Custom URL scheme | Authorization Request                       | [Remote PID presentation](22-remote-pid-presentation.md), [Remote EAA presentation](32-remote-eaa-presentation.md) | [OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-wallet-invocation)                                                   |
| `https://ro-wallet.example/presentation` | Claimed HTTPS URI | Authorization Request                       | [Remote PID presentation](22-remote-pid-presentation.md), [Remote EAA presentation](32-remote-eaa-presentation.md) | [OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-wallet-invocation)                                                   |
| `eu-eaa-offer://`                       | Custom URL scheme | Credential Offer                            | [EAA issuance](31-eaa-issuance.md)                                                                                 | [ETSI TS 119 472-3](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947203/)                                                                             |
| `haip-vci://`                           | Custom URL scheme | Credential Offer                            | [EAA issuance](31-eaa-issuance.md)                                                                                 | [OpenID HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html#name-credential-offer)                                  |
| `openid-credential-offer://`            | Custom URL scheme | Credential Offer                            | [EAA issuance](31-eaa-issuance.md)                                                                                 | [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-offer)                                             |
| `https://ro-wallet.example/credential-offer` | Claimed HTTPS URI | Credential Offer                            | [EAA issuance](31-eaa-issuance.md)                                                                                 | [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-offer)                                             |
| `https://ro-wallet.example/authorization` | Claimed HTTPS URI | Authorization Response (*wpb_redirect_uri*) | [EAA issuance](31-eaa-issuance.md)                                                                                 | [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252#section-7.2)                                                                                                |

The WI processes a message independently of the URI it arrives through: it passes every OpenID4VP Authorization Request to the presentation flow and every Credential Offer to the issuance flow.

Invocation via the W3C [Digital Credentials API](https://www.w3.org/TR/digital-credentials/), as specified in [Annex A of OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-openid4vp-over-the-digital-), is not yet supported.

### Custom URL Schemes

The WI registers the custom URL schemes via Android intent filters and iOS `CFBundleURLTypes`. As the schemes are standardized, Relying Parties and EAA Providers can use them without addressing a specific wallet.

Custom URL schemes are not exclusive to a single app, as any app can register the same scheme. On Android, the user selects the app from a [disambiguation dialog](https://developer.android.com/training/app-links) if multiple apps handle the same scheme, or the system opens the app the user previously chose as default. On iOS, the user is not asked which app to open: if multiple apps register the same scheme, [the app the system targets is undefined](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app). As other wallets register the same standardized schemes, a link may therefore open a different wallet than the WI on both platforms. Consequently, the WI does not derive any trust from the invocation itself, but authenticates the Relying Party with the signed Authorization Request and the EAA Provider with its signed metadata. For the same reason, the redirect back to the WI after the user authorization during [EAA issuance](31-eaa-issuance.md) uses a [claimed HTTPS URI](#claimed-https-uris) instead of a custom URL scheme.

### Claimed HTTPS URIs

The WI claims HTTPS URIs on a domain of the Wallet Provider, shown in this document as the placeholder `ro-wallet.example` until the domain is decided, as described in [Section 7.2 of RFC 8252](https://www.rfc-editor.org/rfc/rfc8252#section-7.2), realized via Android [App Links](https://developer.android.com/training/app-links) and iOS [Universal Links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app). The domain also serves other web content, so the WI claims only the URIs listed in the [overview](#wallet-invocation), and every other URL on the domain keeps opening in the browser

Unlike custom URL schemes, claimed HTTPS URIs are exclusive to the WI: the operating system opens an app for them only after verifying that the domain authorizes that app, using a Digital Asset Links file at `/.well-known/assetlinks.json` on Android and an Apple App Site Association file at `/.well-known/apple-app-site-association` on iOS. On Android, the file names both the app's package and its signing certificate. If the WI is not installed, the URL opens in the browser instead and helps the user to install the app.

The WI sets the *wpb_redirect_uri* itself, so the Authorization Response of the EAA issuance is always delivered through the claimed HTTPS URI. The [PID issuance](21-pid-issuance.md) does not rely on it, as the WI handles the redirects of the PID Provider itself and reads the Authorization Response directly, without the browser. Credential Offers and Authorization Requests can only use the claimed HTTPS URIs if the EAA Provider or Relying Party addresses this wallet specifically; generic ones keep using the custom URL schemes. A claimed HTTPS URI guarantees which app receives a link, not who created it, so the WI does not derive any trust from these invocations either.