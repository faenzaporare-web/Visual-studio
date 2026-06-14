# Visual-studio
hi everyone if your new to visual studio this will help u get to know what it is
# Variables and strings
first_name = "Faenza"
food = "fried rice"
email = "Faenzaparore@gmail.com"

# Integers
age = 16
quantity = 3
num_of_students = 30

# Floats
price = 10.99
gpa = 3.2
distance = 5.5

# Booleans
is_student = False
for_sale = False

# Print strings
print(f"Hello {first_name}")
print(f"You like {food}")
print(f"Your email is {email}")

# Print integers
print(f"You are {age} years old")
print(f"You bought {quantity} items")
print(f"There are {num_of_students} students")

# Print floats
print(f"The price is ${price}")
print(f"Your GPA is {gpa}")
print(f"The distance is {distance} km")

# Boolean examples
if is_student:
    print("You are a student.")
else:
    print("You are not a student.")

if for_sale:
    print("This item is for sale.")
else:
    print("This item is not for sale.")

# Age check
if age >= 16:
    print("You are old enough to drive in some countries.")
else:
    print("You are not old enough to drive.")

# Combined condition
if is_student and age >= 16:
    print("You are a 16+ year old student.")
elif is_student:
    print("You are a student under 16.")
else:
    print("You are not a student.")

# Plant information
plant_name = "Monstera"
watering_days = 7

print(f"My plant is a {plant_name} and I water it every {watering_days} days.")
