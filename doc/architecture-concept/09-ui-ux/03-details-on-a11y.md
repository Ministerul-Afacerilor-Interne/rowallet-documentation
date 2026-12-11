# 9.2 Accessibility
<!-- RO modification: 9.2 Accessibility, renumbered from 9.3 -->

## Accessibility Requirements
<!-- RO modification: German legal framework (BITV 2.0, BFIT) replaced by the Romanian legal framework (OUG 112/2018 approved by Law no. 90/2019, transposing Directive (EU) 2016/2102). -->

In Romania, public sector bodies are subject to legal requirements regarding the implementation of digital accessibility.

The following overview outlines the applicable accessibility requirements set out in Government Emergency Ordinance No. 112/2018 (OUG 112/2018) on the accessibility of websites and mobile applications of public sector bodies, approved by Law No. 90/2019, which transposes Directive (EU) 2016/2102 into Romanian legislation.

| Subject of the Audit                                          | ETSI EN 301 549    | Additional Requirements in Accordance with OUG 112/2018                                                                                                                                                                                                                                                  |
|:--------------------------------------------------------------|:-------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Website of a public sector body, including its mobile version | Annex A, Table A.1 | Accessibility statement, including a feedback mechanism, in accordance with Article 6 of OUG 112/2018 and based on the EU model accessibility statement established by Commission Implementing Decision (EU) 2018/1523. The statement must be published in accordance with the applicable publication requirements set out in Article 6 of OUG 112/2018. |
| Mobile application of a public sector body                    | Annex A, Table A.2 | Accessibility statement, including a feedback mechanism, in accordance with Article 6 of OUG 112/2018 and based on the EU model accessibility statement established by Commission Implementing Decision (EU) 2018/1523. The statement must be published in accordance with the applicable publication requirements set out in Article 6 of OUG 112/2018. |

<!-- RO modification: Removed in RO Wallet – the German BITV 2.0 requirements "Explanations in German Sign Language and easy read (§ 4)" and "Highest possible level of accessibility (§ 3 para. 4)", as well as the BITV 2.0 paragraph references and the "required for each operating system" qualifier, have no confirmed equivalent in OUG 112/2018 – ADR-002, ADR-007 (D11 applied by analogy). -->

Compliance with the accessibility requirements set out in OUG 112/2018 is monitored by the [Romanian Authority for Digitalization](https://www.adr.gov.ro/) (Autoritatea pentru Digitalizarea României, ADR). The technical assessment criteria are based on the applicable requirements of the harmonised European standard EN 301 549 (see the table above).
<!-- RO modification: reference to the guide of the German Federal Supervisory Authority (BFIT) replaced by the Romanian monitoring authority; no Romanian equivalent of the BFIT guide is named until confirmed. -->

Since the RO Wallet app is a mobile application provided by a public sector body (Wallet Provider: MAI, through DGCTI), it is subject to the accessibility requirements set out in OUG 112/2018, which transposes Directive (EU) 2016/2102 into Romanian legislation.
<!-- RO modification: "national EUDI Wallet app" replaced by "RO Wallet app"; Wallet Provider named. -->

In this context, the following points, among others, should be taken into account.

For further reference, links to relevant information, for example on implementation for the Android operating system, are provided below:

- **Contrast** - [Accessibility designing – Material Design 3](https://m3.material.io/foundations/designing/color-contrast) &[ Color contrast - Android Accessibility Help](https://support.google.com/accessibility/android/answer/7158390?hl=en)
    - Text and interface elements meet contrast ratio
- **Touch Target Size** - [Accessibility overview – Material Design 3](https://m3.material.io/foundations/overview/assistive-technology)
    - Interactive areas are no smaller than 48x48 dp and have sufficient spacing to prevent mis-taps
- **Content Description** - [Make apps more accessible  |  App quality  |  Android Developers](https://developer.android.com/guide/topics/ui/accessibility/apps)
    - Text Label for form elements
    - Images MUST have a content Description unless they are decorative or redundant
    - Image Button controls MUST have a content Description.
- **Focus**, e.g. [Handle input method visibility  |  Views  |  Android Developers](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility)
    - visible indication on each element
- **Focusable**
    - Interactive elements need to be focusable
    -  Focus moves in a logical sequence ([Modify traversal order  |  Jetpack Compose  |  Android Developers](https://developer.android.com/develop/ui/compose/accessibility/traversal)) and provides visible indication on each element
    - Modal dialogs MUST trap keyboard and screen reader focus and MUST prevent focus of the grayed-out content.
- **Notifying Users of Changes**
    - TalkBack (Voice Over System of Android) users MUST be notified of dynamic content changes either through spoken accessibility announcements OR focus management.
- **Name, Role, Value** (e.g. toggle state) of elements
- **Audio & Video**
    - Captions and transcripts are available
- **Dynamic content** updates are announced to assistive technologies
- **Hidden elements** are removed from accessibility trees unless needed; overlays are properly managed
- **Responsiveness**: The interface remains functional and visually consistent in both **portrait and landscape orientations**

## Presentation of the User Flow; Description for Visually Impaired Users
<!-- RO modification: the German screen description documents (German and English PDFs) are replaced by an RO screen description based on the Romanian Figma (English version), because the RO Wallet screens are RO copies that do not match the German screens. The RO document is available in English only, like the rest of the documentation; "PID issuance" refers to adding the Digital Identity (PID) to the RO Wallet with the Romanian electronic identity card (CEI). -->

To illustrate the sequence of a “happy path” for PID issuance, a link to a document is provided here that allows people with visual impairments to follow along.

This screen sequence does not yet meet all accessibility requirements and is intended solely to illustrate the step-by-step process for PID issuance.

The document is available in English at the following link:

[English version](03-EUDI-Wallet-Screen-Description-A11y-english.pdf)

**Note**: These screens in the document do not represent the final design version of the app. They only illustrate the process of creating a PID using the selected high-fidelity screens.

## Strategy on Ensuring Accessibility

In product development, it is equally crucial to consider accessibility as an integral part of user-friendliness. Standards such as the [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) (Web Content Accessibility Guidelines) and [ETSI EN 301 549](https://www.etsi.org/human-factors-accessibility/en-301-549-v3-the-harmonized-european-standard-for-ict-accessibility) , which specifically addresses the accessibility of interactive systems, are taken into account.

However, the strategy is not solely to achieve accessibility by adhering to the standards.

Overall, the following approach is therefore planned:

- Internal expert assessment of compliance with accessibility criteria according to the required standards, in close coordination with the developers
- Consultation with external experts in the field of accessibility and relevant associations
- Conducting user studies with people with various disabilities to achieve continuous improvement of the user experience
- When designing the screens, accessibility considerations are taken into account from the outset

The goal is not merely to comply with regulatory accessibility criteria, but to achieve a high level of user-friendliness in accessibility. This is why particular emphasis is placed on conducting user studies with people with disabilities.

<!-- RO modification: Removed in RO Wallet – the statement "Discussions with associations and a small-scale user study have already taken place." refers to the German project and is not confirmed for the RO Wallet. -->

## Relationship between EN 301 549, OUG 112/2018 and WCAG
<!-- RO modification: original title "The relationship between the EN Standard, BITV 2.0 and the WCAG"; content adapted to the Romanian legal framework. -->

OUG 112/2018, approved by Law no. 90/2019, transposes Directive (EU) 2016/2102 into Romanian law. Like the Directive, it does not describe the standard for the accessible design of websites and mobile applications in detail, but refers to the harmonized standards published in the Official Journal of the European Union, including EN 301 549, version V3.2.1 (Commission Implementing Decision (EU) 2021/1339).

Due to this reference to EN 301 549, as well as the WCAG success criteria cited in Chapter 9 of EN 301 549, many other accessibility requirements have also become relevant (see above).
