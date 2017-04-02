# **Basic Schump**

A very basic tutorial on how to implement basic Schump mechanics using Simple ECS. This tutorial assumes basic Unity knowledge.

## Script Templates

Before you open unity, if you haven't already done so add the Simple ECS script templates to the folder below.

![templates](https://cloud.githubusercontent.com/assets/21060636/24497000/5558ccf0-157d-11e7-8051-77c22e7ff0a9.png)

This will make adding Entity Components and Systems simple as next time you open Unity you can create them by right clicking the project panel as shown below.

![screen](https://cloud.githubusercontent.com/assets/21060636/24497026/6398b938-157d-11e7-82ee-53f5202eb842.png)


## Scene Setup

Add the ECS folder to your project and check the Script Execution Order Settings found in 

Edit/ProjectSettings/Script Execution Order.

![scee](https://cloud.githubusercontent.com/assets/21060636/24445934/132bee08-14af-11e7-859b-50b431b9e0f3.jpg)

Most important thing is to make sure the Entity Manager starts first, followed by Entity then Default.

Next Create a gameobject, add the EntityManager to it and rename it to EntityManager.

Next we'll create the player. Create an Empty gameobject , rename it player and add an Entity to it. Add some Unity primitives or add your own mesh to make a player character. I like to add the mesh to it's own gameobject and call it "view" for organisation's sake. Set your camera to Orthographic and make sure when your player character is placed on the origin, it is actually at the origin. When your done you should have something like this. 

![untitled-1](https://cloud.githubusercontent.com/assets/21060636/24446573/51e00e7a-14b1-11e7-9e70-37b009d632e1.png)

## Movement

Lets start by making 3 components, a PlayerComponent an InputComponent and a RigidbodyComponent.

```C#
public class PlayerComponent : EntityComponent<PlayerComponent>
{
	
}
```
```C#
public class InputComponent : EntityComponent<InputComponent>
{
	public float xAxis;
	public float yAxis;
	public bool shoot;
}
```
```C#
public class RigidbodyComponent : EntityComponent<RigidbodyComponent>
{
	public Rigidbody Rigidbody;

	public Vector3 velocity 
	{
		get
		{
			return Rigidbody.velocity;
		}
		set
		{
			Rigidbody.velocity = value;
		}
	}
}
```

Next we'll make 2 systems. A PlayerInputSystem and a MoveRigidbodyViaInputSystem

```C#
public class PlayerInputSystem : EntitySystem<PlayerComponent, InputComponent>
{
        // Variables at the system level are effectively global variables
	public float MoveSpeed = 8f;

        // Alternatively you can place these in your player component so different players
        // have different controls
	public string HorizontalInput = "Horizontal";
	public string VerticalInput = "Vertical";
	public string ShootInput = "Fire1";

	public override void InitializeSystem ()
	{
		isUpdateSystem = true;
	}

        // Updates all entities with a player and input component
	public override void UpdateSystem (PlayerComponent player, InputComponent input)
	{
		input.xAxis = MoveSpeed * Input.GetAxis(HorizontalInput);
		input.yAxis = MoveSpeed * Input.GetAxis(VerticalInput);
		input.shoot = Input.GetButton(ShootInput);
	}
}
```
```C#
// remember to add the IFixedUpdate interface to mark the system or the override won't work
public class MoveRigidbodyViaInputSystem : EntitySystem<InputComponent, RigidbodyComponent>
{
	public override void InitializeSystem ()
	{
		isFixedUpdateSystem = true;
	}

	public override void FixedUpdateSystem (InputComponent input, RigidbodyComponent rigidbody)
	{
		rigidbody.velocity = new Vector3(input.xAxis , input.yAxis, 0);
	}
}
```
Create a new Gameobject and call it Systems. Add the two systems to it and add the 3 components you made earlier to the player. Add a rigidbody to the player, disable gravity and assign the rigidbody to the rigidbody component. Push play and you should now be able to fly around. Make sure to lock the rotation on the rigidbody so that your player doesn't spin all over the place if you fly into something.

![tut2](https://cloud.githubusercontent.com/assets/21060636/24488263/037b2eb0-1559-11e7-84f5-94a90b03b3d0.png)

## Shooting

Lets start by making a bullet. Create an empty gameobject, rename it bullet and add a sphere to it. 
Add an Entity and a RigidbodyComponent and assign and attach a rigidbody to it. Next lets create and attach a bullet component for it.

```C#
public class BulletComponent : EntityComponent<BulletComponent>
{
	public float timeAlive = 0;
}
```
Now Turn it into a prefab and remove it from the scene. 

![tut3](https://cloud.githubusercontent.com/assets/21060636/24450671/138ab2c0-14bf-11e7-8041-bac18fc29829.png)

Next lets write 2 more systems as well as modify the player component. A Player Shoot System and a Bullet move System.

```C#
public class PlayerComponent : EntityComponent<PlayerComponent>
{
	public float reloadTime = .5f; // how long between shots
	[HideInInspector]  // hide varaibles that shouldn't be tweaked from the inspector
	public float lastShotTime; // time stamp of last shot
}
```

```C#
public class PlayerShootSystem : EntitySystem<PlayerComponent, InputComponent>
{
	public GameObject Bullet; // assign your prefab to this

	public override void InitializeSystem ()
	{
		isUpdateSystem = true;
	}

	public override void UpdateSystem (PlayerComponent player, InputComponent input)
	{
		var transform = player.entity.transform;

		if (Time.time > player.lastShotTime + player.reloadTime && input.shoot)
		{
			Instantiate(Bullet, transform.position, transform.rotation);
			player.lastShotTime = Time.time;
		}
	}
}
```
```C#
public class MoveBulletSystem : EntitySystem<BulletComponent, RigidbodyComponent>
{
	public float bulletSpeed = 20f; 
	public float bulletLife = 1f;

	public override void InitializeSystem ()
	{
		isFixedUpdateSystem = true;
	}

	public override void FixedUpdateSystem (BulletComponent bullet, RigidbodyComponent rigidbody)
	{
		bullet.timeAlive += Time.fixedDeltaTime;

		rigidbody.velocity = bullet.transform.up * bulletSpeed;  // bullet moves toward it's local up axis
	
		if (bullet.timeAlive > bulletLife) // destroy bullet when it's reached it's lifetime
			Destroy(bullet.entity.gameObject);
	}
}
```

Add your 2 new systems to the scene and assign your bullet prefab. When you push play you should now be able to shoot.

## Damaging an Enemy

First we'll create our Enemy, Create a new Empty Gameobject and Rename it enemy. Add a Cube and scale it along the X axis a bit. Next we'll add 2 new components, an Enemy Component to tag it as an enemy and a Spin Component.
The idea is when we damage the enemy, it spins.

```C#
public class EnemyComponent : EntityComponent<EnemyComponent>
{
	
}
```
```C#
public class SpinComponent : EntityComponent<SpinComponent>
{
	public float spinSpeed = 5f;
	public float timeSpinning = 0;
	public float maxSpinTime = 1f;
}
```
Add the 2 components to the Enemy object along with a rigidbody. If you don't want to be able to push it around mark it as Kinematic, then disable the Spin Component. In the end you should have something like this.

![tut4](https://cloud.githubusercontent.com/assets/21060636/24488542/cfc9e550-155a-11e7-9748-7bb89ba3abc2.png)

Next lets work on the next 2 systems, an Enemy Damage System and a Spin System. 

```C#

// Create an Event, it can be any struct or class however I recommend using a stuct as they are passed 
// by value and thus cannot be changed by other systems during callbacks
public struct BulletCollisionEvent{}

public class EnemyDamageSystem : EntitySystem // Since we are not using Update no need to include the interface
{
        // Create your Callback matching this signature
	void OnBulletCollisionEvent(Entity sender, Entity reciever, BulletCollisionEvent args)
	{
		if (reciever.Has<EnemyComponent>())  // checks for an enemy component and enbales 
                                                     // the spin component if found
		{
			var spin = reciever.GetOrAdd<SpinComponent>(); // get or add guarantees component
			spin.timeSpinning = 0;
			spin.enabled = true;
		}
	}

	public override void InitializeSystem () // remember to add the callback to the event listener
	{
		AddEvent<BulletCollisionEvent>(OnBulletCollisionEvent);
	}
}

```

```C#
// spins the gameobject this component is attached to when enabled 
// and turns itself off after a short time
public class SpinSystem : EntitySystem<SpinComponent>, IUpdate
{
	public override void InitializeSystem ()
	{
		isUpdateSystem = true;
	}

	public override void UpdateSystem (SpinComponent spin)
	{
		spin.timeSpinning += Time.deltaTime;

		spin.transform.eulerAngles += new Vector3(0,0, spin.spinSpeed);

		if (spin.maxSpinTime < spin.timeSpinning)
		{
			spin.enabled = false;
		}
	}
}
```
Add the 2 systems to the scene, now last but not least lets modify the bullet to fire the event when it contacts the enemy. 

First go to the sphere collider on the bullet and change the "Is Trigger" property to true. Next let's modify the bullet component to send the event when it enters another object.

```C#
public class BulletComponent : EntityComponent<BulletComponent>
{
	public float timeAlive = 0;

	void OnTriggerEnter(Collider col)
	{
		var e = col.gameObject.GetComponentInParent<Entity>();
                if (e) e.SendEvent<BulletCollisionEvent>(entity, new BulletCollisionEvent());
	}
}
```
And that's it, when you push play you should be able to fly around and shoot the enemy.

## Summary

With that you should have all you need to know to get started with Simple ECS.
This tutorial covered:
* Creating Components and Systems
* Using Update and Fixed Update
* Instantiating Prefabs
* Calling and Receiving Events
