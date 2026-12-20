# Known limitations

## New or removed students need a reload

An observer entry creates a device for each student it observes when the entry is set up. If a student is linked to the observer afterwards, reload the entry (**Settings** > **Devices & services** > **Canvas LMS** > the entry's menu > **Reload**) to get their device and sensor.

If a student is no longer linked to the observer, their sensor becomes unavailable. Their device stays until you delete it.

This applies to students only. A student's course grade sensors are added and removed as their courses change, without a reload.

## Courses Canvas refuses are skipped

Canvas sometimes refuses to list a single course, for example one outside its access dates, while the rest of the account works. The integration skips such a course for that refresh, so its assignments are not counted or returned. The course's grade sensor remains, with empty `unsubmitted_count` and `missing_count`, and the courses card shows no assignments for it. The skip is written to the log at debug level; turn on debug logging for the integration to see which course was skipped.

## Graded work with no submission in Canvas is judged by its score

When a teacher grades online work that has no submission in Canvas, Canvas doesn't say whether the student handed it in another way. The integration goes by the score:

- **Above 0:** it counts as turned in and leaves the list. Partial credit a teacher gives for work that was never turned in leaves the list too.
- **0:** it stays in the list, labelled **Graded 0** on the courses card, even if the student handed it in on paper and earned the 0.

If the teacher has entered a 0 but not posted it, Canvas hides the grade but no longer reports the work missing. It's listed with no label until the grade is posted.

## An account that observes students shows only those students

If a Canvas account both observes other students and is enrolled as a student itself, the integration shows the observed students only. To see the account's own assignments as well, there is no setting; they are not available from that entry.

## The same student from two entries has two devices

A parent's observer entry and the student's own entry can both be set up. Home Assistant gives a device to one entry only, so the student appears as two devices with the same name, each with its own sensor.

## Only active courses count

Assignments in courses the student is no longer actively enrolled in, such as last term's, are not collected.

## A finished course's grade history is removed

When a course is no longer active for a student, its grade sensor is removed at the next successful refresh, and Home Assistant removes that sensor's history with it.

## The courses card is in English

The card's own text, such as *No active classes* and the sort labels, is not translated. Dates and numbers follow your Home Assistant language.

## The courses card is loaded on every page

Home Assistant loads the card's file with every page, not only dashboards that use the card. The file is small, about 30 KB.

## The courses card on pages opened during startup

The card is added to the dashboard resources so that it shows on pages opened while Home Assistant is starting. Two setups miss that:

- **Resources kept in YAML** (`lovelace: resource_mode: yaml`). The integration can't add the resource. Add it yourself as [Resources kept in YAML](courses-card.md#resources-kept-in-yaml) shows, or reload pages opened during startup.
- **No `www` folder.** If `config/www` didn't exist, the integration creates it, and Home Assistant only serves it from the next restart. Until then, reload pages opened during startup.

## The card's resource comes back

The integration keeps the card's dashboard resource while it's installed. If you delete the resource under **Settings** > **Dashboards** > **Resources**, it's added again at the next restart. To remove the card, remove the integration's entries; removing the last one deletes the resource and `config/www/canvas_lms_edu/`.

If you delete the integration's files without removing its entries first, the resource and that folder stay. Delete them by hand.

## The refresh interval is fixed

Data is refreshed every 30 minutes and there is no setting for it. To refresh at another time, call `homeassistant.update_entity` on one of the entry's sensors.

## The Canvas client is installed from GitHub

`canvas-lms-python-client` is not on PyPI yet. Home Assistant installs it from a pinned commit on GitHub, so the machine running Home Assistant needs `git` and access to github.com when the integration is first installed or updated.
