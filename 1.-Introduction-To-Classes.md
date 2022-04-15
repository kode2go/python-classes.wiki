Welcome to the python-classes wiki!

So this is a continuation of the main python course found [here](https://github.com/kode2go/python/wiki) and should only be done
if you have completed that introductory course.

We will be covering classes through a few examples namely a bank account, coordinates, [rocket ship and orbital simulation](https://github.com/kode2go/python-classes/wiki/Rocketship-Example), and blockchains (link).
We will do it using a class and then not using a class, to see the pro's and con's of classes.

Let us get started!

# Classes Are Everywhere

Indeed! Classes are the bedrock of the Python programming language and all object oriented programming languages. Anytime you did the following command:

```python
x = 50.5
print(type(x))
```

You got the output being `<class 'float'>` that is the type of variable is actually defined as a class. And you will see so is everything else in Python. 

Now what are classes? Well they can be quite overwhelming if you are new to programming and certainly don't need to know how to use it. However, it is a good practice to understand how to use them and they may come in handy for your research or coding work you want to do. 

So in a nutshell they are a more advanced version of a function that we learnt about before. Classes are much more dynamic and they are able to store information very efficiently.

# The Bank Account Example

Let us first look at a real world example of a bank account. A bank account is a unique record of information regarding funds and transactions.
Typical transactions would be to deposit and withdraw funds and also to get the balance of the account.

So let us jump right in!

To create a class we can define it in the following way:

```python
class BankAccount:
	print("this is a BankAccount class")

mybankAccount = BankAccount()
yourbankAccount = BankAccount()

print(mybankAccount)
print(yourbankAccount)


```

Output:
```
this is a BankAccount class
<__main__.BankAccount object at 0x00000208DCBF3FD0>
<__main__.BankAccount object at 0x00000208DCD6C748>
```

You see that it prints something called an `object` with unique numbers ending in `FD0` and `748`. What this means is that we created a new and unique version or template of the class. The more correct term to use is to say we created two new `instances` of the BankAccount class. This is what we expect for a bank account, each one should be unique. A function does not really have this functionality, you would need to create a new function for each new account you want to create, so this makes classes reusable. 

Just like functions we can also assign it variables.

```python
class BankAccount:
	print("this is a BankAccount class")
	balance = 10000

mybankAccount = BankAccount()
yourbankAccount = BankAccount()

print(f"mybankAccount balance = {mybankAccount.balance}")
print(f"yourbankAccount balance = {yourbankAccount.balance}")
```

Output:

```
this is a BankAccount class
mybankAccount balance = 10000
yourbankAccount balance = 10000
```

But then is the same functionality as a function. In most cases balances will be different so how do we do that. 
Well we need to create a function or more correctly inside the class to initialize unique variables like this:

```python
class BankAccount():
	print("this is a BankAccount class")
	def __init__(self, initial_amount):
		self.balance = initial_amount

mybankAccount = BankAccount(10000)
yourbankAccount = BankAccount(50000)

print(f"mybankAccount balance = {mybankAccount.balance}")
print(f"yourbankAccount balance = {yourbankAccount.balance}")
```

Output

```
this is a BankAccount class
mybankAccount balance = 10000
yourbankAccount balance = 50000
```

Two important features that comes with classes are the keywords `__init__` and `self`. For now, we will just say that `__init__` is used
to initialize variables for the unique bank account class and `self` refers to that unique bank account object of the class, it almost acts like a global variable in the class. Note, that all classes should have this type of function or method def `__init__(self, variable_names)`.

So you can see that now we are giving unique values to the bank accounts we created and a record is recorded for each one separately as `objects`.

Now let us create a function or more correctly a method to perform a deposit, withdraw and get balance. That is done in the following way:

```python
class BankAccount():
    print("this is a BankAccount class")
    def __init__(self, initial_amount):
        self.balance = initial_amount

    def deposit(self,amount):
        self.balance += amount

    def withdraw(self,amount):
        if self.balance >= amount:
            self.balance -= amount
        else:
            print('Insufficient balance')

    def get_balance(self):
        return self.balance

mybankAccount = BankAccount(10000)
yourbankAccount = BankAccount(50000)

print(f"mybankAccount balance = {mybankAccount.balance}")
print(f"yourbankAccount balance = {yourbankAccount.balance}")

print('Your balance for mybankAccount is: ', mybankAccount.get_balance())
print('Your balance for yourbankAccount is: ', yourbankAccount.get_balance())

print('Deposit 1500 to mybankAccount')
mybankAccount.deposit(1500)
print('Withdraw 3950 from yourbankAccount')
yourbankAccount.withdraw(3950)

print('Your balance for mybankAccount is: ', mybankAccount.get_balance())
print('Your balance for yourbankAccount is: ', yourbankAccount.get_balance())
```

Output:

```
this is a BankAccount class
mybankAccount balance = 10000
yourbankAccount balance = 50000
Your balance for mybankAccount is:  10000
Your balance for yourbankAccount is:  50000
Deposit 1500 to mybankAccount
Withdraw 3950 from yourbankAccount
Your balance for mybankAccount is:  11500
Your balance for yourbankAccount is:  46050
```

So we have clearly shown the most functions of two separate bank accounts. That of getting the balance, depositing, and withdrawing. Note, for new function or method we defined it as `def nameOfMethod(self,InputVariable)` where `self` must always be present as it represents that unique object which is an instance of the class. Also notice that we used `self.balance` throughout the different methods to alter its value.

We can add more features or attributes a bank account like the account holders name and account number like this:

```python
class BankAccount:
    def __init__(self, name, account_number, initial_amount):
        self.name = name
        self.no = account_number
        self.balance = initial_amount
```

Or whichever other features you want.

Now how would you do this with out classes, well it would be more complex. You would have to create functions for each new account and then you 
would need to save all this changing information somewhere, either in data structure or even in a file which you would need to read and write from all the time. While classes does this all for you as built-in features.

# Coordinates Example

You may need to work with coordinates at some points that are constantly changing and you would like to perform some calculations on the point too.
So then a class for a point coordinate would work well. Have a look at the example below:

```python
import math

class Point:

    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y

    def distance(self, otherpoint):
        xd = self.x - otherpoint.x;
        yd = self.y - otherpoint.y;
        return math.sqrt(xd**2 + yd**2)

    def equals(self, otherpoint):
        if self.x == otherpoint.x and self.y == otherpoint.y:
            return True
        else:
            return False

    def __str__(self):
        return '('+ str(self.x) +', ' + str(self.y) + ')'


# Creating Point objects
p1 = Point(4,6)
p2 = Point(6,8)

print('Point 1:', p1)
print('Point 2:', p2)

if p1.equals(p2):
    print('Points are equals')
else:
    print('Point are not equals')

d = p1.distance(p2)
print('Distance between points are',d)
```

Output
```
Point 1: (4, 6)
Point 2: (6, 8)
Point are not equals
Distance between points are 2.8284271247461903
```

Just like we did in the BankAccount class we initialized the class variables or attributes with `def __init__(self, x=0, y=0)`. The one new
feature here is that we are assigning default values for x and y with `x=0,y=0` if there are no input values received when a new point is created.

With the `distance` method we are create two local variables `xd` and `yd` to calculate the distance between two points. Note that like with the
properties of functions that variables defined inside a function are local and only known inside the function, whereas `self.x` and `self.y` is known
and can be used throughout the class or called outside it if instance of the class was created as an object.

Lastly, a common feature of class is to create this method: `def __str__(self)`. This just returns certain information about the class as shown with

```
print('Point 1:', p1)
print('Point 2:', p2)
```

Great, so a lot was covered but hopefully these examples helped explain these concepts. Let us do some more complex examples.

Reference: https://www.pyforschool.com/tutorial/class-example.html