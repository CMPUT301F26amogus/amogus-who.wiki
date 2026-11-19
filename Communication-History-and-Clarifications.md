Q. Are all user stories required? Map and Messaging fits under 'wow' factor, but is also in the user stories
A. Yes. All user stories are required. I saw that some user stories about map and messaging are confusing, though. Let me clarify.

US 02.01.02 As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.
I would interpret that this only shows the campsite location on the map. Does not require additional fancy features.

WOW factor:
Entrants can view a map of their past and active reservations. (More like a user history.)
Entrants can view campsites on a map within a selected radius from their device location. (The general one doesn't ask this.)

Q. Lottery is first come first served? So just a queue?
A. No, it’s not a queue. The order in which people join the waiting list doesn’t matter.

Entrants join the waiting list during the registration period.
When the registration period ends, the system randomly draws N winners (N is set by the owner, US 02.04.05 / US 02.05.01).
Winners are notified (US 01.03.01), and so are non-winners (US 01.03.02).
Winners then reserve on a first-come first-served basis. Whoever books first gets their dates; later winners only see the remaining dates, and they can decline if nothing works (US 01.04.03).

Example: a lottery lists two campsites, Alpha and Beta (a multiple campsite lottery, US 02.04.02), each available for two weekends, so there are 4 bookable slots. The system draws 5 winners. The first four to book take the four slots, and the fifth winner finds nothing left and declines. This is Scenario 1 in the problem description.

Q. Can a entrant re-rate a campsite upon subsequent visits
A. Yes.

Q. Where does the QR Code go?
A. A campsite owner can download the QR code as an image file so that they can print it out and print it on a poster. The QR code can be shown when the user wants to share the campsite's detailed info in the app as well. So the scenarios are like:

1. A campsite owner registers a campsite. The QR code is generated automatically and shown on the owner’s campsite details screen. The owner can download it as an image file.
2. An app user finds that post in the app. They decide to share the post's QR code as an image.
3. A user scans the QR code. The QR code lets the user navigate to the campsite's detailed information so that they can check the details. This page should also show a " Join the waiting list" button as well if the campsite has an active lottery.

FYI: During the entire project period (that means, throughout all the parts), you should update CRC cards, UI mock-ups, Storyboards, and Product Backlog properly based on your codebase and progress. If you do not update those things, you will lose points.

Q. US 03.11.01 -- What does it mean for an admin to be a campsite owner or entrant?
A. Any admin can be their own campsite owner or entrant. They do not pose as another campsite owner or another entrant.

Q. Can a review be independent of a rating?
A. This is for us to decide for our design.