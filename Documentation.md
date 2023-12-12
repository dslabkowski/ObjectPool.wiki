# Table of context
* [Start](#1)
  * [How to create an object pool](#1)
  * [Initial settings](#2)
* [Functions](#3)
  * [Add Actors to Pool](#4)
  * [Spawn Actor from Pool](#5)
  * [Return Actor to Pool](#6)
  * [Get Active/Inactive Actors from Pool](#7)
  * [Get Pool Size](#8)
  * [Has Pool Free Actor](#9)
  * [IsActorInUse](#10)
* [Dispatchers](#11)
  * [On Actor Spawned from Pool](#12)
  * [On Actor Returned to Pool](#13)
* [Interface](#14)

***

## Start


### How to create an object pool. <a name="1"></a>  
To create an object pool, simply add an ObjectPool component to any actor or use the Add Component by Class function.  
![image](https://user-images.githubusercontent.com/70235910/147883754-be23ecc1-fc91-406e-8cc3-cef7f77c8a4e.png)
![image](https://user-images.githubusercontent.com/70235910/147885579-56f71b5f-b189-487f-a163-7205b0d57315.png)

### Initial settings <a name="2"></a>
* **SpawnPoolObjectsOnBeginPlay** - Specifies whether the pool should be filled at BeginPlay time. If false you have to fill it yourself during the game using _AddActorsToPool_ function.  
* **PoolActorClass** - Specifies what class of actors to be in the pool. It cannot be changed during the game.  
* **InitialPoolSize** - If the variable **SpawnPoolObjectsOnBeginPlay** is true, as many actors will be created as this variable is set to.  
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/a8865653-6703-4ffc-8856-c02c5e297166)

***

## Functions <a name="3"></a>


* **Add Actors to Pool**  <a name="4"></a>  
_Adds the specified number of actors to the pool._ \
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/a1f5cb01-6b59-4ece-a53d-1edf3e64aa94)


* **Spawn Actor from Pool**  <a name="5"></a>  
_Returns and "spawns" an actor from the pool. If the pool is empty or all in use and the input variable "SpawnActorIfPoolIsEmpty" equals false the function will return nullptr._  
_This function: **show an actor, enable collisions, and turns on tick**._   
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/181bab5e-fe32-4ec5-ae78-200b8ce4fdb8)


* **Return Actor to Pool**  <a name="6"></a>  
_Function that returns actor back to the pool._  
_This function: **hide an actor, disable collisions, and turns off tick**._  
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/1635769c-8464-44da-b977-7fd1bca6c2ca)


* **Get Active/Inactive Actors from Pool**  <a name="7"></a>  
_Functions that returns array of active/inactive actors in the pool._  
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/d0924d7b-808a-449f-a357-16b85e5b7e62)


* **Get Pool Size**  <a name="8"></a>  
_Return total number of actors in the pool._  
![image](https://user-images.githubusercontent.com/70235910/147885458-9640052a-9f53-43b8-9e46-534065804bdc.png)


* **Has Pool Free Actor**  <a name="9"></a>  
_Returns whether the pool has at least one free actor._  
![image](https://user-images.githubusercontent.com/70235910/147885495-ca62ef87-b356-48f3-b733-da7f0fcbf136.png)


* **Is Actor in Use**  <a name="10"></a>  
_Is given actor used by this pool right now?_  
![image](https://user-images.githubusercontent.com/70235910/147885504-32018b0b-3bcb-4553-b51b-92e6c2872c9d.png)

***

## Dispatchers <a name="11"></a>


* **On Actor Spawned from Pool** <a name="12"></a>  
_Dispatcher, which is called each time an actor is pulled from the pool._  
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/f7789001-c545-45a0-b98f-a206f9c86b49)


* **On Actor Returned to Pool** <a name="13"></a>  
_Dispatcher, which is called each time an actor returns to the pool and becomes inactive._  
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/743d4239-6b4e-45f6-90f7-2ebd0c851f9d)

***

## Interface <a name="14"></a>
Interface can be added to the actor that is used in the pool. Called when the actor is Spawned/Despawned from the pool. \
![image](https://github.com/dslabkowski/ObjectPool/assets/70235910/73f27bfc-9a8f-4f9e-995c-3b56762185ad)
