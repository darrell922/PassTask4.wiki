## Line 3-11
[[image/3-11.PNG]]
> Explanation
- Readkey is used to read any key the user had pressed.

## Line 12-22
[[image/12-22.PNG]]
> Explanation
- These are variable used in the code

## Line 23-32
[[image/23-32.PNG]]
> Explanation
- Background color is set the dark gray using ConsoleColor
- DelayInMillisecs is to set the speed of the snake
- Trail is set to false so that the trail of the snake will not shown in the app.

## Line 34-77
[[image/arrow.PNG]]
> Explanation
- Console.ForegroundColor = ConsoleColor.Black is to set the default color of the snake to black.
- When moving upwards, color change to red
- When moving downwards, color change to cyan
- When moving left, color change to green
- When moving right, color change to black

## Line 80-82
[[image/track.PNG]]
> Explanation
- Ensure that the track of the snake is not shown. As the track output is ' '.

## Line 86-100
[[image/86-100.PNG]]
> Explanation
- This code is to calculate new position of the snake
- Note x set to 0 because we use the whole width, but y set to 1 because we use top row for instructions

## Line 102-103
[[image/102-103.PNG]]
> Explanation
- It stops for some amount of time depending on the value written in line 29