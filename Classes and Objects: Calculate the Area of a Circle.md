# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
~~~
# Program to find the area of a circle using a class

import math

class cse:
    def mech(self, r):
        return math.pi * r ** 2

r = float(input("Enter the radius of the circle: "))

obj = cse()
area = obj.mech(r)

print("Area of the circle:", area)
~~~
## Output
~~~
Enter the radius of the circle: 5
Area of the circle: 78.53981633974483

~~~

## Result
The program successfully calculates the area of a circle for the radius entered by the user, using the class cse and the method mech.

