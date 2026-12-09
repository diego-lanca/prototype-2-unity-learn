# Prototype 2 — Feed the Animals

A top-down arcade prototype built with **Unity and C#** as part of the Unity Learn **Junior Programmer / Create with Code** course (Unit 2 — Basic Gameplay).

Hungry animals charge toward you — move side to side and throw food to feed them before they get past you.
![Gameplay](screenshots/gameplay-feed-the-animals.jpg)

## How to play

- **← → / A D** — move left and right (staying inside the play area)
- **Space** — throw food at the oncoming animals
- Feed an animal before it gets past you. If an animal makes it past, it's game over.

## What I built

- `PlayerController.cs` — horizontal movement clamped to the play area, plus food throwing on `Space` by instantiating a projectile prefab.
- `SpawnManager.cs` — spawns animals at random positions and intervals, picking randomly from an array of animal prefabs.
- `MoveForward.cs` and `DetectCollisions.cs` — animals move toward the player, and collisions between food and animals (triggers) remove both from the scene.
- Prefabs for the player, animals, and food, with colliders and spawn/destroy logic so objects are cleaned up when they leave the screen.

## What I learned

- Basic gameplay with `if` / `else if` statements and comparison operators.
- Random values, arrays, and `InvokeRepeating()` for timed spawning.
- Prefabs and `Instantiate()` / `Destroy()` — creating and removing objects at runtime.
- Collision detection with colliders and triggers.
- Structuring gameplay code across small, focused scripts (player, spawner, movement, collisions).

## How to run

1. Clone this repository.
2. Open the project in **Unity Hub** with the Unity version used in the course.
3. Open the `Prototype 2` scene in `Assets/Scenes`.
4. Press **Play** — move with A/D or the arrow keys and throw food with Space.

## Tech

- Unity (3D, top-down)
- C#
- Unity Learn — Junior Programmer pathway, Create with Code, Unit 2

## Author

**Diego Lança** — Game Programmer | Unity & C# Developer
- GitHub: [github.com/diego-lanca](https://github.com/diego-lanca)
- LinkedIn: [linkedin.com/in/diego-lanca-oliveira](https://www.linkedin.com/in/diego-lanca-oliveira)
