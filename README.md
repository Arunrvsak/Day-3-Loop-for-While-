# Day 3 Loop (for & While)
salary examples
# Day 3 - Loops

# For loop
print("For Loop:")
for i in range(1, 6):
    print(f"Number: {i}")

# While loop
print("\nWhile Loop:")
count = 1
while count <= 5:
    print(f"Count: {count}")
    count += 1

# Real example - Salary hike
print("\nSalary Growth:")
salary = 25000
for year in range(1, 4):
    salary = salary + 5000
    print(f"Year {year}: Rs.{salary}")