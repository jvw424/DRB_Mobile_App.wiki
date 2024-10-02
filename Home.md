# Form Submission Flow
Below are the instruction to complete a daily revenue report from start to finish. The instructions will also cover edge cases and special features of the form.

## Selecting a Location
To start filling out a form a location must be selected. Currently there are 2 ways to select a location.

<div  style="display: flex; align-items: flex-start;">
 <img src="geolocate.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

1. **Select Location** - brings up a list of options to choose from
2. **Locate Me** - Uses the devices current location to automatically select which parking site the user is at

> Note: after initial testing the **Select Location** option will be removed and only location will be used


## Beginning a new Sequence

If the selected location has no sequences or a new sequence needs to be added hit the "Add Sequence" button at the bottom of the display to pull up this dialogue:
<div  style="display: flex; align-items: flex-start;">
 <img src="sequence.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

- Give the Start Number and current Cash on Delivery values
- Choose the ticket color and the time of the last credit transaction

> The ability to link multiple sequences to one credit card transaction list is possible. Sequences with active credit lists display above the cancel and submit buttons.

## Continuing on an existing Sequence
If the selected location already has a sequence or multiple. Add an attendant and click the desired sequence to continue:
<div  style="display: flex; align-items: flex-start;">
 <img src="attendant.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>


## Basic Form Filling
<div  style="display: flex; align-items: flex-start;">
 <img src="shortTimes.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

- The only required fields are Rate and End Number
- Complete the form as necessary. There is even ability to add short times and their values
- The totals at the bottom automatically update


## Add a Rate Change

- Over the course of the day parking prices might need to be raised or lowered for the same sequence. This is possible through the "Add Rate" button at the bottom.
- Similarly, a rate might not change throughout the day, but an attendant change might occur this is handled through the same button as well
  
The add rate button opens the dialog on the left and the results of changing attendant are on the right:


<div  style="display: flex; align-items: flex-start;">
 <img src="nextRate.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
 <img src="rate2.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

## Handling Sequence Additions
To edit another sequence in the same day. Hit the "Form Plus" icon in the top right it will open a series of prompts:

<div  style="display: flex; align-items: flex-start;">
 <img src="nextSequence.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
 <img src="chooseSeq.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
 <img src="seq2.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

1. Similar to the rate change a new Attendant can be added to the next sequence
2. Choose from available sequences or add a new one
3. Landing page for next sequence

## Submitting
To complete fill out the total cash collected, the deposit bag #, and if credit transactions occurred the time of the last transaction.

<div  style="display: flex; align-items: flex-start;">
 <img src="breakdown.jpg" alt="Dashboard" width="300" style="margin-right: 20px;"/>
</div>

There are dropdowns to:
- Edit Attendant Shift Times
- View tabular breakdown
- Add notes 

