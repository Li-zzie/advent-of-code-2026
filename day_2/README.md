# Advent of Code 2026 - Day 2

## The Challenge

The challenge was to calculate how far a robot travels while following a sequence of colour instructions.

The robot moves along a repeating pattern of six colours:

`roygbv`

- `r` = Red
- `o` = Orange
- `y` = Yellow
- `g` = Green
- `b` = Blue
- `v` = Violet

The robot starts at a red waypoint and, for each instruction, travels forward to the next occurrence of that colour.

The important thing to remember is that if the robot is already standing on the colour it needs to reach, it has to travel all the way around the loop (6 positions) to find the next occurrence.

The goal is to calculate the total distance travelled after following all instructions.

---

## My Approach

### 1. First attempt – Searching through the waypoint pattern

I initially thought I'd approach this by creating a repeating string of the waypoint colours and looping through it to find the next destination.

I started with something like this:

```python
distance = 0
roygbv = "roygbvroygbv"
placemarker = "0"

for destination in instructions:
    if destination == placemarker:
        distance += 6
        continue

    for waypoint in roygbv:
        if waypoint != placemarker:
            continue
        elif waypoint != destination:
            placemarker = waypoint
            distance += 1

        distance += 1

    placemarker = destination

print(distance)
```

Looking back, I was making this much more complicated than it needed to be.

I was trying to keep track of where the robot was, find its current position in the repeating string, identify the next destination and increment the distance as it moved.

I also started losing track of my own logic because I was changing the position marker inside nested loops.

I realised I was spending more time managing the string than actually solving the problem.

So I scrapped this approach and started looking at indexing instead.

### 2. Second attempt – Using indexes

I realised that because there are only six possible waypoint colours, I could assign each one an index.

Rather than searching through a repeating string, I could just use Python's `.index()` method to find the position of each colour.

```python
roygbv = "roygbv"

WayPointIndex = roygbv.index(WayPoint)
```

This gives me the following:

| Colour | Index |
|---|---:|
| r | 0 |
| o | 1 |
| y | 2 |
| g | 3 |
| b | 4 |
| v | 5 |

I could then compare the current waypoint index with the index of the destination.

This made the problem considerably easier because I no longer needed to search through the repeating string.

### 3. Working out the distance

My next step was calculating the distance between the current waypoint and the destination.

Initially, I thought I could just subtract the current index from the destination index:

```python
Distance = WayPointIndex - CurrentWayPoint
```

This worked when the destination was further along the sequence, but I quickly realised it wouldn't work when the robot needed to wrap around from violet back to red.

For example, going from violet (index 5) to orange (index 1):

`1 - 5 = -4`

But the actual distance should be 2:

`v → r → o`

I needed to account for the fact that the sequence repeats.

I decided to check whether the distance was negative and, if it was, add 6:

```python
Distance = WayPointIndex - int(CurrentWayPoint)

if Distance < 0:
    Distance += 6
```

This meant I could calculate the forward distance without needing to create a longer repeating string.

### 4. Handling the starting position

There was one more thing I needed to consider.

The robot starts at red (index 0), but if the first instruction is also red, I don't want to count 6 positions because the robot hasn't travelled anywhere yet.

However, if the robot has already started moving and receives another red instruction, it does need to travel 6 positions.

I initially experimented with setting `CurrentWayPoint` to `0.1` instead of `0`. This meant it would still round down to 0 when using `int()`, but wouldn't trigger my check for matching indexes.

It was a bit of a workaround, so I eventually recognised that a separate flag would be a cleaner way of distinguishing the first instruction from subsequent instructions.

---

## Final Solution

After working through the indexing approach, I eventually got to a solution I was happy with.

I decided to use `0.1` as my starting `CurrentWayPoint` rather than `0`. This was a little workaround to distinguish the robot's initial position from returning to the same colour later.

Because I'm using `int()` when calculating the distance, `0.1` effectively behaves like index 0. However, it doesn't trigger my check for matching indexes on the first instruction.

My final code looked like this:

```python
roygbv = "roygbv"
TotalDistance = 0
CurrentWayPoint = 0.1

for WayPoint in instructions:
    WayPointIndex = roygbv.index(WayPoint)

    if WayPointIndex == CurrentWayPoint:
        TotalDistance += 6
        continue

    Distance = WayPointIndex - int(CurrentWayPoint)

    if Distance < 0:
        Distance += 6

    TotalDistance += Distance
    CurrentWayPoint = WayPointIndex

    print(Distance)

print(TotalDistance)
```

### A little AI intervention...

After getting my solution working, I put it into AI to get some feedback.

AI decided that rather than using my `0.1` workaround, I should introduce a separate Boolean variable called `FirstInstruction` to make the code easier to read.

The suggested version looked like this:

```python
instructions = "oygbvr"
roygbv = "roygbv"

TotalDistance = 0
CurrentWayPoint = 0
FirstInstruction = True

for WayPoint in instructions:
    WayPointIndex = roygbv.index(WayPoint)

    if WayPointIndex == CurrentWayPoint and not FirstInstruction:
        Distance = 6
    else:
        Distance = WayPointIndex - CurrentWayPoint

        if Distance < 0:
            Distance += 6

    TotalDistance += Distance
    CurrentWayPoint = WayPointIndex
    FirstInstruction = False

    print(Distance)

print(TotalDistance)
```

Admittedly, this is probably a cleaner way of doing it, but I decided to stick with my original solution.

I mean, if AI can't understand my code, it can't replace me, right? XD

Jokes aside, it was interesting seeing another way to handle the same problem. I understood why the Boolean approach was suggested, but I was happy with the logic I'd worked out myself.

---

> **🌸 Something I learnt!**
> 
> I think the biggest thing I learned was not to overcomplicate a problem. My first approach involved nested loops and repeatedly searching through a string, when I really only needed to work with six possible indexes.
> Another thing was recognising when to scrap an approach rather than keep trying to fix it. Sometimes stepping back and looking at the problem differently is much easier than adding more and more logic to code that's already becoming complicated.
