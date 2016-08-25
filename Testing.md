# Manual tests for JME GPS Tracker

## Test Case 1: General smoke test

1. Launch application
1. Start new track
1. Wait for a couple of track points to be created.
1. Pause
1. Resume
1. Wait for a couple of track points to be created.
1. Stop.
1. Exit.

Expected results:

1. New track is uploaded to Endomondo.
2. New DTA file is created on the device.
3. New GPX file is created on the device.

## Test Case 2: Re-uploading track points that failed to be uploaded during the previous upload process (bug JGT-B-4)

1. Launch application.
2. Start new track.
3. Wait for a couple of points to be created.
4. Wait for points to be uploaded to Endomondo server.
5. Wait for a couple of points to be created.
6. Disable internet communication.
7. Wait for Endomondo plugin indicates error.
8. Wait for a couple of points to be created.
9. Enable internet communication.
10. Wait for Endomondo plugin indicates status OK.
11. Stop.
12. Exit.

Expected results:

1. All track points have been uploaded to Endomondo server, including points that failed to be uploaded when internet communication was disabled.
