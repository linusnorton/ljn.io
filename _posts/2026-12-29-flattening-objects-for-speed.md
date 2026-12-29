---
title: "Flattening objects for speed: arrays, strides and interning"
date: 2026-12-29 09:00:00
lastmod: 2026-12-29 09:00:00
description: >-
  Hash maps and arrays both have O(1) lookups, but they don't cost the same. How flattening objects into integer arrays made a Node.js journey planner over 5x faster.
layout: post
---

In 2018 I wrote a list of [Node.js performance tips](/posts/node-performance-tips). Tip number 8 was to avoid scanning large arrays by converting them into objects, swapping an O(n) scan for an O(1) lookup.

It's still good advice, but it stops one step short. I recently made my [Raptor journey planner](https://github.com/planarnetwork/raptor) over 5x faster by going the other way: taking O(1) lookups in objects and turning them back into arrays.

## The hot loop

I've [covered Raptor before](/posts/raptor-journey-planning-algorithm), but the short version is that it rides along each trip, checking whether it reaches any stop earlier than the best time found so far.

Using a simplified version of the Raptor data structures to illustrate, a trip is a list of stop times at particular stations, with times stored as seconds since midnight:

```javascript
const trip = {
  tripId: "T1",
  stopTimes: [
    {
      stop: "NRW",
      arrivalTime: 28800
    },
    {
      stop: "DIS",
      arrivalTime: 29820
    },
    {
      stop: "IPS",
      arrivalTime: 31140
    },
    {
      stop: "LST",
      arrivalTime: 35400
    }
  ]
};
```

We also keep the best arrival time at each station in an object. As we ride along a trip, we want to know if it gets us to any stop earlier than we've managed so far:

```javascript
const bestArrivals = { NRW: 28800, DIS: 30000, IPS: 31140, LST: 36300 };

for (const { stop, arrivalTime } of trip.stopTimes) {
  if (arrivalTime < bestArrivals[stop]) {
    bestArrivals[stop] = arrivalTime;
  }
}
```

The real algorithm also has to choose which trip to catch and allow time to change trains, but this is the part that runs millions of times.

There is nothing obviously wrong with it. Every lookup is O(1) and there are no nested scans to remove. But every stop costs a hash lookup on a string, and a pointer to follow just to read a number. Planning 24 journeys visits about 15 million stops, so it adds up.

This is what the CPU has to do to read those four arrival times:

![The CPU reads a pointer from the stopTimes array, follows it to an object elsewhere on the heap, reads the arrival time, then goes back to the array for the next pointer](/asset/img/flattening-objects-for-speed/following-pointers.gif){: .img-responsive }

### The stack and the heap

A running program keeps its data in two places. The **stack** holds the local variables of whichever functions are currently running. It's small and tidy: space is added to the end when a function is called and removed when it returns.

The **heap** is for everything else, such as objects and arrays that can grow or need to outlive the function that made them. They go wherever there's room, and what you get back is a pointer to that location. So an array of objects doesn't contain any objects, it contains a list of places to go and find them.

The objects might happen to be next to each other, but nothing guarantees it, and the CPU can't start fetching one until it has read the pointer that says where it is.

That doesn't make the heap slow. The arrays we're going to replace these objects with live on the heap too. What matters is how many times you have to jump around it to get to the number you want.

### The CPU cache

Jumping around is expensive because main memory is slow compared to the CPU. To avoid waiting for it, the CPU keeps copies of recently used memory in a small, very fast cache. If the value you want is already there you get it almost immediately. If it isn't, the wait can be around 100 times longer.

There are two ways the CPU tries to make sure it's there:

- **It fetches more than you asked for.** Memory is copied into the cache in blocks, usually 64 bytes at a time, so reading one value brings its neighbours along with it.
- **It guesses what you'll read next.** If you're moving through memory in a straight line, the CPU spots the pattern and starts fetching the next blocks before you ask for them. This is called prefetching.

Both work best when the data you need is side by side. With scattered objects, the neighbours might be something else's data, and there's no straight line to spot because the next address could be anywhere.

## Flattening the data

The first thing to fix is the pointers. The loop only needs the arrival times, so instead of keeping each one inside its own object, we can put the times themselves in the array.

We can also do more than one trip at a time. Trips that call at the same stops in the same order are grouped into a route, so the stops only need storing once and the times form a grid with a row for each trip. Memory doesn't have rows and columns, so the grid is stored as one long array, one trip after another:

```javascript
const stops = ["NRW", "DIS", "IPS", "LST"];

const arrivals = new Int32Array([
  28800, 29820, 31140, 35400,  // trip 0
  30600, 31620, 32940, 37200   // trip 1
]);
```

To find a time you skip over the trips before it, then count along to the stop. Each trip takes up four places, so trip 1 starts at position 4 and its arrival at Ipswich is `arrivals[1 * 4 + 2]`. The distance from one row to the next is known as the **stride**, and here it's the number of stops on the route.

This is what the same journey through memory looks like now:

![The CPU reads the four arrival times of trip 0 one after another from a single array, then jumps forward four places to read trip 1](/asset/img/flattening-objects-for-speed/contiguous-array.gif){: .img-responsive }

There is still one pointer, to the start of the array, but after that the CPU can work out where everything is without having to read anything first. It also gets the most out of the cache. A 64 byte block holds 16 of these integers, so reading one arrival usually brings the next few with it, and on a longer read the CPU can see where we're heading and fetch the next block early.

The loop now looks like this:

```javascript
const row = trip * stops.length;

for (let i = 0; i < stops.length; i++) {
  const stop = stops[i];

  if (arrivals[row + i] < bestArrivals[stop]) {
    bestArrivals[stop] = arrivals[row + i];
  }
}
```

## Numbering the stops

That leaves `bestArrivals[stop]`. It's still an object keyed by strings like `"NRW"`, so every stop still needs a hash lookup.

Those are O(1) too, but Big O tells you how the cost grows, not what it is. A hash lookup has to get the hash of the key, find where that hash is stored, compare the key and then fetch the value. An array lookup is an addition and a read.

You can't index an array with `"NRW"`, but you can if you give every stop a number. This is often called **interning**: the first time we see a stop it gets the next free integer, and every time after that we get the same one back.

```javascript
const stopIndex = new Map();
const stopIds = [];

function internStop(id) {
  let index = stopIndex.get(id);

  if (index === undefined) {
    index = stopIds.length;
    stopIndex.set(id, index);
    stopIds.push(id);
  }

  return index;
}
```

```javascript
internStop("NRW"); // 0
internStop("DIS"); // 1
internStop("NRW"); // 0 again

stopIds[0]; // "NRW"
```

The important property is that the numbers are dense: 3,000 stops are numbered 0 to 2,999 with no gaps. That means anything you know about a stop can live in an array of that length, with the stop's number as its position. For our example Norwich is 0, Diss is 1, and so on:

```javascript
const stops = new Int32Array([0, 1, 2, 3]);
const bestArrivals = new Int32Array([28800, 30000, 31140, 36300]);
```

The loop doesn't change at all, but `bestArrivals[stop]` is now an array lookup. There's nothing left except integers and arrays.

The map hasn't gone away, it has moved to the edge. A query converts its origin and destination on the way in, the algorithm works entirely in integers, and they are only turned back into names for the journeys that get returned.

This pattern works well beyond journey planning. **Convert to integers on the way in, compute on integers, convert back on the way out.**

## Adding more routes

So far we've only had one route, but there are 23,000 of them and they don't all have the same number of stops. An array of arrays would work, but every inner array is a separate object somewhere else in memory. Instead, put the routes end to end as well, and keep a second array of where each one starts:

```javascript
const stops = new Int32Array([
  0, 1, 2, 3,  // route 0 calls at all four stops
  0, 2, 3      // route 1 skips Diss
]);

const stopOffsets = new Int32Array([
  0,  // route 0 starts at position 0
  4,  // route 1 starts at position 4
  7   // route 1 ends just before position 7
]);
```

In memory the stops are one continuous line, and the offsets mark where to cut it:

```
position    0    1    2    3    4    5    6    7
stops       0    1    2    3    0    2    3
           NRW  DIS  IPS  LST  NRW  IPS  LST
            ^                   ^              ^
         route 0             route 1          end
```

The 7 isn't a third route, it's there so that every route has a next offset to compare with. The number of stops on a route is the gap between the two:

```javascript
const stopsInRoute = stopOffsets[route + 1] - stopOffsets[route];

// route 0: 4 - 0 = 4 stops
// route 1: 7 - 4 = 3 stops
```

The arrival times get the same treatment. Route 0 has two trips of four stops, so its times fill positions 0 to 7 and route 1's start at position 8:

```javascript
const arrivals = new Int32Array([
  28800, 29820, 31140, 35400,  // route 0, trip 0
  30600, 31620, 32940, 37200,  // route 0, trip 1
  32400, 34740, 39000          // route 1, trip 0
]);
const arrivalOffsets = new Int32Array([0, 8]);
```

Finding a time is now the start of the route, plus the row, plus the position along it:

```javascript
const arrival = arrivals[arrivalOffsets[route] + trip * stopsInRoute + i];
```

Ipswich is the second stop on route 1, so the first trip's arrival there is at `8 + 0 * 3 + 1`. That's position 9, which is 34740.

The downside is that arithmetic like this is easy to get wrong, and a mistake doesn't throw an error, it quietly reads another train's times. I put it all in one small `RouteCursor` class, so the algorithm asks for `routes.arrival(trip, position)` and the sums only exist in one place. It had no measurable effect on performance.

## Results

I timed the planner after each change on the same 24 journeys, three times over, using the GB rail timetable:

| Version | Time |
|---|---:|
| Objects | 12.7s |
| Flat arrays, stops looked up by name | 2.9s |
| Flat arrays, stops looked up by number | 2.4s |

That's a little over 5x faster, with the same earliest arrival for every query. Most of it came from flattening the data, and numbering the stops took off another 17%. All three versions are built on O(1) lookups, the difference is what each lookup costs. Building the arrays takes about as long as building the objects did.

*Median of five runs on Node.js 24 with a Threadripper 9980X. The first version also had other small differences, so not all of the 5x is down to the layout. The middle version is the last one with its best arrival and interchange times put back into objects keyed by stop name.*

## Packing records together

Flattening has a cost. We started with a stop time that had a stop and an arrival, and ended up with separate arrays that only make sense if you know how they line up. Add departure times and you need another array.

You can keep the fields of a record together by giving each one a fixed place, and making the stride the number of fields:

```javascript
const FIELDS = 2;
const ARRIVAL = 0;
const DEPARTURE = 1;

const stopTimes = new Int32Array([
  28800, 28800,  // Norwich
  29820, 29880,  // Diss
  31140, 31200   // Ipswich
]);

const departure = stopTimes[i * FIELDS + DEPARTURE];
```

This is a packed array of records. Every record takes up two places, so the CPU can jump straight to the departure in any of them:

![The CPU jumps two places at a time through a single array, reading the departure time from the Norwich, Diss and Ipswich records](/asset/img/flattening-objects-for-speed/packed-array.gif){: .img-responsive }

In JavaScript you have to do the arithmetic yourself, but in languages with structs or value types, such as C, Rust, Go and C#, it's what an array of them already is:

```c
struct StopTime {
  int32_t arrival;
  int32_t departure;
};

struct StopTime stop_times[3];

int32_t departure = stop_times[i].departure;
```

It reads like our original array of objects, but there are no pointers. Each `StopTime` is 8 bytes, so the compiler knows that record `i` starts `i * 8` bytes into the array and that the departure is 4 bytes after that. It's the same striding, only the compiler is doing the sums.

That only works because every record is the same size. If a record contains something that varies in length, like a string or a list, then what gets stored in the array is a pointer to it and you're back to jumping around the heap. That's another reason to number the stops: an integer always takes up the same space, while a name might not. It's also why routes with different numbers of stops still need an array of offsets, whichever language you use.

### Together or apart?

Even when you can pack records, it isn't always the best layout. It depends on what the loop reads:

- **An array of records** is best when you use most of the fields at once, as they all arrive together.
- **An array per field** is best when you only need one or two. Our loop only looks at arrivals, so if departures were packed in beside them, half of the memory being fetched would be wasted.

These are often called array of structs and struct of arrays. My planner uses an array per field, but the important part is that neither has a pointer to follow for each item.

## Use sparingly

Flat arrays are harder to read and much harder to change. They're worth it when:

- **The keys are dense**, or can be made dense. A handful of values spread over a huge range belongs in a map.
- **The data is built once and read many times.** Inserting into the middle of a flat array means moving everything after it.
- **It's the hot loop.** Everywhere else, a 10ns lookup is fine.

The 2018 advice still stands. If you're scanning an array to find something, use a map. But if that map is in the middle of your hottest loop, see if you can number the keys. Both are O(1), but some O(1)s are a lot faster than others.
