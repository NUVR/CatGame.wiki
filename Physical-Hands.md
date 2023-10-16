# Basic Setup #

For physical hands to work, you will need to add colliders and a rigid body to each of your hands. For now, set the rigid body to kinematic.
 
You will now see that other physics bodies with rigid bodies can now interact with your hands. However, your hands will still pass through static colliders, such as the table or the floor.

# Physics Settings #
 
To get more realistic collision results, try changing the settings to the following.

Set default solver iterations to 25, the default solver velocity iterations to 15, and make sure that enable adaptive force is active.
 
![image](https://github.com/NUVR/CatGame/assets/43555399/f47b31e4-7b86-43a3-b7a2-b3a8db60eb1a)

Change the friction type to one directional.

![image](https://github.com/NUVR/CatGame/assets/43555399/052f87a6-4eb7-4092-95b5-46eb7dbbbc39)
 
Change the solver to Temporal Gauss.
 
![image](https://github.com/NUVR/CatGame/assets/43555399/208e3e13-e684-49bb-af45-9775f6320e50)

Finally, in the time settings, change the time step from 0.02 seconds to 0.01 seconds.

![image](https://github.com/NUVR/CatGame/assets/43555399/cfe0dc92-a19f-41ee-b1e1-e42d8bd5b55c)

 
 
 
 
 
# Adding Proper Static Collisions #
 
In order to have our hands collider with static objects, we will need to move them with velocity, as opposed to having them parented to the controllers.

Therefore, the first step we will take is to unparent the models from the controllers.
 
 
![image](https://github.com/NUVR/CatGame/assets/43555399/c3442d19-5df4-4e1a-9c59-62e234f634cc)

 
On each of the hand presences, add a rigid body and new hand presences physics script.
 
![image](https://github.com/NUVR/CatGame/assets/43555399/92f79fdb-a100-4aa2-a986-1a72142e34fc)
 
In the newly created script, change update to fixedUpdate.
 
 
![image](https://github.com/NUVR/CatGame/assets/43555399/cc3cce23-501d-423a-8f4d-727229fb5a51)

 
Add a public transform field called target and a private rigid body field. Set the rigid body to the game objects rigid body on start.
 
![image](https://github.com/NUVR/CatGame/assets/43555399/ed3edb84-a007-48eb-9de4-2332b3493a16)

 
On every fixed update, set the velocity of the rigid body to the distance to the target over the fixed delta time.
 
 
![image](https://github.com/NUVR/CatGame/assets/43555399/f526b81b-9d8d-40a2-a1b1-e69ef003fbdf)

 
Now just assign the correct controllers as the targets, set the hands rigid bodies to non-kinematic and the models will be tracked to their position. However, there are still a few things that need to be fixed.
 
# Fixing Collision and Rotation Errors #
 
The first issue you will notice is that the hands are colliding with each other. To address this, we will assign each hand to their own layer as follows.
 
 
 
While we are here, lets also create a Player layer so that our hands do not collide with our character controller collider.

![image](https://github.com/NUVR/CatGame/assets/43555399/9cf19805-445a-4328-b1bd-d1dcde853c43)

In physics settings, uncheck both for player and self-collision for left and right hand layers.
 


![image](https://github.com/NUVR/CatGame/assets/43555399/93ecb0bf-1bc3-4e68-86b7-b8d49d02b270)

In order to fix the rotation as well, we will need to update the angular velocity of the object as follows.
 


![image](https://github.com/NUVR/CatGame/assets/43555399/2f1f15ba-4789-4e75-bc25-68ae0ac38ced)
 

We now should be able to move our hands around and have them interact with static colliders.

