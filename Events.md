Events are used to drive things like zone refresh, world tic, and changes in item placement.


## Tics
The Tics global object controls repeating timed events like world tic and zone refreshes.

###World Tic
This tic drives mob movement and random speech. The event emitter for this tic can be accessed like this:

var WorldQueue = Tics.findQueue('world');
WorldQueue.event.on('world', function() {
  // do a thing when the world tics over
});

###Zone tics
Each zone also has it's own tic that drives zone respawn tasks. They can be accessed similarly to the world tic if you know the zone id (zid in the Zones table):

var zoneQueue = Tics.findQueue('zone' + zoneId);
zoneQueue.on('zone' + zoneId', function() {
  // do a thing when the zone respawns
});

Note: the zone tic interval is configurable for each zone so they may not all tic at the same time.

##Container events
Containers are anything that can hold items. Character inventory, equipment slots, rooms, and container objects are all considered containers. The Containers global object fires events in response to changes in item disposition.

###itemMove
The itemMove event is triggered whenever an item moves from one container to another. To access this event:

Containers.event.on('itemMove', function(session, item) {
  // respond to the item moving
});

Note that the session of the character responsible for the move is passed as an argument, as is the item object being moved.