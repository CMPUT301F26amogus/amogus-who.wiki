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
