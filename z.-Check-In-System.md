## Overview

The Rock check-in system is a set of Blocks that operates in cooperation with a non-persisted Workflow.  These blocks activate well-known Workflow "Activities" that manipulate the `CheckInState` object (stored in session).  The blocks then use the `CheckInState` object to control the flow of which block is displayed next.

[[Attachments/Checkin-System/blocks-workflow-checkinstate-diagram.png]]

From a high level the Rock McKinley v5 page-block flow for a successful check-in would be as follows.

<a href="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/Check-in-Page-Block-Flow-v5.png"><img src="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/s_Check-in-Page-Block-Flow-v5.png"></a>


⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ 
> WARNING!  The information below is for Rock v4 and earlier.  Rock v5 introduced the concept of Family Check-in and many new classes, properties and blocks were introduced that are not document here.

⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ 

From another perspective the Rock McKinley v4 flow for check-in would be as follows (as visualized by http://www.websequencediagrams.com/)

<a href="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/standard-checkin-sequence.gif"><img src="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/s_standard-checkin-sequence.gif"></a>


>Editor Note: Do NOT delete this sequence diagram markup below because I'm still hopeful that Github's Gollumn will begin supporting them again.  In the mean time I'm manually using the tool at www.websequencediagrams.com to generate an image for the markup.

```
{{{{{{ vs2010
    participant User
    Welcome-->WF: SaveState()
    User->+Welcome: *press search
    Welcome->-Search: redirect
    Search->User: show phone keypad
    
    User->+Search: *enter phone
    Search-->WF: ProcessActivity("Family Search")
    Search-->WF: SaveState()
    Search->-FamilySelect: redirect
    
    FamilySelect->User: show families

    User->+FamilySelect: *select family
    FamilySelect-->WF: ProcessActivity("Person Search")
    FamilySelect-->WF: SaveState
    FamilySelect->-ActionSelect: redirect
    
    ActionSelect->User: show family members
    
    User->+ActionSelect: *select action (check-in)
    ActionSelect-->WF: SaveState
    ActionSelect->-PersonSelect: redirect
    
    User->+PersonSelect: *select person
    PersonSelect-->WF: SaveState()
    PersonSelect->-AbilityLevelSelect: redirect
    
    AbilityLevelSelect->User: show the person's ability level options

    User->+AbilityLevelSelect: *select ability level
    AbilityLevelSelect-->WF: ProcessActivity("Ability Level Search")
    AbilityLevelSelect-->WF: SaveState()
    AbilityLevelSelect->-GroupTypeSelect: redirect
    
    GroupTypeSelect->User: show the person's group types

    User->+GroupTypeSelect: *select a group type
    GroupTypeSelect-->WF: SaveState()
    GroupTypeSelect->-GroupSelect: redirect

    GroupSelect->User: show groups

    User->+GroupSelect: *select group
    GroupSelect-->WF: ProcessActivity("Location Search")
    GroupSelect-->WF: SaveState()
    GroupSelect->-LocationSelect: redirect
    
    LocationSelect->User: show group's locations

    User->+LocationSelect: *select location
    LocationSelect-->WF: ProcessActivity("Schedule Search")
    LocationSelect-->WF: SaveState()
    LocationSelect->-TimeSelect: redirect
    
    TimeSelect->User: show times/schedules

    User->+TimeSelect: *select time(s)
    TimeSelect-->WF: ProcessActivity("Save Attendance")
    TimeSelect-->WF: SaveState()
    TimeSelect->-Success: redirect
    
    Success-->WF: SaveState()
      note over Success, User
      if printFromServer then socket print labels
      end note
      
    Success->User: go to person select or welcome
}}}}}}
```

### Standard Check-in Blocks

Currently there are eleven (11) standard Check-in Blocks (which inherit from `CheckInBlock`) that work together to create the check-in flow. They are logically ordered:

1. **Admin** - let's the admin choose an existing kiosk configuration and set of group types for which the kiosk will take attendance/check-in.
2. **Welcome** - displays a start/welcome screen with button for performing phone search
3. **Search** - a phone search screen
4. **FamilySelect** - lists all families found during the search
5. **PersonSelect** - lists all people (family members & related for check-in) that can be checked-in
6. **AbilityLevelSelect** - lists possible ability levels to choose for selected person.
7. **GroupTypeSelect** - lists all group types for the selected person
8. **GroupSelect** - lists all groups for the selected person and group type.
9. **LocationSelect** - lists all locations for the selected group.
10. **TimeSelect** - lists all applicable times for which the person can be checked in.
11. **Success** - a success screen and handles printing any needed labels; returns to Welcome page-block.


### Standard Check-in Workflow Activities & Actions

As seen in the diagram above, these six (6) _standard_ check-in workflow `Activities` are invoked (by name) by the check-in blocks. The Activities are:

1. **[Family Search](z.-Check-In-System#activity-family-search)** 
2. **[Person Search](z.-Check-In-System#activity-person-search)** 
3. **[Ability Level Search](z-.Check-In-System#ability-level-search)**
4. **[Location Search](z.-Check-In-System#activity-location-search)** 
5. **[Schedule Search](z.-Check-In-System#activity-schedule-search)** 
6. **[Save Attendance](z.-Check-In-System#activity-save-attendance)**
7. **[Load Schedules](z.-Check-In-System#activity-load-schedules)**
8. **[Schedule Select](z.-Check-In-System#activity-schedule-select)**
9. **[Create Check-Out Labels](z.-Check-In-System#activity-create-check-out-labels)**

Each Activity is comprised of a list of `Actions` -- and those actions are automatically fired when an Activity is invoked.

An organization can modify the Actions for any of those known check-in Activities to change the behavior of the check-in system logic without changing or breaking the standard flow.  New actions can be developed or installed as needed using Rock's Plugin system.

#### Activity: Family Search

Actions:

1. Find Families - finds families that have the phone number matching what was searched.

#### Activity: Person Search

Actions:

1. Find Family Members - family members are added to the `People` collection of the selected family in the `checkInState.CheckIn.Families` list
2. Find Relationships - adds people for whom family members have the 'CanCheckin' attribute
3. Load Group Types - for each GroupType that the `checkInState.Kiosk` performs check-in for, this action adds that GroupType to each person's list of GroupTypes
4. Filter GroupTypes by Age - removes the GroupTypes from each family member that are not specific to their age
5. Filter GroupTypes by Grade -
6. Load Groups -
7. Filter Groups by Age -
8. Filter Groups by Grade -
9. Load Locations -
10. Filter Locations by Threshold -
11. Remove Empty Groups -
12. Remove Empty Group Types
13. Remove Empty People - remove any person who does not have a GroupType associated with them
14. Load Schedules - 
15. Update Last Attended - sets the `LastCheckIn` value for each person

#### Activity: Ability Level Search

Actions:

1. Filter Groups by Ability Level (person may have changed their ability level prior to this)
2. Filter Active Locations -
3. Remove Empty Groups -
4. Remove Empty Group Types -
5. Set Available Schedules -

#### Activity: Location Search

Actions:

1. Load Locations
2. Filter Active Locations
3. Remove Empty Groups
4. Update Last Attended

#### Activity: Schedule Search

Actions:

1. Load Schedules

#### Activity: Save Attendance

Actions:

1. Save Attendance
2. Create Labels

#### Activity: Load Schedules

Actions:

1. Load Schedules

#### Activity: Schedule Select

Filters the locations, groups, and group types by the selected schedule(s) in Family Check-In 

Actions:

1. Filter Locations By Schedule
2. Remove Empty Locations 
3. Remove Empty Groups
4. Remove Empty Group Types
5. Set Available Schedules
6. Remove Previous Checkins

#### Activity: Create Check-Out Labels

Creates the labels to be printed during check-out 

Actions:

1. Create Labels


### Workflow Actions Uncovered

To get a better idea of how Actions inter-operate with the `CheckInState` object, let's examine the `Execute` method for the single "Find Families" Action of "Family Search" Activity.  [Details on creating a custom Action](Check-In-System#developing-custom-check-in-system-actions) are described below, so without getting into too much detail on what else is going on, you'll see on line 10 the phone number that was entered by a user (`checkInState.CheckIn.SearchValue`) is being used to find matching families.

```csharp
1:  var checkInState = GetCheckInState( action, out errorMessages );  
2:  if (checkInState != null)  
3:  {  
4:    if ( checkInState.CheckIn.SearchType.Guid.Equals( new Guid( SystemGuid.DefinedValue.CHECKIN_SEARCH_TYPE_PHONE_NUMBER ) ) )  
5:    {  
6:      using ( new Rock.Data.UnitOfWorkScope() )  
7:      {  
8:        var personService = new PersonService();  
9:        var memberService = new GroupMemberService();  
10:        foreach ( var person in personService.GetByPhonePartial( checkInState.CheckIn.SearchValue ) )  
11:        {  
12:          foreach ( var group in person.Members.Where( m => m.Group.GroupType.Guid == new Guid( SystemGuid.GroupType.GROUPTYPE_FAMILY ) ).Select( m => m.Group ) )  
13:          {  
14:            var family = checkInState.CheckIn.Families.Where( f => f.Group.Id == group.Id ).FirstOrDefault();  

```

In lines 17-21, a new family is set up and then on line 22 it's added to the CheckInState's Families collection (`checkInState.CheckIn.Families`).

```csharp
15:            if ( family == null )  
16:            {  
17:              family = new CheckInFamily();  
18:              family.Group = group.Clone( false );  
19:              family.Group.LoadAttributes();  
20:              family.Caption = group.ToString();  
21:              family.SubCaption = memberService.GetFirstNames( group.Id ).ToList().AsDelimited( ", " );  
22:              checkInState.CheckIn.Families.Add( family );  
23:            }  
24:          }  
25:        }  
26:      }  
27:      if ( checkInState.CheckIn.Families.Count > 0 )  
28:      {  
29:        SetCheckInState( action, checkInState );  
30:        return true;  
31:      }  
32:      else  
33:      {  
34:        errorMessages.Add( "There are not any families with the selected phone number" );  
35:      }  
36:    }  
37:    else  
38:    {  
39:      errorMessages.Add( "Invalid Search Type" );  
40:    }  
41:  }  
42:  return false;
```

Lastly, on line 29, the updated checkInState is set into the current session's check-in state and the `Execute` method returns true.

This is the kind of thing that the `CheckInState` object is used for during a check-in session.


## Developing Custom Check-In System Actions

Similar to what's described in the [Custom Workflow Actions](Workflow#custom-workflow-actions) section, custom check-in workflow Actions need to inherit from the `CheckInActionComponent` class and implement the required `Execute()` method to function properly with the check-in system.  This will give the Action access to the `CheckInState` instance which represents the state of a person checking in.  Inside the `Execute()` method of a custom check-in action you'd probably want to do something like this:

```csharp
        var checkInState = GetCheckInState( action, out errorMessages );
        if ( checkInState != null )
        {
            // Do something relevant 
            // <your code here>

            SetCheckInState( action, checkInState );
            return true;
        }
        return false;
```

For example, if we look at the code for the `RemoveEmptyPeople` action, we will see the people in each families in the CheckInState who have no GroupTypes are removed from the family for that particular check-in attempt.  This is done so their names do not unnecessarily clutter the screen (since they cannot be checked into anything anyhow).

```csharp
    public override bool Execute( Model.WorkflowAction action, Data.IEntity entity,
        out List<string> errorMessages )
    {
        var checkInState = GetCheckInState( action, out errorMessages );
        if ( checkInState != null )
        {
            foreach ( var family in checkInState.CheckIn.Families.ToList() )
            {
                foreach ( var person in family.People.ToList() )
                {
                    if ( person.GroupTypes.Count == 0 )
                    {
                        family.People.Remove( person );
                    }
                }
            }

            SetCheckInState( action, checkInState );
            return true;
        }

        return false;
    }
```

## The `CheckInState` Class

This class is pretty important to understand so let's examine the properties of this class a layer at a time.

[[Attachments/Checkin-System/checkinstate-class-diagram.png]]

### CheckInState Properties

* **CheckIn** - (CheckInStatus) object which has the `SearchType` that was performed, the `SearchValue`, and the list of `Families`.
* **Kiosk** - (KioskStatus) object which has the `Device` of the kiosk, a list of `KioskGroupTypes`
The `CheckInState` has a `Kiosk` property.

Let's look at this next layer a little closer...

[[Attachments/Checkin-System/checkinstate-class-diagram-layer2.png]]

### CheckInState.CheckIn Properties

* **ConfirmSingleFamily** - (bool) indicates whether or not the search that results in a single family match should be confirmed before proceeding to the next step.
* **Families** - (List<CheckInFamily>) this is a list of families that matched the family search.
* **SearchType** - (`DefinedValue`) the kind of search being performed (such as "Phone Number", "Barcode", etc.).
* **SearchValue** - (string) the search value (a particular phone number, a barcode id, etc.)
* **UserEnteredSearch** - (bool) indicates whether or not a person entered the search value; false if it was via a scan of some sort.

### CheckInState.Kiosk Properties

* **Device** - the Rock Device model class
* **HasActiveLocations** - (bool) a flag that indicates whether or not there are **any active** (open) locations associated with the kiosk.  If false, it means the event is essentially 'closed'.
* **HasLocations** - (bool)  a flag that indicates whether or not there are **any** locations associated with the kiosk.
* **KioskGroupTypes** - (List<KioskGroupType>) this is a list of classes (GroupTypes) associated with the kiosk.

### All Layers of CheckInState

Here's a diagram depicting all the significant layers and properties of the CheckInState for your reference.  You can also find this class diagram in the Rock solution (called `CheckInStateClassDiagram`).

<a href="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/checkinstate-class-diagram-layer-all.png"><img src="https://raw.githubusercontent.com/wiki/SparkDevNetwork/Rock/Attachments/Checkin-System/s_checkinstate-class-diagram-layer-all.png"></a>


## Custom Check-In Blocks

So what if you want to change the flow of the check-in process?  For this you will need to...

1. Be sure to run the play-data scripts mentioned on the [Installing Rock - Play Data](Installing-rock-chms#play-data) page.  Namely the `Populate_Three_Families.sql` script.
2. TODO

>TODO: Complete this section with additional guidance.

# Appendix for Centralized Check-In Notes

With an auto (best match) centralized check-in system, you'll need to configure the workflow actions slightly differently.

1. Family Search - Actions:
   1. Find Families

2. Person Search - Actions:
    1. Find Family Members
    2. Find Relationships
    3. Load Group Types
    4. Filter by Age (Group Types)
    5. Filter by Grade (Group Types)
    6. Remove Empty People
    7. Update Last Attended

3. Group Search - Actions:
   1. Load Groups
   2. Update Last Attended

4. Location Search - Actions:
   1. Filter Groups by AbilityLevel (person may have changed their ability level prior to this)
   1. Load Locations
   1. Filter Active Locations
   1. Update Last Attended
   1. Filter Location Groups by Special Needs
   1. Filter Location Groups by LastName
   1. Remove Empty Locations

5. Schedule Search - Actions:
   1. Load Schedules

6. Save Attendance - Actions:
   1. Save Attendance
   2. Create Labels

## Labels and Name Tags

To understand how the check-in system labels and name-tags work, read the chapter on [Creating Zebra Check in Labels](Creating-Zebra-Check-in-Labels).