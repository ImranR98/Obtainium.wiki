This page is incomplete.

TODO:
- Describe that update checking can be done manually in the UI (per-app or all together), but that the main utility of Obtainium is in background update checking.
- This is done in scheduled tasks (interval can be changed).
    - All checks are done in a loop, one at a time.
    - If any error is encountered, the task is paused and retried after a specific period of time (wait time depends on the error).
    - After update checking is complete, any pending updates fall into two categories based on whether or not they can be silently updated in the background. Any apps that can be updated in the background are updated, while a notification is shown for the rest.
- Have a section on background updates. Mention the requirements (OS, App target SDK, setting enabled in Obtainium and App not exempted, and only 1 APK available after filters). Mention that installs are done on an asynchronous best-effort basis due to Flutter plugin limitations, so if an update fails, you won't be notified (you'll only find out when you open Obtainium and see that the update is still pending).