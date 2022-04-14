Welcome to the python-classes wiki!

So this is a continuation of the main python course found [here](https://github.com/kode2go/python/wiki) and should only be done
if you have completed that introductory course.

We will be covering classes through a few examples namely a bank account, rocket ship simulation (link), and blockchains (link).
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

# The Bank Account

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
to initialize variables for the unique bank account class and `self` refers to that unique bank account class. All classes should have this type 
of function or method def `__init__(self, variable_names)`.

So you can see that now we are giving unique values to the bank accounts we created and a record is recorded for each on separately as `objects`.
