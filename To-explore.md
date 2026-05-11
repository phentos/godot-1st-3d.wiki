# Vector/physics usage

Page: [Mob Scene](https://docs.godotengine.org/en/stable/getting_started/first_3d_game/04.mob_scene.html)  
Class: [`CharacterBody3d`](https://docs.godotengine.org/en/stable/classes/class_characterbody3d.html#class-characterbody3d)


1. *We calculate a forward velocity that represents the speed.*

	`velocity = Vector3.FORWARD * random_speed`

2. *We then rotate the velocity vector based on the mob's Y rotation in order to move in the direction the mob is looking.*

	`velocity = velocity.rotated(Vector3.UP, rotation.y)`
3. "roughly above"

	`Vector3.UP.dot(collision.get_normal()) > 0.1`

4. "this will make the character arc while jumping"

	`$Pivot.rotation.x = PI / 6 * velocity.y / jump_impulse`

# Node terminology

1. Pivot ...?
   > Animations update the properties of the animated nodes every frame, overriding initial values. If we directly animated the Player node, it would prevent us from moving it in code. This is where the Pivot node comes in handy: even though we animated the Character, we can still move and rotate the Pivot and layer changes on top of the animation in a script.

# Pathing

`PathFollow3D.progress_ratio` (the proportion of the path completed, `0.0 -> 1.0`) ... but how the path was formed in the visual editor mode was uncertain