# UI Expectations of data

Campsite Details Page:
- Campsite Name
- Campsite Location
- Campsite Rating
- Campsite Occupancy
- Campsite Address
- Campsite Tags
- Campsite TOS
- Any additional Campsite Details

FORMATTING MESSED UP SEE HERE: https://docs.google.com/document/d/1FFzQ10_AajcFNiQZ9K8MoYUcVM3sZbX_gnGq7XXQTa0/edit?tab=t.0 


How Does each View connect to the model? / What does each view need out of the Model?
What is my User ID, is the User an Entrant, Owner, or Admin
On startup:
Get device ID
Get userId(device ID) (needs to be pulled from hardware, model team job)
If exists in database
Route to each homepage
If not in database
Route to Registration page
Registration page
addUser()
Edit Profile
Returns: 
User -> Name: String, Email: String, Phone: Int, Notification preference: Bool
getUser(), gets the user info of this device
Search
Returns: 
List of campsites
Campsite -> campID: Int, rating: Float, max occupancy: Int, location: String, TOS: String, details: String
Function
searchCampsite(campsiteName: String)
Campsite Details View
Returns: 
Campsite -> campID: Int, rating: Float, max occupancy: Int, location: String, TOS: String, details: String
inLottery : Bool
(Model holds a campsiteToBeDisplayedisplayed)
Functions:
getCapmsiteToBeDisplayed()
Returns a campsite to be displayed 
getAmIInLottery(userID, campID)
Returns bool
My Notifications Page
Return: 
List of notifications (can get by uid)
Notification - content: String
Functions: 
getMyNotifications()
Grabs a list of notifications tied to the uid
My Reservations
Return:
List of active (current) reservations

List of reservations 
Reservations - reservationID: Int, relatedCampsite: campsiteID, startdate: Date, endDate: Date, amount of occupants: Int 
List of inactive (previous) reservations
List of reservations
Reservations - reservationID: Int, relatedCampsite: campsiteID, startdate: Date, endDate: Date, amount of occupants: Int 
Functions:
getMyActiveReservations()
getMyInactiveReservations()
userMyLotteries
Return:
List of active lotteries
Lottery - lotteryID: Int, Status : (win/loss/pending), associatedCampsiteIDS: List of( campID: Int)
List of inactive lotteries
Functions:
getMyActiveLotteries()
getMyInactiveLotteries()

Reserve Campsite
Return:
(same stuff of campsite details)

My Campsites
Return:
List of campsites
Functions:
getOwnedCampsitesByUID()

My Reservations
Returns:
List of Reservations
Reservation -> registrationID: Int, campID: Int, campName: String, campLocation: String, occupants: Int, 
Functions:
getMyPastReservations(uid)
getMyCurrentReservations(uid)
getMyPendingReservations(uid)
Get pending, past, and upcoming by UID() (seperate functions each)
ownerMy Lotteries
Lotteries also need entrant counts, winners and expiry dates (all can be read)
Get lottery by uid
Set next lottery to view in model



What info does the model need from view? / What Model does with View input?
Registration:
AddUser(name,phone number,email,role)

Profile actions:
DeleteSelf()
Set profile data (all known fields)

Join and leave lotteries functions (check uid and remove them)

Cancel reservation by RID

Confirm/Cancel Lottery by LID

Make Reservations

Add campsite (see mockup for provided data)

Edit Campsite

Edit Lotteries


# Model Function Provisions
- getCampsite(campsiteId: Int) -> Campsite
   - pulls a campsite of campsiteId from the database and returns a Campsite object
   - for the intents of retrieving campsite information

- getCampsites(ownerId: Int) -> listOf<Campsite>
   - pulls campsites belonging to the ownerId from the database and returns a list of Campsite objects
   - for the intents of retrieving campsite information to display

- editCampsite(oldCampsite: Campsite, newCampsite: campsite) -> Unit
   - changes an instance of oldCampsite into newCampsite within the database

- getLottery(lotteryId: Int) -> Lottery
   - pulls a lottery of lotteryId from the database and returns a Lottery object
   - for the intents of retrieving information to display
