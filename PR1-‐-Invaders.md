# Invader Implementation
This page covers the planning, implementation, and testing of the array of invaders for space invaders. 

## Logic 

The invaders are arranged in a grid (formation) at the top of the window, above the barriers and the defender (player). The formation should move sideways as one block, and once any invader reaches the edge of the window the whole formation should reverse direction and drop down a row. The invaders should animate between two poses, randomly shoot bullets down towards the player, and be removed when hit by a player's bullet, awarding points depending on the type of invader. As invaders are destroyed, the remaining invaders should speed up, making the game harder the closer the player gets to clearing the wave. If the invaders reach the barriers, the game is over.

## Design

### Invader Sprites

Similar to the barriers, I chose to represent each invader sprite as a bitmap, where each string is a row of pixels with `1` representing a white pixel and `0` representing transparency. Each invader type has two bitmaps (two poses), which are swapped between to create the classic walking animation. There are 3 invader types, each 20 x 12 pixels. 

An example of one of the poses is attached below.

```
"00000001111110000000",
"00000111111111100000",
"00000111111111100000",
"00111111111111111100",
"11111111111111111111",
"11111001111110011111",
"11111111111111111111",
"11111111111111111111",
"00000111000011100000",
"00111001111110011100",
"11111111111111111111",
"11100111000011100111",
```

Each bitmap is converted once into a transparent PyGame surface by drawing a small square (`INVADER_PIXEL_SIZE = 2`) for every `1`. These surfaces are cached in a class-level dictionary so that 60 invaders sharing 3 types only build 6 surfaces in total, rather than rebuilding the sprite for every invader.

### Formation

The formation is 5 rows by 12 columns (60 invaders), set in `main.py` with `INVADER_ROW_COUNT` and `INVADER_COL_COUNT`. The invader type is chosen by row, with invaders further up being worth more points:

| Row | Invader type | Score |
|-----|--------------|-------|
| 0 (top) | Type 1 | 40 |
| 1 - 2 | Type 2 | 20 |
| 3 - 4 (bottom) | Type 3 | 10 |

The formation is centred horizontally by working out the total width of all the columns (sprite width plus a 15px gap) and offsetting the starting x position by half of the remaining space. 

### Invader Speed

To make the game get harder as it goes on, the speed of the formation increases as invaders are destroyed. I wanted the speed to start at normal (1x) with a full formation, rise slowly at first, and then rise sharply towards the end, capping at 5x when only one invader is left. For this I used the following equation:

<!---
(y=\frac{4x^{2}-8nx+5n^{2}-2n+1}{\left(n-1\right)^{2}}\left\{0\le x\le55\right\})
-->
$$y = \frac{4x^{2} - 8nx + 5n^{2} - 2n + 1}{(n - 1)^{2}} \quad \{0 \le x \le n\}$$

where n is the total number of invaders, x is the current number of invaders remaining and y is the speed multiplier. This equation I found online and converted into code.

<img width="959" height="1441" alt="image" src="https://github.com/user-attachments/assets/4d208435-c4f8-4aa8-9cdd-74d784a675b6" />

The equation can be rearranged into a simpler form, which is the form used in the code:

$$y = 1 + 4\left(\frac{n - x}{n - 1}\right)^{2}$$

Here, $\frac{n - x}{n - 1}$ is the "progress" through the wave (0 with no kills, 1 with one invader left), the 4 is the maximum multiplier minus 1, and the power of 2 gives the curve. Checking with n = 60, both forms give the same result:

| Invaders remaining (x) | Speed multiplier (y) |
|-----|------|
| 60 | 1.00 |
| 45 | 1.26 |
| 30 | 2.03 |
| 15 | 3.33 |
| 1 | 5.00 |

Writing it this way meant the maximum speed and the steepness of the curve could be stored as constants (`MAX_SPEED_MULTIPLIER = 5` and `SPEED_CURVE = 2.0`) and tweaked easily without having to rework the equation.

## Development 

Each invader is an instance of the `Invader` class, with all live invaders being stored in the class list `Invader.invaders`. As the formation moves as one block, most of the logic is written as class methods which act on every invader at once. The main methods are:

`makeInvaderSprite` - Converts a bitmap into a transparent PyGame surface.

`__init__` - Takes in the row and column of the invader, as well as the number of columns, and uses these to choose the invader type and score, and to position the invader within the formation.

`currentSpeed` - Returns the current speed of the formation, using the speed equation above.

`updateAll` - Called once per frame from `main.py`. This calls the three private methods below in order:

- `_updateAnimation` - Swaps between the two poses every 250ms (`ANIMATION_INTERVAL_MS`).
- `_handleEdge` - Finds the leftmost and rightmost edges of the formation. If the formation has reached the edge of the window (within `EDGE_MARGIN`), the direction is reversed and every invader is moved down by `DROP_DISTANCE`.
- `_updateInvaders` - Moves each invader by the current speed, randomly shoots a bullet, sets the correct animation pose and draws the invader to the screen.

`bellowBarriers` - Checks whether any invader has moved down to the barrier line, which is used to end the game.

# Relevant Files

``invader.py``

This file contains the bitmaps, the `Invader` class and all of the above methods. 

As further information for the movement, each invader stores its x position as a float (`float_x`) as well as its PyGame rect. As the speed multiplier gives values such as 1.26 pixels per frame, and a rect can only store whole numbers, moving the rect directly would round away the fractional part every frame. Storing the float and rounding it only when setting the rect allows the formation to move at the correct speed:

```
step = cls.currentSpeed() * cls.direction
for invader in cls.invaders:
    invader.float_x += step
    invader.rect.x = round(invader.float_x)
```

Each frame, every invader also has a 0.05% chance (`INVADER_SHOOT_CHANCE = 0.0005`) to shoot a bullet downwards from its centre. With 60 invaders at 60 FPS, this works out at roughly 1.8 bullets per second at the start of the wave, decreasing as invaders are destroyed.

``bullet.py``

This file contains the detection for a player's bullet hitting an invader, removing both the bullet and the invader, playing the death sound and adding the invader's score to the player:

```
if bullet.direction == -1:
    for i in invader.Invader.invaders:
        if bullet.rect.colliderect(i.rect):
            Bullet.bullets.remove(bullet)
            invader.Invader.invaders.remove(i)
            INVADER_DEATH_SOUND.play()
            cls.defender.addScore(i.score)
            break
```

As the invader is removed from `Invader.invaders`, the number of remaining invaders drops and `currentSpeed` automatically returns a higher speed on the next frame.

``main.py``

This file creates the formation, updates the invaders each frame and checks for the game over condition:

```
for row in range(INVADER_ROW_COUNT):
    for column in range(INVADER_COL_COUNT):
        Invader(row, column, INVADER_COL_COUNT)
```

```
Invader.updateAll(screen)
```

```
def check_game_over():
    if defender.getLives() <= 0:
        return True
    if Invader.bellowBarriers():
        return True
    return False
```

# Testing Plan

To test this logic once implemented, the following cases should be true:

- Is the formation of invaders drawn to the screen
- Do the invaders animate between their two poses
- Does the formation reverse and drop down when it reaches the edge of the window
- Do the invaders speed up as they are destroyed
- Are invaders removed and the score increased when hit by a player's bullet
- Does the game end when the invaders reach the barriers

# Test Results

## Is the formation of invaders drawn to the screen?

The formation is created in `main.py` using a nested loop over `INVADER_ROW_COUNT` and `INVADER_COL_COUNT`. When the game was run, all 60 invaders were drawn centred at the top of the window, with the top row using the type 1 sprite, the next two rows type 2, and the bottom two rows type 3.

<!-- Add a screenshot of the full invader formation here -->

## Do the invaders animate between their two poses?

When running the game, the invaders visibly switched between their two poses every 250ms. This was also tested automatically in `tests/test_invader.py`. The test mocks `pygame.time.get_ticks()` to return 0 and then 250, calls `updateAll` twice, and checks that the invader's image has changed. This test passes.

## Does the formation reverse and drop down when it reaches the edge of the window?

In the first version, the edge check used the invaders' `rect.x` (left side) for both edges, and compared against `DISPLAY_X - 50`. This meant the formation turned around at the wrong point on the right-hand side. Also, the direction was reversed whenever an invader was past an edge, regardless of which way the formation was moving. If the formation was still past the edge on the next frame, it could flip direction and drop again, rather than moving away from the edge.

This was resolved by using `rect.right` for the right edge and `rect.left` for the left edge, and by only reversing when the formation is moving *towards* the edge it has reached:

```
reached_edge = (
    cls.direction > 0 and rightmost_edge >= cls.DISPLAY_X - cls.EDGE_MARGIN
) or (cls.direction < 0 and leftmost_edge <= cls.EDGE_MARGIN)
```

This is tested in `tests/test_invader.py` by placing an invader exactly at the right edge, calling `updateAll` once and checking that the direction is now -1, the invader has dropped by `DROP_DISTANCE`, and it has moved 1 pixel to the left. This test passes.

<!-- Add a video/GIF of the formation reaching the edge and dropping here -->

## Do the invaders speed up as they are destroyed?

The first version of the speed up divided the speed by the fraction of invaders remaining:

```
invader.float_x += cls.speed / (len(cls.invaders) / cls.total_num_invaders)
```

While this did speed up the invaders, the increase was very small for most of the game and then extremely large at the end. With 60 invaders, the final invader would move at 60x speed (60 pixels per frame), making it almost impossible to hit. This is why the commit was labelled "might need fixing later".

This was replaced with the `currentSpeed` method using the speed equation from the design section, which caps the speed at 5x. When tested by playing through a wave, the formation sped up gradually and the final invader moved quickly but could still be hit.

## Are invaders removed and the score increased when hit by a player's bullet?

The game was run and invaders from each row were shot. Each invader was removed from the screen on contact with the bullet, the death sound played, and the score in the stats bar increased by 10, 20 or 40 depending on the row, matching the table in the design section.

<!-- Add a screenshot/video of invaders being shot and the score increasing here -->

## Does the game end when the invaders reach the barriers?

To test this, the player let the invaders move down without shooting them. Once the bottom row reached the barrier line (`DISPLAY_Y - 200`), `bellowBarriers` returned `True`, `check_game_over` ended the game and the game over screen was shown.

This completed the invader logic implementation. Further improvements could include having only the bottom invader in each column shoot (as in the original game), and adding the mystery ship that crosses the top of the screen.
