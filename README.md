# AUG24
from functools import reduce


class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    @property
    def average(self):
        return sum(self.marks) / len(self.marks)

    def __str__(self):
        return f"{self.name} - Average: {self.average:.2f}"



square = lambda x: x * x

numbers = [10, 20, 30, 40, 50]

squares = list(map(square, numbers))


passed = list(filter(lambda x: x >= 40, numbers))

total = reduce(lambda x, y: x + y, numbers)

print("Numbers:", numbers)
print("Squares:", squares)
print("Passed:", passed)
print("Total:", total)

students = [
    Student("Rahul", [80, 90, 85]),
    Student("Anu", [60, 70, 75]),
    Student("Kiran", [95, 92, 98]),
    Student("Meena", [35, 45, 40])
]

def student_generator(students):

    for student in students:
        yield student


print("\n----- STUDENTS -----")

for student in student_generator(students):
    print(student)


top_students = list(
    filter(
        lambda student: student.average >= 80,
        students
    )
)

print("\n----- TOP STUDENTS -----")

for student in top_students:
    print(student)


students.sort(
    key=lambda student: student.average,
    reverse=True
)

print("\n----- RANKING -----")

for rank, student in enumerate(students, start=1):
    print(rank, student)
