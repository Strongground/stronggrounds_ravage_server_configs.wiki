## Editor preconditions
In editor, place static objects that should resemble resource material stacks ingame. These objects need some variables added to them in order to be handled by the script:

    this setVariable ["edn_is_resource", true, true]
    this setVariable ["edn_resource_type", "edn_Cinderblock", true] (for example)
    this setVariable ["edn_resource_capacity", 30, true] (for example)
    this setVariable ["edn_resource_amount", 30, true] (for example)
    this setVariable ["edn_resource_respawn_delay", 1800, true] (for example)
    this setVariable ["edn_resource_emptied_timestamp", "", true]

## Inside the script

### Preconditions

An array "edn_resource_vehicles" is defined to contain classnames of vehicles which should be able to load resource materials. Currently it also defines a load capacity for each vehicle, but this should instead be solved using the config of the vehicles, since they already define inventory capacity.
An option for overriding this with a custom value could be possible.
A variable "edn_resource_load_range" is defined that contains a Number which is interpreted as the radius in meters around a resource object, in which a vehicle has to be to allow resource loading.

### Current implementation

In a while loop, every few seconds all static objects on the map are iterated in a forEach, evaluated if they have the variable "edn_is_resource = true". This could be possibly replaced by a one-time iteration at start of the mission and save all "edn_is_resource = true" objects into an Array, using that instead. This should speed up the process since not all static objects on the map are iterated every few seconds.

Every few seconds, a check is performed if a suitable vehicle is nearby one of the resource objects. A suitable vehicle is defined by additional checks:
- One or more vehicles must be inside "edn_resource_load_range" radius of resource object.
- At least one of these vehicles must be one, that is defined in "edn_resource_vehicles".
- At least one of these vehicles must have free inventory space.
- If more than one vehicle satisfies these conditions, pick the one that is nearest to the resource object.

If this evaluation results in a vehicle, "addAction" is called on the iterated resource object to add a "load resource into vehicle" action. This action starts a chain of events and possibilities:

Once a second, the following happens:
- a) "edn_resource_amount" of the resource object is reduced by 1. Maybe the player will be locked in some animation while this is happening.
- b) The vehicles inventory receives 1 EDN Fortification build material, according to the "edn_resource_type" of the resource object.
- c) Until player aborts the operation, the inventory of the vehicle is full or "edn_resource_amount" of the resource object is "0", this continues.

If the player aborts the operation, he can immediately resume, since all preconditions are still met.  
If the vehicles inventory is full, the addAction condition has turned false, since the vehicle no longer satisfies the conditions described above. The addAction is removed.  
If the resource has been depleted (a.k.a "edn_resource_amount" == 0), multiple complex things are done:  
- a) "edn_resource_emptied_timestamp" is set to the current time (in seconds resolution, if possible).
- b) The objects simulation status is set to "false" (if applicable)
- c) The objects position on the z-axis (height over ground) is set to -100m to make it appear invisible, but not let it fall into oblivion either.
- d) The resource objects reference is appended to an array "edn_resource_check_respawn".

The aforementioned array is periodically checked (low latency, something like every 10 seconds). For each element, the delta between current time and "edn_resource_emptied_timestamp" is calculated. If this delta is >= "edn_resource_respawn_delay", some operations are done:
- a) The objects simulation status is set to "true" (if applicable)
- b) The objects position on the z-axis (height over ground) is set to ground level.
- c) The resource objects reference in "edn_resource_check_respawn" is removed.
- d) "edn_resource_amount" is set to "edn_resource_capacity".

### Visual display of resources on vehicle

### Unloading of resources