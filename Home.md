> This page is incomplete - many ***TODO*** sections.

# Welcome to the Obtainium Wiki

Obtainium's core goal is to automate the process of updating APKs that have been taken directly from source websites instead of an app store (and therefore would not normally be automatically updated). While this concept is simple, the wide variety of supported sources, APK naming, versioning, and distribution methods, and user preferences make things more complicated. This wiki explains the various settings and source-specific configuration options available. It may not be fully up to date.

# UI Overview

The tab bar at the bottom of the screen is the main way to navigate around Obtainium.

## Apps Page

This is the main screen; it contains a list of apps being tracked by Obtainium, and provides the basic info for each app.

On this page, you can use the buttons at the bottom of the screen to perform various operations (like delete, update, tag, etc.) on multiple apps at once. You can do this after selecting one or more apps, either using a long-press to enter multi-select mode or using the "select all" button.

You can also filter for specific apps by pressing the filter button. This lets you view only the apps that fulfill specific criteria (like installed/not-installed, latest/outdated, source site, etc.).

## Add App Page

This page lets you add an app by its source URL.

As you enter the source URL, Obtainium will automatically detect what [source logic](#basics) it should use, and will present the relevant options. If a URL does not correspond to any supported source, the "[HTML](#html)" source will be selected as a default. This source is a general fallback that may work in some cases. If you think Obtainium has made the wrong choice, you can manually specify the source type to use.

For most sources, you don't need to be exact with the URL you enter; for example, any GitHub URL that contains the base repo URL would be accepted by the GitHub source (for example, `https://github.com/ImranR98/Obtainium/releases/latest` would automatically be trimmed down to `https://github.com/ImranR98/Obtainium`). However, your URL must be more precise in two situations:
1. When using the HTML source
   - For example, the Tor Android APK is at `https://www.torproject.org/download/` so entering only `https://www.torproject.org/` would not work.
2. When manually picking a source (overriding Obtainium's HTML fallback choice)

This page also lets you search for apps. Searches from this page are be performed across all searchable sources (to search one specific source only, see the Import/Export page). Note that just because an app shows up in the search results does not mean it will be added successfully - it still needs to fulfill all other criteria.

Finally, this page lists all supported sources, along with additional info such as whether a source is searchable.

## Import/Export Page

This page lets you export your Obtainium data so that it can be imported later. You can also enable automatic exports that happen whenever any data changes. Note that the "data" exported includes your list of apps and the app-specific configuration for each, but it does not include any Obtainium settings.

This page also provides various other ways of importing large numbers of apps, along with a separate search menu for each source that supports search.

## Settings Page

This page provides various UI and behaviour settings, including the option to enable more functionality for specific sources by adding required API keys.

# How Apps are Tracked

## Basics

***TODO***:
- Each app has a source with its own extraction logic.
- Adding a Source requires that for any app from the Source, it can provide a version (or pseudo-version) and APK URL(s) for every release (at least the latest one), with optional data like Author, package ID, release date, etc. also being nice to have.
- There are so many different ways app releases could be handled (naming, tagging, APK distribution, multiple OS types or different releases for OS, etc.) - it isn't possible to have app logic that handles all of it (give some examples like Brave browser). Introduce [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) or "regex" as a way for power users to deal with such edge cases by specifying their own release filters. Specific filters to be shown in the sources section.

## Version Detection

***TODO***:
- Adapt https://github.com/ImranR98/Obtainium/issues/946#issuecomment-1741745587

## Background Updates

***TODO***:
- Describe that update checking can be done manually in the UI (per-app or all together), but that the main utility of Obtainium is in background update checking.
- This is done in scheduled tasks (interval can be changed).
    - If any error is encountered, the task is paused and retried after a specific period of time (wait time depends on the error).
    - After update checking is complete, any pending updates fall into two categories based on whether or not they can be silently updated in the background. Any apps that can be updated in the background are updated, while a notification is shown for the rest.
- Mention the requirements for BG update eligibility (OS, App target SDK, setting enabled in Obtainium and App not exempted, and only 1 APK available after filters). Mention that installs are done on an asynchronous best-effort basis due to Flutter plugin limitations, so if an update fails, you won't be notified (you'll only find out when you open Obtainium and see that the update is still pending).

# App Sources

The way that an app is added, checked for updates, and installs will vary depending on source and the settings configured for that app by the user.

The following options are available for all apps regardless of source:
- Track-Only: Enabling this toggle allows you to receive update notifications for apps without attempting to actually download their APKs. This is useful to track updates for apps where no APKs are available, or where they cannot easily be extracted by Obtainium. Some sources are exclusively track-only - for example [ApkMirror](#apkmirror).
- Version Detection: See further below for an explanation of version detection.
- Filter APKs by Regular Expression: When more than one APK is available for an app release, the user is prompted to pick one manually. Aside from being inconvenient, this means the app will not be updated silently in the background even when doing so would have otherwise been possible. This option lets the user specify a regex that can be used to match a single APK and ignore the rest.
- Attempt to filter APKs by CPU architecture if possible: This toggle will tell Obtainium to automatically filter out any APKs that don't appear to be compatible with the user's device. The logic used to do this is very simple and is based on the APK filename, so the user may still need to do their own filtering in many cases.
- App Name: This allows the user to specify their own name for the app instead of relying on Obtainium to find it.
- Exempt from background updates: This toggle will prevent the app from being updated silently in the background even if background updates are enabled and this app would otherwise have fulfilled all criteria to be updated in the background.
- Skip update notifications: This toggle tells Obtainium to avoid notifying the user that this app has an update available or that it was updated in the background.

Aside from those, each app has additional source-specific options.

## GitHub

***TODO***:
- Explain all options
- API key for rate limiting

## GitLab

***TODO***:
- Explain all options
- API key for search, better APK extraction (link issues esp. for Aurora)

## F-Droid Third Party Repo

***TODO***:
- Explain all options
- Mention search as a way to find app ID in repo

## APKMirror

***TODO***:
- Mention this is a track only source and explain why.

## HTML

***TODO***:
- Not just a fallback, also a way to deal with app-specific Sources without bloating the app (give an example).
- Adapt: https://github.com/ImranR98/Obtainium/issues/954#issuecomment-1745970526

## Other Sources

***TODO***:
- Many other sources not worth explaining as they don't have many additional options
- Mention Codeberg API similar to GitHub so most options the same
- Discourage F-Droid due to signature conflicts
- Emphasize having to manually override for [F-Droid Third Party Repos](#f-droid-third-party-repo), Jenkins, SourceHut, etc.

# Other

***TODO***:
- XAPK support is experimental/unreliable - relevant to the APKPure Source.