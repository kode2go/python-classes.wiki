# Rocketship Example

In this example using classes we will create a class called `Rocket` that has x and y coordinates and then methods that propel its position, i.e change
its x and y coordinates. All this we have seen in the previous lesson. We also created another class called `Shuttle`. We can create as many classes as we want in a file but what we want is for them to interact with each other. We may have a main class and then others that may have sub properties. This is what we call inheritance, where we want to inherit attributes and methods from one class and use it another. Like how a child inherits from their parents. Or we may have a school class and then another class for teachers and another for students. The teachers and students will all share attributes of the school while still maintaining their own unique attributes.

So what we did was defined another class as `class Shuttle(Rocket)` where inside we have the two brackets we define from what class we will inherit.
So `Rocket` is our main or parent class and `Shuttle` is a part or child of the `Rocket`. Why did we want this relationship? As a shuttle is just a
reusable rocket!

Now importantly we must decide what attributes and methods we want from the parent. If we want to initialize it the same well as `Rocket` we do that with the `__super__` command. If we do not, then the `Shuttle` class `__init__` method will override `Rocket` class `__init__` method.

```python
class Shuttle(Rocket):    
    def __init__(self, x=0, y=0, flights_completed=0): 	
        super().__init__(x, y)
        self.flights_completed = flights_completed
```

Instead of `super().__init__(x, y)` you can also use `Rocket.__init__(self, x, y)` but it is a bit quicker to use `super`.

The rest of the code is quite straight forward how we are move the position of the rocket and displaying information.

Also, you will see we are creating a few instances of the class using `shuttles.append(Shuttle(x, y, flights_completed))`. Note, we do not 
need to create instances of `Rocket`.

Have a look at the example below:

```python
import math
from random import *

class Rocket():
    # Rocket simulates a rocket ship for a game,
    #  or a physics simulation.
    
    def __init__(self, x=0, y=0):
        # Each rocket has an (x,y) position.
        self.x = x
        self.y = y


    def move_up(self):
        # Increment the y-position of the rocket.
        self.y += 1

    def move_rocket(self, x_increment=0, y_increment=1):
        # Move the rocket according to the paremeters given.
        #  Default behavior is to move the rocket up one unit.
        self.x += x_increment
        self.y += y_increment

    def get_distance(self, other_rocket):
        # Calculates the distance from this rocket to another rocket,
        #  and returns that value.
        distance = math.sqrt((self.x-other_rocket.x)**2+(self.y-other_rocket.y)**2)
        return distance


class Shuttle(Rocket):
   
    def __init__(self, x=0, y=0, flights_completed=0):
        super().__init__(x, y)
        self.flights_completed = flights_completed

# Make a series of rockets at different starting places.
rockets = []
rockets.append(Rocket())
rockets.append(Rocket(0,10))
rockets.append(Rocket(100,0))

# Show where each rocket is.
for index, rocket in enumerate(rockets):
    print("Original Position of Rocket %d is at (%d, %d)." % (index, rocket.x, rocket.y))

# Move each rocket a different amount.
rockets[0].move_rocket()
rockets[1].move_rocket(10,10)
rockets[2].move_rocket(-10,0)

# Show where each rocket is.
for index, rocket in enumerate(rockets):
    print("New Position Rocket %d is at (%d, %d)." % (index, rocket.x, rocket.y))

# Show the distance between them.
distance = rockets[0].get_distance(rockets[1])
print("The rockets are %f units apart." % distance)

print("\n")

# Create several shuttles and rockets, with random positions.
#  Shuttles have a random number of flights completed.

shuttles = []
for x in range(0,3):
    x = randint(0,100)
    y = randint(1,100)
    flights_completed = randint(0,10)
    shuttles.append(Shuttle(x, y, flights_completed))

# Show the number of flights completed for each shuttle.
for index, shuttle in enumerate(shuttles):
    print("Shuttle %d has completed %d flights." % (index, shuttle.flights_completed))

print("\n")    
# Show the distance from the first shuttle to all other shuttles.
first_shuttle = shuttles[0]
for index, shuttle in enumerate(shuttles):
    distance = first_shuttle.get_distance(shuttle)
    print("The first shuttle is %f units away from shuttle %d." % (distance, index))

```

Output:
```
Original Position of Rocket 0 is at (0, 0).
Original Position of Rocket 1 is at (0, 10).
Original Position of Rocket 2 is at (100, 0).
New Position Rocket 0 is at (0, 1).
New Position Rocket 1 is at (10, 20).
New Position Rocket 2 is at (90, 0).
The rockets are 21.470911 units apart.


Shuttle 0 has completed 10 flights.
Shuttle 1 has completed 1 flights.
Shuttle 2 has completed 10 flights.


The first shuttle is 0.000000 units away from shuttle 0.
The first shuttle is 79.404030 units away from shuttle 1.
The first shuttle is 97.862148 units away from shuttle 2.
```

Reference: http://introtopython.org/classes.html