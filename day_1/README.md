# Advent of Code 2026 - Day 1

## The Challenge

The challenge was to identify the three most common ID numbers in a list of container IDs.

The Elves needed to find specific supplies for Christmas, and rather than searching through every container individually, I needed to work out which IDs appeared most frequently.

The input was a text file containing a list of numbers, with each ID appearing on a separate line.

The goal was to identify the three IDs that appeared most often.

---

## My Approach

### 1. Reading the input file

My first step was getting the numbers from the input file into Python.

I used `open()` to access the file, then looped through each line, stripped away the newline characters and converted the values into integers.

```python
with open("input.txt", "r") as file:
    numbers = [int(line.strip()) for line in file]
```

This gave me a list of integers that I could work with.

I used a list comprehension here because it allowed me to read, clean and convert the values in one go, rather than having to write out a separate loop.

### 2. Counting how often each ID appears

Next, I needed to work out how many times each ID appeared in the list.

I decided to use a dictionary for this.

Each unique ID would become a key, and its value would represent how many times that ID appeared.

```python
ID_Counts = {}

for ID in numbers:
    if ID in ID_Counts:
        ID_Counts[ID] += 1
    else:
        ID_Counts[ID] = 1
```

The logic was fairly straightforward:

- If the ID already existed in the dictionary, increase its count by 1.
- If it didn't exist yet, add it to the dictionary with a starting count of 1.

For example, if my input looked something like this:

```python
numbers = [12, 15, 12, 20, 15, 12]
```

The resulting dictionary would look like this:

```python
{
    12: 3,
    15: 2,
    20: 1
}
```

This meant I could see exactly how frequently each unique ID appeared without having to repeatedly search through the original list.

### 3. Finding the three most common IDs

Once I had the counts, I needed a way to identify the three highest values.

I imported Python's `heapq` module, which includes a function called `nlargest()`.

```python
import heapq

ContraptionsGizmosApparatuses = heapq.nlargest(
    3,
    ID_Counts.items(),
    key=lambda x: x[1]
)
```

There are a few things happening here.

- `3` tells Python that I only want the three largest results.
- `ID_Counts.items()` gives me the dictionary's key-value pairs (ID and count).
- `key=lambda x: x[1]` tells Python to compare the items using their second value, which is the frequency count rather than the ID itself.

The result is a list of three tuples containing the IDs and their corresponding counts.

I could then loop through those results and multiply the three IDs together.

```python
base = 1

for ID, count in ContraptionsGizmosApparatuses:
    base *= ID
```

I started `base` at 1 because I was multiplying the values together. Starting at 0 would obviously mean the result would always be 0!

### 4. Finding the three least common IDs

While working through the challenge, I also decided to calculate the three least common IDs.

This wasn't needed for the original question, but I thought it would be interesting to see the other end of the frequency list.

Fortunately, `heapq` has another function called `nsmallest()`, which works in pretty much the same way as `nlargest()`.

```python
ThingamabobsThingamajigsScrews = heapq.nsmallest(
    3,
    ID_Counts.items(),
    key=lambda x: x[1]
)
```

Rather than returning the three highest counts, this gives me the three lowest.

I then used the same multiplication approach:

```python
base_1 = 1

for ID, count in ThingamabobsThingamajigsScrews:
    base_1 *= ID
```

This meant I could calculate both results using the same dictionary, without needing to repeat the counting process.

---

## Final Solution

After getting everything working, my final code looked like this:

```python
import heapq

with open("input.txt", "r") as file:
    numbers = [int(line.strip()) for line in file]

# Count how often each ID appears
ID_Counts = {}

for ID in numbers:
    if ID in ID_Counts:
        ID_Counts[ID] += 1
    else:
        ID_Counts[ID] = 1

# Find the three most common IDs
ContraptionsGizmosApparatuses = heapq.nlargest(
    3, ID_Counts.items(), key=lambda x: x[1]
)

base = 1

for ID, count in ContraptionsGizmosApparatuses:
    base *= ID

# Find the three least common IDs
ThingamabobsThingamajigsScrews = heapq.nsmallest(
    3, ID_Counts.items(), key=lambda x: x[1]
)

base_1 = 1

for ID, count in ThingamabobsThingamajigsScrews:
    base_1 *= ID

print(base)
print(base_1)
```

> **🌸 Something I'm proud of!**
>The solution uses a dictionary to keep track of how frequently each ID appears, then heapq to retrieve the three highest and lowest frequency entries.

>As I've been working on understanding Big O notation and time complexity, I was thinking about how efficiently my solution processes the input.

>Rather than repeatedly searching through the original list to count each ID, I build a dictionary in a single pass. This means the counting process is O(n), where n is the number of IDs in the input.

>I can then reuse that dictionary to find both the most and least common IDs, rather than having to repeat the counting process.

>Using heapq.nlargest() and heapq.nsmallest() also avoids having to manually sort the entire collection when I only need three results.

>A relatively straightforward coding problem, but a cute opportunity to put some of my learning around Big O notation into practice!