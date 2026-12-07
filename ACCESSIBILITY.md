# Accessibility

**Duoexplorar** is committed to making open-source social networking usable and welcoming for everyone, including people who rely on screen readers, larger text, high-contrast displays, switch access, or alternative input methods. Everyone should be able to browse posts, watch Reels, listen to audio notes, chat, and contribute to the project regardless of disability or device setup.

This document outlines our accessibility priorities, contributor guidelines, supported environments, and how to report any accessibility barriers you encounter while using **Duoexplorar**.

## Priorities

Our goal is to follow practical Android accessibility best practices and align with **WCAG 2.1 Level AA** principles as an ongoing target as the app grows. Rather than claiming formal third-party conformance, we focus on continuous, real-world usability improvements in these core areas:

- **Screen Reader Support:** Providing clear `contentDescription` labels and logical Jetpack Compose semantics for navigation tabs, post interactions (like, comment, save, share), and media controls.
- **Color Contrast & Themes:** Maintaining readable foreground-to-background contrast across our dark, light, and custom Glassmorphism themes.
- **Scalable Typography & Touch Targets:** Supporting Android system font scaling without clipping text or overlapping buttons, and keeping interactive icons comfortably sized.
- **Predictable Navigation:** Ensuring clean focus order across feeds, Reels, Stories, and direct messages without trapping focus.

## Contributor expectations

When submitting pull requests or UI updates to **Duoexplorar**, contributors should keep accessibility in mind:

- Add meaningful `contentDescription` attributes to all interactive icons and buttons (or `null` for purely decorative graphics).
- Check text contrast when modifying or adding custom themes and translucent overlays.
- Verify that screens remain usable when Android system font size is increased.
- Include brief notes or before/after screenshots in pull requests whenever user-facing screens or navigation flows are updated.

## Reporting accessibility issues

If you run into a barrier or difficulty while using **Duoexplorar**, please report it directly through our **[Issues](../../issues)** tab using the prefix **`[Accessibility]`** in the title.

To help us reproduce and fix the issue quickly, please include:
- The screen or feature affected (e.g., Home Feed, Reels, Stories, Chat, Settings)
- What you expected to happen vs. what actually happened
- Your **Duoexplorar** app version and Android / Custom ROM version
- Any assistive technology you were using (e.g., **TalkBack**, **Switch Access**, **Voice Access**, or large font scaling)

Screenshots or screen recordings are helpful when possible, though completely optional, and you never need to disclose personal medical or disability details.

### Severity

Maintainers triage accessibility reports using three practical priority levels:

- **Critical / Blocker:** Prevents a user from completing a core action entirely (such as logging in, navigating between main tabs, reading posts, or sending a message) with no workaround.
- **High / Major:** Makes an important feature significantly harder or frustrating to use (such as unlabeled buttons, broken focus order, or unreadable text contrast), though a partial workaround exists.
- **Medium / Minor:** Small visual alignment issues under large font scaling, redundant screen-reader announcements, or minor polish items.

### How we respond

- **Acknowledgement:** We aim to review and acknowledge new accessibility reports within **3–5 days**.
- **Workarounds & Updates:** If an immediate fix is not available, we will share any known workaround in the issue thread and label the issue based on severity.
- **Verification:** Once a fix is merged and included in a new GitHub Release APK, we will comment on the issue so you can test and confirm the barrier is resolved.

## Ownership and maintenance

Accessibility for **Duoexplorar** is maintained by the project owner (**@the-Arijit**) alongside open-source community contributors. This document and our core UI components are reviewed periodically alongside major feature updates and new app releases.

## Supported environments

**Duoexplorar** is tested and designed to work across the following environments:

- **Operating System:** Android 8.0 (API 26) and newer, including standard Android and de-Googled custom ROMs (such as LineageOS, Evolution X, and GrapheneOS) without requiring Google Play Services.
- **Assistive Technologies:** Android **TalkBack**, system font & display size scaling, dark/high-contrast system settings, and external keyboard / switch navigation.
- **Known Partial Support:** User-uploaded images, Reels, and Stories currently rely on creator-provided captions and may lack dedicated alt-text fields in early releases.
