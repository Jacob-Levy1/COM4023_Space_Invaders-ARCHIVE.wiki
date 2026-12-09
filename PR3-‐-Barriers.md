# Barrier Implementation
This page covers the planning, implementation, and testing of the four green barriers used in the space invaders game. 

## Logic 

These barriers are placed above the defender (player), and below the invaders above. These barriers should be green, and block any bullets travelling both up and down. The barriers should degrade when hit by a bullet, and once completely destroyed they should provide no defense to the player. 

## Design

For this implementation, I chose to create 4 matrices containing bit values. These bit values would represent parts of each barrier, with each representing one small rectangle. An array of bits would create a row of rectangles, with 1 representing visible, and 0 representing transparency. The idea behind this was that a matrix would allow for both shapes as well as the boolean logic behind the barrier's health. Collision in PyGame can be detected between two rectangles (bullet and barrier for example). Therefore if a collision is detected between a bullet and a barrier rectangle, both the hit barrier part and parts around would be set to 0 to show the barrier degrading. Expanding the arrays subsequently the size of each rectangle would allow for a higher depth of degradation (and potentially difficulty).

A great example of this is attached below. 

```
[
    [0, 1, 1, 1, 1, 1, 1, 1, 1, 0],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 0, 0, 0, 0, 1, 1, 1],
    [1, 1, 0, 0, 0, 0, 0, 0, 1, 1],
]
```

Using the matrix above, and the fact 1 represents a small green square, with 0 representing a blank space, the following barrier design is created. 

<img width="83" height="59" alt="image" src="https://github.com/user-attachments/assets/3c16e220-e59b-4ede-83ea-421900c3e7f3" />

## Development 

The grids can therefore be used in the initialisation method, with a total of 4 barriers being spread across the window using x and y coordinates. 4 Main methods are required:

`draw` - For drawing each rectangle to the screen. 

`update` - For updating the rectangles once on the screen (re-drawing) 

`destroy_radius` - This is the method used to destroy a radius of rectangles to recreate an 'explosion' effect of a bullet where the area around a barrier being hit is also destroyed. This method will take in 3 inputs, the row and column of the collision, as well as a variable for the radius destroyed. 

`check_collision` - This is the method used to check for a collision using PyGame's colliderect. 


# Relevant Files

``barrier.py``

This file contains the logic and above methods for a barrier's logic. 

As further information for the destroy_radius method, the method removes the barrier rectangles which are within the matrix bounds, and within {radius} distance from the bullet hitspot. For example, if a bullet hits [1, 2] with a radius of 1, the rectangles ([0, 1], [0, 2], [0, 3], [1, 1], [1, 2], [1, 3], [2, 1], [2, 2], [2, 3]) are removed (hit rows +/- 1, hit columns +/- 1). Once a rectangle is set to 0, it is no longer drawn to the screen and can no longer be hit by a bullet (colliderect only checks against those with a value of 1). 

``bullet.py`` 

This file contains the detection for a bullet hitting a barrier and subsequently removing the bullet:

```
for b in barrier.Barrier.barriers:
    if b.check_collision(bullet.rect):
        cls.bullets.remove(bullet) 
        break
```

``main.py``

This file handles each barrier updating and re-drawing:

```
for b in barrier.Barrier.barriers:
    b.update(screen)
```

# Testing Plan

To test this logic once implemented, the following cases should be true:

- Are the barriers drawn to the screen
- Do bullets collide with a barrier
- Once a bullet collides with a barrier, is a radius around each bullet also removed

# Test Results

## Are the barriers drawn to the screen?

Within main.py, each barrier is drawn through the following loop:

```
for b in range(NUMBER_OF_BARRIERS):
    barrier.Barrier(b * 200 + 170, DISPLAY_Y - 200, 6)
```

As this uses raw values for barrier padding, trial and error was required to position the barriers correctly. After adjustments to the values above, the barriers were drawn to the screen like in the below example.

<img width="999" height="780" alt="image" src="https://github.com/user-attachments/assets/1fb087ff-191b-4df6-8d84-cabb44b8be33" />

## Do bullets collide with a barrier?

At the time of development, the implemented bullets were shot at random downwards towards the player. To test the bullet collisions, the game was ran until a bullet visibly crossed into a barrier's boundary. Initially, some bullets would be removed upon contact, however some bullets also did not destroy. 

Initial investigation showed that the `Barrier.check_collision()` method itself was functioning correctly when called in isolation. The problem was traced to the way collisions were being checked inside the `Bullet.updateAll()` method. The original implementation modified the list of active bullets while iterating over it, as well as also attempting to remove the same bullet more than once. This led to unpredictable behaviour with some bullets being skipped, and others processed incorrectly.

This was resolved by iterating over a copy of the bullet list (`cls.bullets[:]`) and ensuring that each bullet was removed only once after a successful collision. After this change, barrier collisions became consistent across all test cases, as shown below.

https://github.com/user-attachments/assets/37df3487-644e-402c-b779-23de32a40dd9

## Once a bullet collides with a barrier, is a radius around each bullet also removed?

For this test, the radius used was 1. This means that once a bullet collides with a barrier, the rectangles in the row above, on, and below are removed for the columns + or - 1. 

As shown below, once this method was called on a bullet collision, the radius around a bullet collision point was removed and therefore became open space. 

<img width="82" height="62" alt="image" src="https://github.com/user-attachments/assets/315412df-7449-4b0d-8e6d-c679e4dfbb3b" />

This test can also be performed through a written unit test, BarrierDestructionTest. This test is located in /tests/test_barrier.py, and contains a small amount of documentation explaining the purpose. The point of this test was to ensure that the correct number of positive bits (1s) around a hitpoint are destroyed, by comparing the 1s before and after a radius is destroyed from a point. 3 test examples are given in that file, at different coordinates on the barrier. For example, with a barrier laid out in the following way:

```
[
    [0, 1, 1, 1, 1, 1, 1, 1, 1, 0],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 0, 0, 0, 0, 1, 1, 1],
    [1, 1, 0, 0, 0, 0, 0, 0, 1, 1],
]
```

A bullet hitting the cooordinate (0, 0) / top left would turn 3 bits to 0, so the result would be 48 - 3 = 45. This test ensures that if any changes were made to the destroy_radius method, the barrier is destroyed correctly each time. 

This completed the barrier logic implementation. Further detail to the barriers can be added later on by expanding the grid in `barrier.py` and modifying the size of drawn rectangles. Once more detail is added, a greater radius can be destroyed on collision. 