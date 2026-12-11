# 9.1 User Flow Diagrams
<!-- RO modification: 9.1 User Flow Diagrams, renumbered from 9.2 -->

## Introduction

This publication aims to provide insight into the user journey when using the wallet. This will be done with the help of user flows, which are divided into four sections of the wallet app:
<!-- RO modification: "five sections" changed to "four sections"; the German "Set eID Card PIN" flow is removed, because the RO Wallet onboards with the Romanian electronic identity card (CEI) and does not offer setting the card PIN in the app. -->

- App Onboarding (Wallet Activation)
- PID Issuance
- PID Inspection
- PID Presentation

The focus here is on the Digital Identity (PID) and its use under ideal conditions (happy path).

For reasons of clarity and ease of understanding in this documentation, *error cases* and the execution of *edge cases* have deliberately *not been included* in the user flow diagrams.
These will be added to the UI documentation in the future.

In order to explain the user journey, an abstract form of a storyboard was used. This storyboard is divided into four lanes (see Fig. 1):

1. Sub-Phases
2. User Flow
3. UI/UX Description
4. Security and Regulation Notes

This provides the opportunity to clearly explain the user flow of the app while highlighting the individual aspects regarding UI/UX decisions and security/regulatory guidelines.

Descriptions of the individual lanes are provided using this graphic (see Fig. 1).

![Descriptions of the individual lanes](02-description-per-lane.png "Descriptions of the individual lanes in the adapted story board")

Fig. 1: Descriptions of the individual lanes in the adapted story board
<!-- RO modification: the German figure refers to the German OpenCoDE platform ("references in open code"); the RO documentation is published on GitHub, so the wording was changed to "through references". -->

The following graphic explains how to read these illustrations (see Fig. 2).

![How to read the story board](02-how-to-read-the-story-board.png "How to read the story board")

Fig. 2: How to read the story boards.

In addition, the following elements are used (see Fig. 3)

![Legend](02-legend.png "Legend")

Fig. 3: Legend with overview of the elements used

## Overview of the Wallet Screen Structure

Before providing details on the individual user flows, Figure 4 serves to provide an overview and show the connections between the individual user flows within the entire app.

When the app is opened, the classic onboarding screens are displayed to provide details about the wallet. The user can then initiate the issuance of the Digital Identity (PID) via the home screen. The decisive factor here is whether the user has a Romanian electronic identity card (CEI) and knows the 4-digit PIN associated with the authentication certificate stored on the CEI. If this is the case, the user can issue the PID directly.

If the user does not have a CEI or has forgotten this 4-digit PIN, the PID cannot be created in the app. The user is informed about this and referred to a persons' records office.
<!-- RO modification: the German fork "eID card PIN set / not set" with setting the eID card PIN in the app is replaced by the RO fork "CEI available and 4-digit PIN known / no CEI or PIN forgotten", as designed in the Romanian Figma. -->

Once this has been done successfully, the user can view the details of the PID and see further information via three sub-pages on personal data, information on the PID issuer, and the list of activities that have been carried out with the PID.

The PID presentation is not listed here because it is initiated outside the wallet flow.

![Wallet Screen Structure](02-app-screen-structure.png "Wallet Screen Structure")
Fig. 4: Wallet Screen Structure
<!-- RO modification: diagram adapted (02-app-screen-structure.png): the "Set eID Card PIN" branch is replaced by the referral to a persons' records office when no CEI is available or the 4-digit PIN is forgotten. -->

## Description of the App Onboarding Flow

The first storyboard describes the app onboarding process. This refers to the state where the app is opened and provides the user with initial information about the app and its features.

![App Onboarding User Flow](02-app-onboarding.png "App Onboarding User Flow")
<!-- RO modification: the German figure refers to the German OpenCoDE platform ("can be found in Open Code under [1]"); changed to "can be found under [1]". Three intro screens instead of four, as designed in the Romanian Figma; the rest of the user flow is unchanged. -->

### References regarding security and regulations for specific screens

[1] The use of the smartphone's unlock mechanism (platform authenticator) as a protective mechanism for the wallet. Link: [Platform Authenticator](../03-data-flows/11-wallet-activation.md#platform-authenticator)

## Description of the PID Issuance Flow

This storyboard describes the process for storing the Digital Identity (PID). To do this, the user must have a Romanian electronic identity card (CEI) and know the 4-digit PIN associated with the authentication certificate stored on the CEI. The 6-digit PIN of the signing certificate on the CEI is not used. After entering the 6-digit CAN (Card Access Number) printed on the front of the CEI and the 4-digit PIN, the CEI must be read via the smartphone's NFC interface; the data read from the card is verified by the eID Server. The user then sees the PID that will be added and its issuer. A so-called identity PIN must then be set, and the user has successfully created their PID.

The corresponding identity PIN, which was set by the user, is the input that the user will use in the future to confirm the presentation of their PID.
<!-- RO modification: ID card and AusweisApp2-based eID flow replaced by reading the CEI over NFC (CAN and 4-digit PIN entry, verification by the eID Server); PID preview screen added as designed in the Romanian Figma; "wallet PIN" renamed to "identity PIN" to match the term used in the RO Wallet screens. -->

![PID Issuance Flow](02-pid-issuance.png "PID Issuance Flow - Happy Path")
<!-- RO modification: diagram adapted (02-pid-issuance.png: the edge case "Set eID Card PIN" is replaced by the referral to a persons' records office; CAN entry and PID preview screens added; "wallet PIN" renamed to "identity PIN"; descriptions adapted to the CEI). -->

### References regarding security and regulations for specific screens

[2] Reference to the user's required consent for the issuance of the PID
Link: [Consent Issue PID](../03-data-flows/21-pid-issuance.md#sequence-diagram)

<!-- RO modification: German reference [3] (scanning the ID card only once, AusweisApp2-based eID flow) deleted; the CEI is read through the eID Server. -->

[4] Reference to the eID flow during PID issuance.
Link: [eID Flow](../03-data-flows/21-pid-issuance.md#sequence-diagram)

[5] Reference on setting up an identity PIN for PID issuance.
Link: [Set up Identity PIN](../03-data-flows/21-pid-issuance.md#sequence-diagram)

<!-- RO modification: German chapter "Description of the eID Card PIN Set Up Flow" deleted; setting the card PIN with a PIN letter and transport PIN is specific to the German eID card, the RO Wallet has no PIN set-up flow. -->

## Description of the PID Inspection Flow

After the user has issued the Digital Identity (PID), they can view the details. This includes not only the stored personal data, but also information about the issuer of the PID and an overview of the activities where the PID has already been used.

![Detailed view of the stored data for the PID](02-pid-inspection.png "Detailed view of the stored data for the PID")

### References regarding security and regulations for specific screens

[6] Reference to the requirement to be able to report a problem.
Link: [Report a Problem](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401183#sct_1)
<!-- RO modification: link to the German architecture concept replaced by the corresponding page of the RO Wallet Blueprint. -->

[7] Reference to the requirement to be able to request the deletion of data.
Link: [Request Data Deletion](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401183#sct_1)

## Description of the PID Presentation Flow

With the issuance of the Digital Identity (PID), the user is now able to present it to services for identification purposes, for example.
The user can start this process via the service. Because the user wants to open a bank account with the service, for example, they are asked to identify themselves to the service with their wallet and PID. The user is redirected from the service page to the wallet app, where they must enter the identity PIN to confirm the release of the PID and then see that they have successfully identified themselves.
<!-- RO modification: "wallet PIN" renamed to "identity PIN" to match the term used in the RO Wallet screens. -->

The user flow displayed only takes into account interactions in the context of same device flows.
![PID presentation](02-pid-presentation.png "PID Presentation")
<!-- RO modification: diagram adapted (02-pid-presentation.png): "wallet PIN" renamed to "identity PIN"; the reference to "Open Code" in the security and regulation note was removed. -->

### References regarding security and regulations for specific screens

[8] Reference to the PID presentation flow.
Link: [PID Presentation](../03-data-flows/22-remote-pid-presentation.md#sequence-diagram)
