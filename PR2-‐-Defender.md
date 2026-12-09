<html><body>
<!--StartFragment--><div class="markdown-heading" dir="auto"><h1 tabindex="-1" class="heading-element" dir="auto">Defender and Stats</h1><a id="user-content-defender-and-stats" class="anchor" aria-label="Permalink: Defender and Stats" href="https://github.com/harryg00/COM4023_Space_Invaders/blob/main/wiki/Defender-and-Stats.md#defender-and-stats"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<blockquote>
<p dir="auto"><strong>Author:</strong> Oscar Pocock</p>
</blockquote>
<p dir="auto">The <strong>Defender</strong> is the player-controlled ship at the bottom of the screen. <strong>Stats</strong> is the heads-up display (HUD) that shows the player's current score and remaining lives while the game runs.</p>
<hr>
<div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">Logic</h2><a id="user-content-logic" class="anchor" aria-label="Permalink: Logic" href="https://github.com/harryg00/COM4023_Space_Invaders/blob/main/wiki/Defender-and-Stats.md#logic"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">Defender (<code>defender.py</code>)</h3><a id="user-content-defender-defenderpy" class="anchor" aria-label="Permalink: Defender (defender.py)" href="https://github.com/harryg00/COM4023_Space_Invaders/blob/main/wiki/Defender-and-Stats.md#defender-defenderpy"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<markdown-accessiblity-table>
Member | Purpose
-- | --
__init__(dis_x, dis_y, speed, Lives) | Loads and scales the sprite, sets starting lives, score 0, speed, and centres the ship at the bottom of the display.
update(screen) | Called once per frame. Runs move, then shoot, then draws the sprite.
move(screen) | Reads the keyboard. Left arrow / A moves left, Right arrow / D moves right by speed pixels. The rect is then clamped to the screen so the ship can never leave it.
shoot() | If Space is held and no defender bullet currently exists, spawns a Bullet (direction -1, i.e. upwards) at the top centre of the ship.
hit() | Called by Bullet.updateAll when an invader bullet hits the ship. Removes one life and resets the ship to the starting centre position.
getLives() / removeLife() | Read / decrement the lives counter.
getScore() / addScore(n) | Read / increase the score. addScore is called by Bullet.updateAll with the value of each invader destroyed.

</markdown-accessiblity-table>
<p dir="auto">Full suite (including <code>test_invader.py</code>): <strong>31 passed, 0 failed</strong> in about 0.06 s.</p>
<p dir="auto">The tests also run on every push and pull request through GitHub Actions (Python 3.12, headless SDL drivers).</p>
<p dir="auto"><strong>Issues found while testing</strong></p>
<ul dir="auto">
<li><code>pygame.surfarray</code> needs <code>numpy</code>, which is not in <code>requirements.txt</code>, so the drawing tests use <code>Surface.get_bounding_rect()</code> instead.</li>
<li><code>Bullet.DISPLAY_X</code> must be set before a bullet is created (it is used for stereo panning of the shoot sound). The defender tests set it in <code>setUp</code>.</li>
</ul><!--EndFragment-->
</body>
</html>Defender and Stats

    Author: Oscar Pocock

The Defender is the player-controlled ship at the bottom of the screen. Stats is the heads-up display (HUD) that shows the player's current score and remaining lives while the game runs.
Logic
Defender (defender.py)
Member 	Purpose
__init__(dis_x, dis_y, speed, Lives) 	Loads and scales the sprite, sets starting lives, score 0, speed, and centres the ship at the bottom of the display.
update(screen) 	Called once per frame. Runs move, then shoot, then draws the sprite.
move(screen) 	Reads the keyboard. Left arrow / A moves left, Right arrow / D moves right by speed pixels. The rect is then clamped to the screen so the ship can never leave it.
shoot() 	If Space is held and no defender bullet currently exists, spawns a Bullet (direction -1, i.e. upwards) at the top centre of the ship.
hit() 	Called by Bullet.updateAll when an invader bullet hits the ship. Removes one life and resets the ship to the starting centre position.
getLives() / removeLife() 	Read / decrement the lives counter.
getScore() / addScore(n) 	Read / increase the score. addScore is called by Bullet.updateAll with the value of each invader destroyed.

Key rules

    Only one defender bullet may be on screen at a time (Bullet.hasDefenderBullet()), which matches the original arcade game and stops bullet spamming. Invader bullets do not block shooting.
    Holding left and right together cancels out.
    main.py checks defender.getLives() <= 0 each frame to trigger the game-over screen. (The hit() method has a placeholder comment for this but the check lives in main.py.)

Stats (stats.py)

    write(txt, colour, X, Y, screen) renders txt with the game font and blits it so that its middle-left edge sits at (X, Y).
    update(screen, defender) builds two strings and draws them in green:
        "score: <defender.getScore()>" at (10, 40) (top left)
        "Lives: <defender.getLives()>" at (770, 40) (top right)
    It only reads from the defender, so the HUD can never change game state.

    Note: the end-of-game statistics (high score, play time, bullets shot, etc.) are saved to / read from stats.json by save_stats() / get_stats() in main.py. They use the defender's getScore() and getLives() but are separate from the in-game HUD in stats.py.

Data flow

keyboard ──► Defender.move / shoot ──► Bullet
                                         │ (hits invader)
                          Defender.addScore ◄┘
Bullet (invader's) ──► Defender.hit ──► removeLife
Defender.getScore / getLives ──► stats.update ──► screen

Design

    Sprite: assests/images/defender.png, scaled to 100 × 60 px.
    Start position: horizontally centred, 10 px from the bottom edge (rect.center = (dis_x // 2, dis_y - 10)).
    Controls: arrow keys and WASD (A/D) for movement so either hand layout works; Space to fire.
    Speed and lives are not hard coded in the class. They are passed in from constants in main.py (PLAYER_SPEED, START_LIVES), so difficulty can be tuned in one place.
    HUD: uses the same retro font as the rest of the game (assests/ATROX.TTF, size 80) in green on the space background. Score sits top-left, lives top-right, both vertically centred on y = 40 so they line up. Because write anchors on the text's middle-left, the text grows rightwards from a fixed point and does not jump around as digits change.
    Respawn: after being hit the ship is returned to the centre, giving the player a clear, predictable restart position.

Development

    Defender class created with movement (left/right) and the sprite loaded from assests/.
    Screen clamping added with rect.clamp_ip(screen.get_rect()) after the ship was able to move off screen.
    Shooting added by creating Bullet objects, later limited to one defender bullet at a time via Bullet.hasDefenderBullet().
    Lives and score added (hit, removeLife, addScore, getters) so the Bullet class could report collisions to the defender.
    WASD support added alongside the arrow keys.
    Stats HUD written in stats.py, initially using separate fonts, then unified to a single game font (all use same font).
    Stats screen / death screen (PR #56, main.py) extended to use the defender's final score and lives, and stats.json for the persistent statistics.
    Unit tests written for both modules (tests/test_defender.py, tests/test_stats.py) and run automatically by GitHub Actions.

Known limitations / future work

    Defender.hit() still contains an empty if lives <= 0: pass block. Game over is handled in main.py instead, so this could be removed or tidied.
    Defender input is read directly with pygame.key.get_pressed(). This is simple, but means tests have to patch it.
    stats.py calls pygame.init() and loads the font at import time.

Relevant files
File 	Description
[defender.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/defender.py) 	Defender class.
[stats.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/stats.py) 	In-game HUD (write, update).
[bullet.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/bullet.py) 	Bullet behaviour. Calls Defender.addScore and Defender.hit.
[main.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/main.py) 	Creates the defender, calls defender.update and stats.update each frame, handles game over and stats.json.
assests/images/defender.png 	Defender sprite.
assests/ATROX.TTF 	Font used by the HUD.
[tests/test_defender.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/tests/test_defender.py) 	Defender unit tests.
[tests/test_stats.py](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/tests/test_stats.py) 	Stats HUD unit tests.
[.github/workflows/tests.yml](https://github.com/harryg00/COM4023_Space_Invaders/blob/main/blob/main/.github/workflows/tests.yml) 	CI that runs the tests.
Testing plan

Tests use unittest classes run through pytest. The environment variables SDL_VIDEODRIVER=dummy and SDL_AUDIODRIVER=dummy let pygame run headless, locally and in GitHub Actions. Keyboard input is simulated by patching pygame.key.get_pressed, and stats.write is patched where only the text/position needs checking.
tests/test_defender.py
Area 	Test 	Expected
Init 	test_initial_state 	Lives = given value, score = 0, speed stored.
Init 	test_starts_centred_at_bottom 	Centre is (dis_x // 2, dis_y - 10).
Init 	test_image_is_scaled 	Image is 100 × 60.
Move 	test_no_keys_does_not_move 	x unchanged.
Move 	test_left_arrow_moves_left / test_a_key_moves_left 	x decreases by speed.
Move 	test_right_arrow_moves_right / test_d_key_moves_right 	x increases by speed.
Move 	test_left_and_right_cancel_out 	x unchanged.
Move 	test_clamped_at_left_edge / test_clamped_at_right_edge 	Ship stays inside the screen.
Shoot 	test_space_fires_upward_bullet_from_top_centre 	One bullet, direction -1, at ship's top centre.
Shoot 	test_no_space_does_not_fire 	No bullet.
Shoot 	test_only_one_defender_bullet_at_a_time 	Second Space press adds no bullet.
Shoot 	test_can_fire_again_after_bullet_removed 	Can fire after the bullet is gone.
Shoot 	test_invader_bullet_does_not_block_shooting 	Invader bullet does not stop firing.
Lives/score 	test_remove_life_decrements 	Lives − 1.
Lives/score 	test_hit_removes_life_and_recentres 	Lives − 1 and ship returns to the start position.
Lives/score 	test_lives_reach_zero_after_enough_hits 	Lives = 0 after N hits.
Lives/score 	test_add_score_accumulates 	10 + 30 = 40.
Update 	test_update_moves_shoots_and_draws 	One frame moves, fires and draws the sprite.
tests/test_stats.py
Area 	Test 	Expected
write 	test_write_blits_text_with_midleft_at_position 	One blit, rect midleft == (X, Y).
write 	test_write_draws_visible_pixels 	Text actually draws pixels.
write 	test_write_longer_text_is_wider 	Longer string gives a wider rect.
update 	test_update_writes_score_and_lives 	Texts are "score: 120" and "Lives: 2".
update 	test_update_uses_green_and_expected_positions 	Green at (10, 40) and (770, 40).
update 	test_update_passes_screen_through 	Same screen object is used for drawing.
update 	test_update_reflects_zero_lives 	Shows "Lives: 0".
update 	test_update_renders_to_real_surface 	Real surface receives pixels.
Manual checks

    Run python main.py and check that the ship moves smoothly with arrows and A/D and stops at both edges.
    Check that Space fires only one bullet at a time.
    Check that being hit reduces the lives on the HUD and returns the ship to the centre.
    Check that destroying an invader raises the on-screen score.

Test results

Run with:

python -m pytest -v tests

File 	Tests 	Passed 	Failed
tests/test_defender.py 	21 	21 	0
tests/test_stats.py 	8 	8 	0

Full suite (including test_invader.py): 31 passed, 0 failed in about 0.06 s.

The tests also run on every push and pull request through GitHub Actions (Python 3.12, headless SDL drivers).

Issues found while testing

    pygame.surfarray needs numpy, which is not in requirements.txt, so the drawing tests use Surface.get_bounding_rect() instead.
    Bullet.DISPLAY_X must be set before a bullet is created (it is used for stereo panning of the shoot sound). The defender tests set it in setUp.