# Basic Schump

A very basic tutorial on how to implement basic Schump mechanics using Simple ECS.

## Scene Setup

Add the ECS folder to your scene and check the Script Execution Order Settings.

![scee](https://cloud.githubusercontent.com/assets/21060636/24445934/132bee08-14af-11e7-859b-50b431b9e0f3.jpg)

Most important thing is to make sure the Entity Manager starts first, followed by Entity then Default.

Next Create a gameobject, add the EntityManager to it and rename it to EntityManager.

Next we'll create the player. Create an Empty gameobject , rename it player and add an Entity Component to it. Add some Unity primitives or add your own mesh to make a player character. I like to add the mesh to it's own gameobject and call it "view" for organisation. Set your camera to Orthographic and make sure your when your player character is placed on the origin, he is actually at the origin. When your done you should have something like this. 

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