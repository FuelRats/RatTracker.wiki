Welcome to the RatTracker wiki!

This is not so much a Wiki yet, as it is an overview of the vision of the project, and the planned feature set for 1.0. Eventually, this is where you'll come for documentation.

# Overall purpose

The RatTracker is meant to assist rats on their rescues by:
* Providing a means to keep track of their rescue, in the form of an active case display and overlay
* Assist in reporting back to Dispatch on progress, through parsing NetLog data and detecting friend/wing requests from the client.
* Help resolve instancing problems by detecting common reasons for failing to instance.
* Provide a clearer interface to current cases (Through the active case list) and simplifying jump count calculations (Through EDSM coordinate queries, jump count approximation, hotkey copy to clipboard of system name, and "Report ready for case" feature)

## Features
* Active cases display (Populated datagrid through polling the API for rescues where open=true)
* Case detail display (Clicking a case in the datagrid displays detailed information about client)
* Active case tracking (When assigned to a case, populates a MyClient instance and keeps track of your progress on the rescue)
* Overlay (Containing active case info during rescues, and a statistics summary when not. (Or it can go away while not on a case))
* Dispatch board (?)
* Paperwork submission


# Active Case workflow
RT begins tracking a case when it receives an assignment message through the Websocket connection, or when it notices that an active rescue has the rat it belongs to assigned to it.
At that point, RT initializes ClientInfo (A globbed var of type ClientInfo). ClientInfo contains a link to the Rescue object on the case board. Updates to the Rescue is either polled, or received through rescue:update messages over WS.
In addition to the Rescue data, RT tracks friend, wing, system, beacon and instance status for the rats on the case. These are non-persisted data that doesn't exist in the API - they are live status messages that travel over the WS message bus, synchronizing the dispatch board(s), other rats on the case using RT, and Mecha 2.0 (Who forwards notification of FR+/WR+/etc to the IRC channel)
When the rescue closes (Its status is set to closed), the ClientInfo is purged and the case display goes inactive. This should normally only happen after PW is filed.

Two sets of UI elements are linked to the ClientInfo data - the overlay and the main UI contains three sets of buttons with their background brush linked to the RatState model. ClientInfo contains three instances of this model, each which should be statically linked to the rat IDs in the rescue. (There may be 1-3 rats assigned to a case)

