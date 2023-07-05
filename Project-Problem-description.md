# Problem Description
Consider the situation of someone who needs to monitor their blood pressure and heart rate data.
Make a simple, attractive, intuitive, Android mobile app to track this data. Let us call this app: CardiacRecorder.<br>
Specifically, each measurement has the following fields:
<ul>
<li>date measured (presented in dd-mm-yyyy format)</li>
<li>time measured (presented in hh:mm format)</li>
<li>systolic pressure in mm Hg (non-negative integer)</li>
<li>diastolic pressure in mm Hg (non-negative integer)</li>
<li>heart rate in beats per minute (non-negative integer)</li>
<li>comment (textual, up to 20 characters)</li>
</ul>
 
Only the comment field may be left blank for a measurement.<br>
The app should allow the user to:<br>
<ul>
<li>show a list of measurements</li>
<li>add a new measurement (which always appends to the bottom end of the list)</li>
<li>view and edit the details of an existing measurement</li>
<li>delete a measurement</li>
<li>see unusual blood pressures highlighted or flagged.</li>
</ul><br>
Normal pressures are systolic between 90 and 140 and diastolic between 60 and 90.