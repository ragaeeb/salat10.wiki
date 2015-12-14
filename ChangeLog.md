**v4.2.0.0**:
 * Make the articles & quotes database as a plugin #62
 * Integrate masjids & centers into map #194
 * Handle JSON results for checkins #201
 * TutorialTip null pointer bug #205
 * Allow generating entire month of calculations #215
 * Implement HTML exporting #216
 * Move compass from Help page to main screen #217
 * Localization for Thai, German and other languages #221

**v4.0.0.4**:
* Add additional articles to database #27
* Implement Hijri date converter #91
* Detect when service is not running #132
* Implement Manual DST adjustment #146
* If athan tries go off during phone call the volume down key does not work #147
* Times in India seem to be incorrect #148
* Additional quotes tracking #151
* Empty points showing up on map #152
* Enable touch-sensitive keyboard scrolling on Passport #154
* Use new prophets prayer described #155
* Implement new Canada Inc interactive tutorials #158
* Implement half-night adjustment #159
* UI refresh #160
* Allow searching for articles #161
* Use device unique identifier during check-in #162
* Merge the How to Pray and Sujud as Sahw articles into the articles page #163
* Move all articles into the Help page #164
* User is unable to highlight the random quote #165
* Clean up logging #166
* For mute key tutorial only dismiss the tutorial screen once the user actually taps on the mute athan key #167
* Use IP based lookup for rough estimate of latitude longitude #168
* BlackBerry Classic support #169
* App startup performance improvements #170
* Review all strings #174
* Tutorial paddings need to be device-specific #177
* Add donate, CII and review flows #180
* Update video tutorial URI #183
* Update assets #184
* Implement animations #186
* LocationPage MapView sometimes crashes on app exit #187
* Athan does not sound off when using a custom profile #189
* Recalculation is not needed every time service is invoked #190
* Don't show Location Services prompt in a blocking dialog #191
* Allow hijri dates to be copied to clipboard #192
* Localization into Arabic, Russian, Indonesian, Spanish, Turkish #193
* Avoid redundant device wakeups to be more battery efficient #197
* Make it easier to set iqamah times by putting it in the preview #198
* Update divider assets #199
* ReverseGeoLocator does not work properly because QGeoAddress is not registered #204
* Implement custom angles editor #212
* Add additional athan #213

v3.7.0.0:
 * Issue 116 Improper and inaccurate timings in india
 * Issue 142 Use Google API to lookup city coordinates
 * Issue 143 Articles page dropdown should be expanded by default
 * Issue 144 Invoke Sunnah10 app for hadith articles

v3.6.0.0:
 * Issue 12 Update assets
 * Issue 27 Add additional articles to database
 * Issue 84 Implement athan volume control
 * Issue 95 Allow setting Masjid Iqamah times
 * Issue 112 App has two tutorial video points
 * Issue 113 Dev internal bug in HelpPage
 * Issue 117 Use static Notification instance to clear the splat
 * Issue 118 Remove misguided speakers from the Articles list
 * Issue 119 Implement animations
 * Issue 120 Non-prayer events default to "10 minutes" before event when going to Edit
 * Issue 121 'Dhuhr Athan on Friday' should read 'Skip Jumuah Athan'
 * Issue 122 Don't refresh the entire list when changing things that do not affect calculation times
 * Issue 123 Clean up logging
 * Issue 124 Implement CII integration
 * Issue 125 Implement Al Furqan notice
 * Issue 126 Use a more secure connection to server during location check-ins
 * Issue 127 Support french translation
 * Issue 128 Make the text in the articles selectable
 * Issue 129 Integrate with 10.3 API
 * Issue 130 Improve app startup time
 * Issue 131 Add additional athan to choose from
 * Issue 133 If user turned off Location Services give them an option to disable checks
 * Issue 134 Show count in the tab menu for number of articles
 * Issue 135 Show a custom spinner during Qibla compass calibration
 * Issue 136 Headers can be triggered
 * Issue 137 If user taps on header then select all the events for that day
 * Issue 138 Calendar export does not include Isha
 * Issue 139 Calendar exporting may not work properly
 * Issue 140 In Calendar Export page scroll up to show 'Friday Duaa' item
 * Issue 141 If there is an error during playback the Volume Down key no longer works on the device until a restart

v3.4.0.0:
 * Issue 79 Athaan seems to be going off for half-night
 * Issue 80 Save battery by preventing timer to stop device wake-ups if the user does not enable any athan/notifications
 * Issue 102 App refreshes redundantly when updating location
 * Issue 103 Register to receive push notifications
 * Issue 105 Improve startup time of service
 * Issue 106 Service unnecessarily wakes up timer everytime UI is open
 * Issue 108 Reduce unnecessary persistant lookups

v3.2.0.0:
  * Issue 27	Add additional articles to database
  * Issue 66	Strange characters are showing up for city names and prayer comments in the Locations tab
  * Issue 67	Location Comments need to be rendered on the device-side
  * Issue 68	Some city names are not showing up
  * Issue 71	Change the icons for the "Mute" and "Enable" athaan actions and toasts
  * Issue 72	Athaan still plays in All Alerts Off
  * Issue 75	istikhaarah for someone else duplicate
  * Issue 76	Replace default athaans
  * Issue 77	Revisit athaan and and alarm setting
  * Issue 82	Location tab sometimes crashes when no GPS coordinates are set
  * Issue 83	Splat and notification does not go away after the athaan is dismissed via key
  * Issue 86	Some actions during list multiselection are enabled even if 0 elements are selected
  * Issue 87	Mute the athan if the user presses the Vol Down button while it is playing
  * Issue 88	Implement accordion list and press for preview

v3.0.0.0:
  * Issue 4	Implement How to Pray (Tutorial) tab
  * Issue 16	Implement headless app service for OS 10.2.1
  * Issue 26	Uncategorized filter in articles actually acts like a "All"
  * Issue 27	Add additional articles to database
  * Issue 29	Let user choose custom athaan sound
  * Issue 30	Allow adjustment of calculated Hijri date
  * Issue 32	Implement du'aa accepted time
  * Issue 34	Do proper localization
  * Issue 35	Fade in adjustment dialog
  * Issue 37	Implement BBM Channel link
  * Issue 38	Show different city salat times in world map
  * Issue 39	Add icon to all the toasts
  * Issue 42	Present city information on geolocation name
  * Issue 44	Disable application menu when settings/help is triggered
  * Issue 55	If user long presses on a list item while another current event is highlighted, both list items get highlighted
  * Issue 56	Feature Request: Calendar picker
  * Issue 57	Disable export/clear actions during operation
  * Issue 58	Calendar exporting sometimes does not show any progress for a long time
  * Issue 59	Closing the app while a clear/export operation is taking place greys out the app icon
  * Issue 60	Show placeholder when lists are empty
  * Issue 63	App shows incorrect timings if no location is set
  * Issue 65	Add keyboard shortcuts

v2.8.0.0:
  * Issue 1	Integrate Hanafi time calculation option
  * Issue 2	Play athaan via media player to allow controlling of volume
  * Issue 3	Arabic localization
  * Issue 5	Implement bug reporting
  * Issue 6	Implement hijri calendar
  * Issue 8	Implement sujud-as-Sahw
  * Issue 9	Implement "Respect Profile" feature & new athaan setting flow
  * Issue 10	Integrate with 10.1 OS
  * Issue 11	Validate permissions
  * Issue 12	Update assets
  * Issue 13	Do auto GPS detection and reverse geocoding the first time
  * Issue 15	Used TabbedPane as root
  * Issue 17	General software refactoring & performance improvements
  * Issue 19	UI refresh
  * Issue 20	Move articles to database
  * Issue 21	Implement floating adjust slider
  * Issue 22	Move location picker to a tab
  * Issue 23	Allow copying/sharing of multiple list items
  * Issue 24	Add quick review action
  * Issue 25:	Remove "1st 1/3 of night ends" marker

v2.2.0.1:
  # Bug-fix: Active tile was broken in previous release.
  # New Feature: Allow calculation results to be adjusted by +/- 10 minutes to match your local masjids.
  # No need for notification & athaan as two separate events, athaan is now built right into the notifications. This allows the athaan to also be suppressed when the device is in silent profile.
  # Bug-fix: Previous release was not thread safe and could potentially cause calculation issues when exporting to calendar.
  # Minor performance increases.

v2.0.0.0:
  # Partial localization: Arabic translation support.
  # Physical keyboard device layout and truncation fixes.
  # Ability to enable/disable individual athaans.
  # Continuous scrolling UX to find previous/future timings instead of hidden swiping gestures. This also fixes a bug where if an event happened after midnight, the app would always show the state as being in the last third of the night.
  # Bug-fix: If the user had chosen to skip athaan for Ju'muah, no athaan would go off on Fridays for any of the salat.
  # Qibla detection now uses azimuth values to give you a more precise direction, and vibrates when you lock on the right angle.
  # Minor performance fixes (load assets asynchronously).
  # Battery optimizations: Update every minute instead of every second for if time until salat is between 5 mins and 30 mins.
  # Refresh action to highlight the current event.
  # Tapping on any of the times now gives you more information/articles about that specific event from hadith and commentary from the scholars of the ummah.
  # Performance improvements for exporting to calendar.
  # Replaced the native progress dialog with a custom progress bar since the native one often was automatically dismissed.
  # Added supererogatory prayers and articles pages to find out more information on salah in general.
  # Added explanation as to why certain permissions are needed in the help section.
  # Allow sharing of individual salat times.
  # The athaan can now be muted by tapping on the refresh button when it is playing.
  # Critical bug-fix: Times for Fort McMurry/Edmonton was incorrect during winter solstice.
  # Added much more rigorous unit-tests to ensure timings and qibla directions are accurate.
  # Animations are now forced.

v1.5.2.1:
  # Battery optimization when location wasn't set and the app would be turned on/off, we would still try to do unnecessary work.
  # Bug-fix: Athaan and notification would not sound off if device's LCD was off since we did not have the run while backgrounded permission.
  # Layout and padding fixed for Help page and Settings page.
  # Donate action for those who want to support development.
  # Improved overall design of app to make it more stable.

v1.5.1.2:
  # Support for Q10.

v1.5.1.0:
  # Bug-fix: If the next prayer was greater than 30 mins away, we would not get notified and thus athaan would not sound off.
  # Battery saving optimization: If the app is not in full-screen mode, only wake up the device when it is time for salat.
  # Help page updated with better documentation on current state of app. Also added additional links to proofs for salat timings and good reads.
  # Feature: Skip Dhuhr athaan on Fridays to prevent disrupting Ju'mah khutbah.

v1.5.0.2:
  # Support for Q10 physical keyboard shortcuts.

v1.5.0.1:
  # Athaan feature when it is time for salat.
  # BB10 notifications when it is time for salat and other events.
  # Redesigned UI to use more standard Cascades controls.
  # Performance improvement: Rewrote the calculation engine in native code.
  # Animation toggling.
  # Elastic prev/next date.
  # Show toast after copying an event to clipboard.
  # Bug-fix: Settings page was not resizing properly in landscape mode.
  # Ability to set +/- 30 mins notification time for calendar exported events.
  # Live tiles now takes into account if you are in the last 1/3 of the night.

v1.2.1.5:
  # Remove logging from build to improve performance.

v1.2.1.2:
  # Critical Bug-fix: Users who upgraded the app from a previous version would get an incorrect Qibla direction.
  # Bug-fix: Share action would not work properly on the first launch of the app (after the location was set for the first time).
  # Feature: Application scene cover added.
  # Help page fix: Company name was showing incorrectly, and padding was messed up.
  # Support for Q10 added (no shortcuts in this version to maintain backwards compatibility).
  # Performance improvements: Pngcrush assets.
  # Fix app icon to use its proper 114x114 size.

v1.2.0.3:
  # Using dark theme, and revert package ID.
  # Update splash screens.
  # Qibla direction detection.
  # Memory optimizations & performance improvements: PNGcrush images, discard unnecessary controls/containers.
  # Move properties to their sub-controls instead of all the way at the root.
  # Title does not stretch in wrong places.
  # Added better logging capabilities.
  # Change package and author IDs.

v1.0.0.5:
  # Initial release.