Defender Implementation

This page covers the implementation and testing of the player-controlled defender in the Space Invaders game. The defender moves horizontally, fires bullets, loses lives when hit, and tracks the player’s score.
Defender Sprite

![Defender sprite](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/assests/images/defender.png?raw=true)

The defender sprite is loaded from assests/images/defender.png and scaled to 100 × 60 pixels.
Logic

The defender starts near the bottom-centre of the game window. The player can move it left or right using the keyboard, but the defender cannot move outside the screen.

Holding Space fires a bullet upwards. Only one defender bullet can exist at once.

When an invader bullet hits the defender:

    The defender loses one life.
    The defender returns to its starting position.
    The game ends when its lives reach zero.
    Its score increases when one of its bullets destroys an invader.

Defender Class

The defender is implemented in defender.py using a Defender class.
Python

import pygame
import os
from bullet import Bullet

ASSETS = os.path.join(os.path.dirname(os.path.abspath(__file__)), "assests")


class Defender:
    def __init__(self, dis_x, dis_y, speed, Lives):
        self.lives = Lives
        self.score = 0
        self.speed = speed
        img = pygame.image.load(
            ASSETS + "/images/defender.png"
        ).convert_alpha()
        self.image = pygame.transform.scale(img, (100, 60))
        self.rect = self.image.get_rect()
        self.rect.center = (dis_x // 2, dis_y - 10)
        self.Dis_x = dis_x
        self.Dis_y = dis_y

The class stores:

    Remaining lives
    The current score
    Movement speed
    The PyGame image and rectangular collision area
    The display dimensions

Updating the Defender

The main game loop calls Defender.update() once per frame:
Python

def update(self, screen):
    self.move(screen)
    self.shoot()
    screen.blit(self.image, self.rect)

This method:

    Processes keyboard movement.
    Processes shooting.
    Draws the defender onto the screen.

Movement

The defender moves with the left/right arrow keys or the A/D keys:
Python

def move(self, screen):
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] or keys[pygame.K_a]:
        self.rect.x -= self.speed
    if keys[pygame.K_RIGHT] or keys[pygame.K_d]:
        self.rect.x += self.speed

    self.rect.clamp_ip(screen.get_rect())

Rect.clamp_ip() prevents the defender from leaving the game window.
Shooting

Holding Space creates an upward-moving bullet:
Python

def shoot(self):
    keys = pygame.key.get_pressed()
    if keys[pygame.K_SPACE] and not Bullet.hasDefenderBullet():
        Bullet(-1, self.rect.centerx, self.rect.top)

The bullet is created at the top-centre of the defender:

    direction = -1 makes it move upwards.
    self.rect.centerx sets its horizontal position.
    self.rect.top sets its starting vertical position.
    Bullet.hasDefenderBullet() prevents rapid creation of additional defender bullets.

Lives
Python

def hit(self):
    self.removeLife()

    if self.getLives() <= 0:
        # game over
        pass

    # reset player to centre
    self.rect.center = (self.Dis_x // 2, self.Dis_y - 10)

def getLives(self):
    return self.lives

def removeLife(self):
    self.lives -= 1

When the defender is hit:

    One life is removed.
    The defender is returned to the bottom-centre.
    A future game-over procedure is triggered when lives reach zero.

Score
Python

def addScore(self, score):
    self.score += score

def getScore(self):
    return self.score

The score is increased when the bullet implementation reports that an invader has been destroyed.
Relevant Files
defender.py

Contains the Defender class, including movement, shooting, lives, score, sprite loading, and collision response.
bullet.py

Creates and updates bullets. It prevents duplicate defender bullets and checks for collisions with invaders and the defender.
main.py

Creates the defender and calls Defender.update() during the main game loop.
stats.py

Displays the current score and remaining lives using values returned by the defender.
tests/test_defender.py

Contains unit tests for Defender initialisation, movement, boundaries, shooting, lives, score, and update behaviour.
Testing Plan

The following behaviour should be tested:

    The defender is positioned at the bottom-centre.
    The defender moves left and right.
    The defender cannot leave the screen.
    Space creates an upward-moving bullet.
    Only one defender bullet can exist at once.
    A bullet can be fired again after the previous bullet is removed.
    An invader bullet does not prevent the defender from firing.
    Hitting the defender removes a life.
    The defender returns to the centre after being hit.
    Destroying invaders increases the score.
    The defender update method moves, fires, and draws correctly.

Test Code
Python

import os
import unittest
from collections import defaultdict
from unittest.mock import patch

os.environ["SDL_AUDIODRIVER"] = "dummy"
os.environ["SDL_VIDEODRIVER"] = "dummy"

import pygame

pygame.init()
pygame.display.set_mode((1, 1))

from bullet import Bullet
from defender import Defender

DISPLAY_X = 1000
DISPLAY_Y = 800
SPEED = 5
LIVES = 3


def keys_down(*keys):
    """Fake pygame.key.get_pressed() result with only `keys` held."""
    pressed = defaultdict(bool)
    for key in keys:
        pressed[key] = True
    return pressed

Initialisation Tests
Python

class DefenderInitTests(DefenderTestCase):
    def test_initial_state(self) -> None:
        self.assertEqual(self.defender.getLives(), LIVES)
        self.assertEqual(self.defender.getScore(), 0)
        self.assertEqual(self.defender.speed, SPEED)

    def test_starts_centred_at_bottom(self) -> None:
        self.assertEqual(
            self.defender.rect.center,
            (DISPLAY_X // 2, DISPLAY_Y - 10)
        )

    def test_image_is_scaled(self) -> None:
        self.assertEqual(self.defender.image.get_size(), (100, 60))

Movement Tests
Python

class DefenderMoveTests(DefenderTestCase):
    def move_with(self, *keys) -> int:
        start = self.defender.rect.x
        with patch(
            "pygame.key.get_pressed",
            return_value=keys_down(*keys)
        ):
            self.defender.move(self.screen)
        return self.defender.rect.x - start

    def test_no_keys_does_not_move(self) -> None:
        self.assertEqual(self.move_with(), 0)

    def test_left_arrow_moves_left(self) -> None:
        self.assertEqual(
            self.move_with(pygame.K_LEFT),
            -SPEED
        )

    def test_a_key_moves_left(self) -> None:
        self.assertEqual(
            self.move_with(pygame.K_a),
            -SPEED
        )

    def test_right_arrow_moves_right(self) -> None:
        self.assertEqual(
            self.move_with(pygame.K_RIGHT),
            SPEED
        )

    def test_d_key_moves_right(self) -> None:
        self.assertEqual(
            self.move_with(pygame.K_d),
            SPEED
        )

    def test_left_and_right_cancel_out(self) -> None:
        self.assertEqual(
            self.move_with(
                pygame.K_LEFT,
                pygame.K_RIGHT
            ),
            0
        )

    def test_clamped_at_left_edge(self) -> None:
        self.defender.rect.left = 0
        self.move_with(pygame.K_LEFT)
        self.assertEqual(self.defender.rect.left, 0)

    def test_clamped_at_right_edge(self) -> None:
        self.defender.rect.right = DISPLAY_X
        self.move_with(pygame.K_RIGHT)
        self.assertEqual(self.defender.rect.right, DISPLAY_X)

Shooting Tests
Python

class DefenderShootTests(DefenderTestCase):
    def shoot_with(self, *keys) -> None:
        with patch(
            "pygame.key.get_pressed",
            return_value=keys_down(*keys)
        ):
            self.defender.shoot()

    def test_space_fires_upward_bullet_from_top_centre(self) -> None:
        self.shoot_with(pygame.K_SPACE)

        self.assertEqual(len(Bullet.bullets), 1)
        bullet = Bullet.bullets[0]
        self.assertEqual(bullet.direction, -1)
        self.assertEqual(
            bullet.rect.centerx,
            self.defender.rect.centerx
        )
        self.assertEqual(
            bullet.rect.centery,
            self.defender.rect.top
        )

    def test_no_space_does_not_fire(self) -> None:
        self.shoot_with()
        self.assertEqual(len(Bullet.bullets), 0)

    def test_only_one_defender_bullet_at_a_time(self) -> None:
        self.shoot_with(pygame.K_SPACE)
        self.shoot_with(pygame.K_SPACE)
        self.assertEqual(len(Bullet.bullets), 1)

    def test_can_fire_again_after_bullet_removed(self) -> None:
        self.shoot_with(pygame.K_SPACE)
        Bullet.bullets.clear()
        self.shoot_with(pygame.K_SPACE)
        self.assertEqual(len(Bullet.bullets), 1)

    def test_invader_bullet_does_not_block_shooting(self) -> None:
        Bullet(1, 10, 10)
        self.shoot_with(pygame.K_SPACE)
        self.assertEqual(len(Bullet.bullets), 2)

Lives and Score Tests
Python

class DefenderLivesAndScoreTests(DefenderTestCase):
    def test_remove_life_decrements(self) -> None:
        self.defender.removeLife()
        self.assertEqual(
            self.defender.getLives(),
            LIVES - 1
        )

    def test_hit_removes_life_and_recentres(self) -> None:
        self.defender.rect.x = 0
        self.defender.hit()

        self.assertEqual(
            self.defender.getLives(),
            LIVES - 1
        )
        self.assertEqual(
            self.defender.rect.center,
            (DISPLAY_X // 2, DISPLAY_Y - 10)
        )

    def test_lives_reach_zero_after_enough_hits(self) -> None:
        for _ in range(LIVES):
            self.defender.hit()

        self.assertEqual(self.defender.getLives(), 0)

    def test_add_score_accumulates(self) -> None:
        self.defender.addScore(10)
        self.defender.addScore(30)
        self.assertEqual(self.defender.getScore(), 40)

Update Test
Python

class DefenderUpdateTests(DefenderTestCase):
    def test_update_moves_shoots_and_draws(self) -> None:
        keys = keys_down(
            pygame.K_RIGHT,
            pygame.K_SPACE
        )
        start_x = self.defender.rect.x

        with patch(
            "pygame.key.get_pressed",
            return_value=keys
        ):
            self.defender.update(self.screen)

        self.assertEqual(
            self.defender.rect.x,
            start_x + SPEED
        )
        self.assertEqual(len(Bullet.bullets), 1)

        # Defender sprite was blitted onto the screen
        self.assertNotEqual(
            self.screen.get_at(
                self.defender.rect.center
            )[:3],
            (0, 0, 0)
        )

Test Setup
Python

class DefenderTestCase(unittest.TestCase):
    def setUp(self) -> None:
        Bullet.bullets.clear()
        Bullet.bullet_count = 0
        Bullet.DISPLAY_X = DISPLAY_X
        self.defender = Defender(
            DISPLAY_X,
            DISPLAY_Y,
            SPEED,
            LIVES
        )
        self.screen = pygame.Surface(
            (DISPLAY_X, DISPLAY_Y)
        )

    def tearDown(self) -> None:
        Bullet.bullets.clear()

Test Results

The Defender test suite contains 21 tests covering:

    3 initialisation tests
    9 movement tests
    5 shooting tests
    4 lives and score tests
    1 update test

The test suite was run using:
bash

python -m pytest -v tests/test_defender.py

The Defender tests pass:
Text

21 passed

A complete test suite run should be carried out using:
bash

python -m pytest -v tests

Manual Testing

Manual testing should include:

    Run the game with python main.py.
    Move the defender left and right.
    Hold Space and fire a bullet.
    Confirm that only one defender bullet appears.
    Move the defender into an invader bullet.
    Confirm that one life is removed.
    Confirm that the defender returns to the bottom-centre.
    Confirm that the game ends after the final life.

Conclusion

The Defender implementation combines movement, shooting, lives, score handling, and sprite rendering. Keyboard input is processed inside the Defender class, while bullets handle projectile movement and collisions.

The implementation is covered by unit tests for its main behaviour, with manual testing used to verify keyboard controls and interactions in the complete game.