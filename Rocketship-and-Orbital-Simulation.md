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

# Orbital Simulation

Similar to the rocket simulation whereas we plot the static image and an animation. A few new features:

1. We call a method from another method with:

```python
self.message()
```

2. Call a method within a method:

```python
    def move_up(self):
        # Increment the y-position of the rocket.
        self.y += 1

        def sendmessage(self):
            print("data")

        sendmessage(self)
```

3. Note you only need to `self` an attribute if its going to be changing. You can have global fixed variables that you can define at the top
of your class.

```python
import math
from random import *
import matplotlib.pyplot as plt
#https://stackoverflow.com/questions/9401658/how-to-animate-a-scatter-plot
#https://brushingupscience.com/2016/06/21/matplotlib-animations-the-easy-way/
import matplotlib.animation as animation
import numpy as np

class Planet():
    # Rocket simulates a rocket ship for a game,
    #  or a physics simulation.
    
    def __init__(self, x=1, y=0,vx=0,vy=0,ax=0,ay=0):
        # Each rocket has an (x,y) position.
        self.x = x
        self.y = y
        self.vx = vx
        self.vy = vy
        self.GM = 1 #6.67E-11
        self.dt = 0.1


    def message(self):
        print(f"planet moving x = {self.x} y = {self.y}")
        # return 50


    def move_up(self):
        # Increment the y-position of the rocket.
        self.y += 1

        def sendmessage(self):
            print("data")

        sendmessage(self)



    def move_planet(self, x_increment=0, y_increment=1):

        r = math.sqrt(self.x**2 + self.y**2)
        a = self.GM/r**2
        ax = -1*a*self.x/r
        ay = -1*a*self.y/r
        # self.x += x_increment
        # self.y += y_increment
        # print(f"vx = {self.vx} vy = {self.vy} x = {self.x} y = {self.y} r = {r} a = {a} ax = {ax} ay = {ay}")
        self.vx = self.vx + ax*self.dt
        self.vy = self.vy + ay*self.dt

        self.x = self.x + self.vx*self.dt
        self.y = self.y + self.vy*self.dt
        # print(f"vx = {self.vx} vy = {self.vy} x = {self.x} y = {self.y} r = {r} a = {a} ax = {ax} ay = {ay}")

        # plt.scatter(self.x,self.y,color='red')
        self.message()
        # val = self.message()
        # print(f"new val = {val}")


    def get_distance(self, other_rocket):
        # Calculates the distance from this rocket to another rocket,
        #  and returns that value.
        distance = math.sqrt((self.x-other_rocket.x)**2+(self.y-other_rocket.y)**2)
        return distance


# Make a series of rockets at different starting places.
planets = []
planets.append(Planet(0,0,0,0)) # sun
planets.append(Planet(1,0,0,1.2)) # mercury
planets.append(Planet(-1,0.5,0,1.2)) #venus

# Show where each rocket is.
for index, planet in enumerate(planets):
    print("Original Position of Rocket %d is at (%d, %d)." % (index, planet.x, planet.y))

# Move each rocket a different amount.
# planets[0].move_rocket()

planets[0].move_up()

fig, ax = plt.subplots()
fig2, ax2 = plt.subplots()

ax.scatter(planets[0].x,planets[0].y,color='orange',s=1000)

ax2.scatter(planets[0].x,planets[0].y,color='orange',s=1000)


planets_x = []
planets_y = []

dt = 300

for i in range(dt):
    planets[1].move_planet()
    planets[2].move_planet()
    # for animation
    planets_x.append(planets[1].x)
    planets_y.append(planets[1].y)
    # ax.scatter(planets[1].x,planets[1].y,color='red')
    # ax.scatter(planets[2].x,planets[2].y,color='brown')
    ax2.scatter(planets[1].x,planets[1].y,color='red')
    ax2.scatter(planets[2].x,planets[2].y,color='brown')

# for animation
s = ax.scatter(planets_x,planets_y,color='red')

def update(i):
    s.set_offsets(np.column_stack([planets_x[i], planets_y[i]]))
    # s.set_offsets(np.column_stack([data[i][0], data[i][1]]))

ani = animation.FuncAnimation(fig, update, frames=dt, interval=10)
# plt.grid()
plt.show()


```

![image](https://user-images.githubusercontent.com/29664888/163469743-1240fe9e-6340-4057-bfa1-2509bdb418c6.png)


Reference: http://introtopython.org/classes.html

