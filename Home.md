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

When you add an app URL to Obtainium, you must pick an app [Source](#app-sources). Sources define how app info and APK files will be extracted from the URL you enter. Most of the time, Obtainium will automatically select the appropriate source to use - when this is not possible, a 'Source Override' dropdown will be presented.

At minimum, an app source must provide the following data for its apps:
- The app version (or a 'pseudo-version' - an identifier that changes for each new version of the app)
- An APK download URL that corresponds to the version that was provided.

App sources may also provide other info - these enable extra features or UI benefits. For example:
- The app author's name
- The app's package ID
- The release date of the latest version
- Info for previous versions of the app

In an ideal world, each app source would provide all required info in a straightforward way - with a single app per given URL with all required info provided in a standard format. However this is often not the case - there are many different ways app releases are handled even by the same source, so it isn't possible to have a fixed set of steps to handle them all. For this reason, you are presented with various additional options when adding an app, and these can be used to modify the way app info will be extracted. While the defaults work for most apps, you may want to understand these options to deal with edge cases - more info in the [App Sources](#app-sources) section below.

Note: Many filter settings in Obtainium (including many source-specific options) make use of [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) - you should be familiar with these.

## Version Detection

When Obtainium is tracking an app that is currently installed, it grabs the version of the app from Android and compares it to the version string provided by the source. It then compares the two to decide whether an update is available or whether the install status of the app has changed. This comparison can only be made if the two versions follow the same format, which may not always be the case. For example, you could have any of these cases among others:

1. [Obtainium](https://github.com/ImranR98/Obtainium/releases/tag/v0.14.21-beta) from GitHub:
   - Android-reported app version: `0.14.21`
   - Source-reported version: `v0.14.21-beta` 
2. [Cheogram](https://git.singpolyma.net/cheogram-android/refs/2.12.8-2) from GitHub:
   - Android-reported app version: `2.12.8-2+free`
   - Source-reported version: `2.12.8-2`
3. [Tor](https://www.torproject.org/download/) from a webpage:
   - Android-reported app version: `102.2.1-Release (12.5.6)`
   - Source-reported version: none (no version string is provided by this HTML source so a URL hash is used instead as a 'pseudo-version')
4. [Quotable](https://github.com/Lijukay/Qwotable/releases/tag/v10) from GitHub:
   - Android-reported app version: `1`
   - Source-reported version: `v10` 

Obtainium stores a list of "standard" formats which it uses to make this comparison (like `x.y.z` or `x.y`). If both versions being compared conform to the same format, the comparison will be made. If not, version detection will be disabled for that app. In some cases, Obtainium will strip off extra parts from the source string if doing so would result in a standard version (like how `v` and `-beta` are removed from Obtainium's `v0.14.21-beta`), then it can make the comparison. We never try to strip parts off the "real" OS-provided version.

This piece of code defines how the various "standard" formats are generated: https://github.com/ImranR98/Obtainium/blob/main/lib/providers/apps_provider.dart#L64

It's always possible to expand this to add more support but this requires careful consideration. For example if an app reports `1.2` but the source says `1.2-4`, should we strip off the number `4` and say the two are the same so no update? This may be fine for some apps but not others.

If version detection is disabled for an app, you may occasionally run into inconsistencies between the real version of the app installed on your system and the version shown in the Obtainium UI. This should only happen in two cases:
1. If an app's version changes outside of Obtainium (for example if it gets updated by Google Play)
2. If an attempt to silently update the app in the background fails

In those cases, version detection would allow Obtainium to detect that the app's real OS version has changed and update it's internal records accordingly. If version detection is disabled, you would need to manually correct the inconsistency.

See also: https://github.com/ImranR98/Obtainium/issues/946#issuecomment-1741745587

## Background Updates

Obtainium checks for app updates in the background on a regular basis. You can control the frequency of these update tasks on the settings page.

After a background update checking task is completed, any updates found fall into 2 categories:
1. Updates that can be applied in the background
2. Updates that can not be applied in the background

For an update to be automatically installed in the background (silent update), certain criteria should be met:
- The OS must be Android 12 or higher
- The app being installed must target a [recent Android API](https://developer.android.com/reference/android/content/pm/PackageInstaller.SessionParams#setRequireUserAction(int))
- The previous version of the app was installed by Obtainium
- You have not disabled background updates in Obtainium (neither universally nor for this app in particular)
- There is only one APK available for the update (or the additional options for the app have been configured to filter out all but one APK)


Any updates that meet these criteria are installed in the background. For the rest, the user is notified that an update is available.

Note that due to technical limitations, background updates can only be installed on an asynchronous, best-effort basis. So if a background update fails to install, you will not be notified.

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

The 'HTML' source is a fallback option for any app sources that are not explicitly supported by Obtainium. Because of its flexibility, it is also a way of supporting niche, less popular sources without bloating the app.

The HTML Source works in this way:
1. It sends a request to the source URL provided by the user, and parses the response as HTML. It then looks for links on the page.
2. It filters out certain links. By default, this is any link that doesn't end in `.apk` but you can use "Custom APK Link Filter" to specify your own filter.
3. It sorts the remaining links. This sorting is alphanumeric sorting on the whole link, but you can choose to sort by only the last segment of the link. This last segment is usually the filename but may not be if you used your own filter in step 2.
4. It applies yet another optional user-defined filter on all remaining links. The difference between this filter and the one from step 2 is that this one is a more general filter that all Sources have - it is inherited from the parent `AppSource` class. It's probably easier to use this in some situations rather than having a single more complicated regular expression in step 2. It is also useful when used in combination with the intermediate link option.
5. Of the remaining links, it picks the first one (or the last one if you enabled the reverse option).
6. Now that we have the final APK link, we need a unique release ID to go with it so that when the ID changes, we know the app has an update available. For other Sources, the unique release ID is the app version, but for the HTML Source, it might not be possible to extract a version string. So by default, this is just a hash of the link.
    - However, links often have version strings embedded within them. Obtainium can't know how to extract these on its own (different websites would have different ways of doing it), so the user can choose to specify a regular expression that can be applied to the link in order to extract the version  - this is what the "Version Extraction" field is for.
    - But often it can be difficult to come up with a regular expression that accurately matches the version while excluding extra characters. For this, we have the "Match Group" option that lets the user specify which group in the regular expression we should use as a version.
    - The version extraction feature isn't really necessary - using link hashes is easier and more reliable. Some users might just want it since having the real version looks nicer/more accurate and it allows Obtainium, in most cases, to use [version detection](#version-detection).

As for the "Intermediate Link" filter, if this is used, the HTML Source works as follows (see [issue #820](https://github.com/ImranR98/Obtainium/issues/820) for a situation where this is useful):
1. It looks for links on an HTML page.
2. It filters out any links that don't match the intermediate link filter.
3. It grabs the first remaining link (no reverse option here), and then feeds that link as the input for the normal HTML Source process described previously.

## Other Sources

***TODO***:
- Many other sources not worth explaining as they don't have many additional options
- Mention Codeberg API similar to GitHub so most options the same
- Discourage F-Droid due to signature conflicts
- Emphasize having to manually override for [F-Droid Third Party Repos](#f-droid-third-party-repo), Jenkins, SourceHut, etc.

# Other

***TODO***:
- XAPK support is experimental/unreliable - relevant to the APKPure Source.