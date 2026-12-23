# Thirteen

A half marathon coach for iPhone: a training plan that works back from race day, and spoken updates while you run.

**Status:** concept prototype. The native iOS app isn't started yet.

Open `prototype/index.html` in a browser. The plan is calculated from the settings in the You tab. Past runs, heart rate and the live run are simulated, as if today were 4 March 2027.

## Decisions so far

- Calm, rounded look with mountains and sea. Each week is a hill, and race day is the sea.
- Each session is drawn as a ridge: hard efforts are peaks, recoveries are valleys.
- During a run the screen is teal for easy running and coral for hard efforts, so it reads at a glance.
- Heart rate comes from a Garmin watch using Broadcast Heart Rate over Bluetooth, or from AirPods Pro 3 through Apple Health. Neither is tested yet.
