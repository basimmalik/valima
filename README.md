# Basim Valima Invitation — Final Four-Screen Navigation

This package preserves the existing invitation design, video playback speed, soundtrack, controls, and venue button.

## Main navigation stops
- Original TAP TO OPEN frame: 0.1 seconds
- Bismillah and Quranic verse: 9 seconds
- Complete invitation wording (Mr. & Mrs. Akhlaq): 23 seconds
- Muhammad Basim Malik with Areeba Ahsan: 28 seconds
- Final event details and venue: 34.5 seconds

The four main invitation screens are the Bismillah, invitation wording, couple names, and final event details. The TAP TO OPEN frame remains available as the opening screen.

## Fixed venue destination
The Google Maps directions destination is fixed to the coordinates supplied by the user:
24.9252367, 67.1145927
The guest's current location is used only as the route starting point by Google Maps.

## Social preview
The WhatsApp/Open Graph image is `assets/whatsapp-thumbnail.webp` and displays the corrected name, Muhammad Basim Malik.

## Publish
1. Extract this ZIP.
2. Upload the contents of `basim-valima-github` to the root of the existing GitHub `valima` repository.
3. Replace `index.html` and the existing files inside `assets`.
4. Commit the changes and wait for GitHub Pages to publish.


Latest update: replace the repository contents with this package. The invitation video and WhatsApp thumbnail have been refreshed; navigation points are 00:06, 00:21, 00:26, and 00:33. The separate TAP TO OPEN overlay has been removed and autoplay is attempted on page load. Some browsers may still block background audio until the visitor interacts.
