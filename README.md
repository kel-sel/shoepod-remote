# ShoePod remote

A simple phone page for a DIY shoe pod over Bluetooth: start and stop a log, and put marks in it. While connected, the page collects the log from the pod as it records and keeps it in this browser on the phone, so a log can be longer than the pod's memory. If the link drops, it keeps trying to reconnect. Once a session is fully on the phone, Save hands the file to the share menu (or downloads it on a laptop). No accounts, nothing is sent anywhere else.

Open https://kel-sel.github.io/shoepod-remote/ in the **Bluefy** browser on iPhone (Safari has no Web Bluetooth), or in Chrome/Edge on a laptop or Android phone.

The page only talks to a pod you pick yourself in the browser's Bluetooth list. With pod firmware 0.3.1 or newer, the phone asks once for the pod's 6-digit PIN to pair.
