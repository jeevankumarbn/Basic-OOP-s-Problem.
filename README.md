class Student:
    def __init__ (self, marks):
        self.marks = marks

    def average(self):
        sum = 0
        for num in self.marks:
            sum += num
        return sum / 3

s1 = Student([60, 75, 90])
print(s1.average())
