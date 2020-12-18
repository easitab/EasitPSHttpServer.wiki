# Configuration example - Event handler

## Item event handler

In order to export an item to EasitPSHttpServer you will need an event handler that uses the action Export item. The following screenshots and details gives you a example for an event handler that exports an item from Easit GO to EasitPSHttpServer when the item is created.

### Listen to

In this example we will listen to the event *ON_AFTER_ITEM_SAVE*. This event takes place after every change to the item have been saved in the database and therefore ensures us that the items data will not be changed after the export is done. For example, if you have a event handler running on *ON_ITEM_SAVE* the item may be updated by another event handler running after "yours".

<table cellpadding="1" cellspacing="1">
    <tr>
        <td style="text-align:center">ENG</td>
        <td style="text-align:center">SWE</td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="eventHandler-listenTo-eng" src="img/eventHandler-listenTo-eng.png" /></td>
		<td style="text-align:center"><img alt="eventHandler-listenTo-swe" src="img/eventHandler-listenTo-swe.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
</table>

### Modified fields

The event handler will on run if the field *Created* is changed. If this field is not changed for the item the event handler will not run.

<table cellpadding="1" cellspacing="1">
    <tr>
        <td style="text-align:center">ENG</td>
        <td style="text-align:center">SWE</td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="eventHandler-modifiedFields-eng" src="img/eventHandler-modifiedFields-eng.png" /></td>
		<td style="text-align:center"><img alt="eventHandler-modifiedFields-swe" src="img/eventHandler-modifiedFields-swe.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
</table>

### Field rules

The field *Created* have to changed in the way we define it. In the example above we specify that the field need to be *NOT EMPTY* after the item have been saved to the database. We do not care what the fields value was before the change.

<table cellpadding="1" cellspacing="1">
    <tr>
        <td style="text-align:center">ENG</td>
        <td style="text-align:center">SWE</td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="eventHandler-fieldrules-eng" src="img/eventHandler-fieldrules-eng.png" /></td>
		<td style="text-align:center"><img alt="eventHandler-fieldrules-swe" src="img/eventHandler-fieldrules-swe.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
</table>

### Actions

In this event handler we are using the action *Export item* when the event handler runs. We have configured the action to export the item to EasitPSHttpServer running on localhost listening on port 9080. In our setup of EasitPSHttpServer, the default setup, we use the value specified as *Identifier* to know what script to run from EasitPSHttpServer. This event handler will trigger a script called *addADUser.ps1*.

<table cellpadding="1" cellspacing="1">
    <tr>
        <td style="text-align:center">ENG</td>
        <td style="text-align:center">SWE</td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="eventHandler-actions-eng" src="img/eventHandler-actions-eng.png" /></td>
		<td style="text-align:center"><img alt="eventHandler-actions-swe" src="img/eventHandler-actions-swe.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="eventHandler-actions-details-eng" src="img/eventHandler-actions-details-eng.png" /></td>
        <td style="text-align:center"><img alt="eventHandler-actions-details-swe" src="img/eventHandler-actions-details-swe.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
</table>