# Everywhere Mod Ecosystem and Acceptable Use Policy

This document sets forth the licensing architecture, brand boundaries, security and content standards, platform integrity requirements, and enforcement terms governing mods developed for or distributed within the **Everywhere** (`Sylinko/Everywhere`) ecosystem.

## 1. Scope and Legal Effect

1. **Ecosystem and Distribution Terms**: This Policy operates as the governing acceptable use, repository submission, cryptographic verification, and distribution policy for official or curated Everywhere mod repositories, official indexes, and trust designations operated by **Sylinko Inc.** ("Sylinko").
2. **Relationship to Open-Source Licenses**: This Policy is maintained separately from the verbatim open-source software licenses applicable to code in `Sylinko/Everywhere` and `Sylinko/skills`. It does not modify the text of the GNU Affero General Public License v3.0 (`AGPL-3.0-only`) or the Apache License, Version 2.0 (`Apache-2.0`).
3. **Relationship to the Mod Interface Additional Permission**: Technical interface compliance under Section 6 (Platform Integrity and Security Boundaries) defines the scope boundary of the Mod Interface Additional Permission granted under Section 7 of GNU AGPLv3 (published in `EXCEPTIONS` at the root of the `Sylinko/Everywhere` repository). A mod that exceeds that technical boundary falls outside the scope of the Additional Permission.

## 2. Licensing Architecture and Brand Rights

1. **Modding SDK, Contracts, and Skills (`Apache-2.0`)**:
   - `Everywhere.Versioning`, `Everywhere.Modding.Abstractions`, `Everywhere.Modding.Packaging`, `Everywhere.Modding.Sdk`, the sample mod (`Everywhere.Mods.Sample`), and the `Sylinko/skills` knowledge base (`everywhere`, `everywhere-mod`) are licensed under the **Apache License, Version 2.0 (`Apache-2.0`)**.
2. **Everywhere Host and First-Party Mods (`AGPL-3.0-only` + Commercial Licensing)**:
   - The Everywhere host application (`Everywhere.Core` and platform host projects) and official first-party mods published by Sylinko (such as `everywhere.everything` and `everywhere.themes`) are licensed under **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**, with separate commercial licensing available from Sylinko Inc. (`contact@sylinko.com`; see `LICENSE-COMMERCIAL.md` at the root of `Sylinko/Everywhere`).
3. **Independent Third-Party Mods (Mod Interface Additional Permission)**:
   - Subject to the Mod Interface Additional Permission granted under Section 7 of GNU AGPLv3, an independent third-party mod that interacts with Everywhere solely through documented public mod loading and host service interfaces, does not modify or redistribute the Everywhere host itself, and respects Section 6 of this Policy may be distributed under **any license selected by its author** (including `Apache-2.0`, `MIT`, `GPL-3.0`, or proprietary/commercial terms).
   - Authors must declare their chosen license accurately via `<EverywhereModLicense>` and, where applicable, bundle the license text and third-party attribution notices via `<EverywhereModLicenseFile>` and `ThirdPartyFiles`.
4. **Brand Identity and Reserved Visual Artwork (`All Rights Reserved`)**:
   - The brand name **Sylinko**, the official product identity of **Everywhere** as published by Sylinko Inc., and the original logos, application icons, banners, and visual artwork enumerated in `TRADEMARK.md` at the root of `Sylinko/Everywhere` are **All Rights Reserved** by Sylinko Inc.
   - No open-source code license grants permission to reuse those reserved artwork assets or present a third-party mod or fork in a way that implies official origin, affiliation, or endorsement by Sylinko Inc.

## 3. Security, Privacy, and Transparency Requirements

1. **Prohibited Malicious Functionality**: Mods must not contain, deliver, or facilitate malware, trojans, backdoors, keyloggers, credential, token, cookie, or wallet exfiltration, ransomware, unauthorized cryptocurrency mining, spyware, denial-of-service routines, or code designed to destabilize user systems.
2. **Reviewability and Undeclared Payloads**: Mods submitted to official or curated repositories must not employ malicious obfuscation, packing, encrypted payloads, anti-analysis techniques, or silent downloading and execution of undeclared binaries or scripts.
3. **Capability and Telemetry Disclosure**:
   - Whenever a mod accesses local files outside its assigned `DataDirectory`, launches external processes, performs outbound network communication, or observes system input or screen state, its README and permission metadata must accurately disclose those behaviors and their purpose.
   - Any analytics or telemetry collection must be strictly opt-in, disabled by default, and transparently documented.

## 4. Content Compliance Requirements

Mods developed for distribution through official or community Everywhere indexes must not contain, generate, link to, or promote:
- Sexually explicit or pornographic material (NSFW), or any form of child sexual exploitation and abuse (CSAM);
- Hate speech, harassment, doxxing, non-consensual disclosure of personal data, credible threats, or incitement to extreme violence;
- Phishing, fraud, impersonation, or tooling intended specifically to facilitate unlawful acts or unauthorized system access.

## 5. Intellectual Property and Reserved Identifiers

1. **Third-Party Rights**: Authors must own or hold valid distribution rights for all source code, compiled binaries, icons, fonts, themes, and third-party libraries included in a mod package, and must retain all required license and copyright notices.
2. **Reserved Namespaces**: Exact **`everywhere`**, the prefixes **`everywhere.`**, **`everywhere-`**, and **`everywhere_`**, and any identifier containing **`sylinko`** (in any position, case-insensitive) are strictly reserved for official mods published by Sylinko Inc. Third-party mods must use an author-owned or reverse-domain identifier (for example, `alice.translator` or `io.github.alice.pomodoro`) and must not impersonate official Sylinko packages.

## 6. Platform Integrity and Security Boundaries

Because mods execute within the host application's managed process, strict separation from core host services and security mechanisms is required. Mods **must not** modify, conceal, spoof, intercept, replace, disable, circumvent, or degrade any of the following Everywhere subsystems—whether through non-public reflection, runtime IL patching (such as Harmony, MonoMod, or detours), dependency-injection container replacement, host configuration tampering, traffic interception, or UI occlusion:

1. **Account and Authentication Subsystem**: Login workflows, OAuth credentials and tokens, session state, device identifiers, and account or license entitlement verification.
2. **Cloud Sync Subsystem**: Synchronization transport, service endpoints, quota enforcement, and user data synchronization integrity.
3. **Official Model Gateway**: Official preset model access, rate limiting, billing and quota accounting, gateway routing, and provider safety headers.
4. **Mod Verification and Repository Trust Controls**: Mod cryptographic signature verification and official repository verification badges or trust indicators.
5. **Official Links, Attribution, and Sponsorship Notices**: Built-in URLs, references, or UI elements pointing to official Everywhere repositories, websites, documentation, license or copyright notices, or official sponsorship and donation channels.

Any mod that breaches the technical boundaries defined in this Section exceeds the scope of the Mod Interface Additional Permission under Section 7 of GNU AGPLv3.

## 7. Enforcement, Compatibility Disclaimer, and Policy Updates

1. **Enforcement Actions**: Sylinko reserves the right to reject, delist, revoke cryptographic trust or verification signatures for, or blocklist any mod package, identifier, or repository source that violates this Policy, without prior notice where user security or legal compliance is at risk.
2. **No Stability Guarantee for Non-Public Internals**: Internal or non-public host types and members do not constitute a supported mod API and may change or be removed in any release without notice.
3. **Independent Responsibility and Disclaimer**: Third-party mods are authored and distributed under the sole responsibility of their respective publishers. Sylinko makes no warranty regarding third-party mods and assumes no liability for damages arising from their installation or use.
4. **Policy Revisions**: Sylinko may revise this Policy to reflect new platform capabilities, security requirements, or legal obligations. Continued submission to or distribution through official Everywhere channels constitutes acceptance of the current version.
