# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Anyone who wants a cozy timer: people who like cute, calm, kawaii things and want to time a short task, a break or a study session without a harsh, clinical countdown. They open it in a browser tab on a laptop or on a phone.

## Product Purpose
Wisteria Seasons is a calm timer first. The illustrated scene (a peach plant pot with a face on a window sill, wisteria outside an arched window) makes timing feel gentle instead of stressful. Success means a person can start, read and stop a timer at a glance, and enjoys the scene while it runs.

## Positioning
The timer lives inside a small hand-drawn world: four dice on the sill are the presets, an hourglass turns and fills with the die's colour, each die brings its season to the wisteria, and a wind bell plays a tune when time is up.

## Operating Context
Left open in a tab or on a phone propped up beside the person while they work, study or rest; glanced at, not stared at.

## Capabilities and Constraints
- Presets: pink 30 sec (spring), green 1 min (summer), orange 5 min (autumn), purple 10 min (winter). Tapping a die adds its time (once per die) and brings its season; tapping it again takes its time off; tapping the hourglass pauses or resumes. Touch reacts like hover on phones.
- The bell can be rung, the pot reacts to hover, rubbing and taps, and the ladybug and butterfly react when approached.
- Everything is one `index.html` (plain HTML, CSS and canvas JavaScript, no build step), deployed on Vercel.
- Must work well on phones with touch.

## Brand Commitments
- The hand-drawn, cozy kawaii style of the scene (pot, wisteria, creatures, dice) stays.
- The scene keeps its own colours in light and dark themes.

## Evidence on Hand
No testimonials, user counts or press exist; none may be invented.

## Product Principles
1. The timer is the job: its state must be readable at a glance on any screen.
2. Gentle, never alarming: motion, sound and copy stay soft.
3. The scene is the interface: controls outside it mirror what the dice already do, they don't replace them.
4. Touch first: every control is comfortable to tap on a phone.

## Accessibility & Inclusion
Timer controls work by keyboard and screen reader (status is announced politely); motion respects reduced-motion settings.
