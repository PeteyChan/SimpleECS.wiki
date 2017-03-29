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

Next we'll make 2 systems. A PlayerInputSystem and a MoveRigidbodyViaInputSystem

```C#
public class PlayerInputSystem : EntitySystem<PlayerComponent, InputComponent>, IUpdate
{
        // Variables at the system level are effectively global variables
	public float MoveSpeed = 8f;

	public string HorizontalInput = "Horizontal";
	public string VerticalInput = "Vertical";
	public string ShootInput = "Fire1";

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
public class MoveRigidbodyViaInputSystem : EntitySystem<InputComponent, RigidbodyComponent>, IFixedUpdate
{
	public override void FixedUpdateSystem (InputComponent input, RigidbodyComponent rigidbody)
	{
		rigidbody.velocity = new Vector3(input.xAxis , input.yAxis, 0);
	}
}
```
Create a new Gameobject and call it Systems. Add the two systems to it and add the 3 components you made earlier to the player. Add a rigidbody to the player, disable gravity and assign the rigidbody to the rigidbody component. Push play and you should now be able to fly around.