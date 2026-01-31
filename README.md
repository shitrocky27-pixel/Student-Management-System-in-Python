
import tkinter as tk
from tkinter import messagebox, simpledialog

class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade

    def __str__(self):
        return f"Name: {self.name}, Age: {self.age}, Grade: {self.grade}"

class StudentManagementSystem:
    def __init__(self):
        self.students = []

    def add_student(self, name, age, grade):
        try:
            age = int(age)
            student = Student(name, age, grade)
            self.students.append(student)
            return f"Student {name} added successfully."
        except ValueError:
            return "Invalid age. Please enter a number."

    def view_students(self):
        if not self.students:
            return "No students in the system."
        return "\n".join(str(student) for student in self.students)

    def search_student(self, name):
        found = [s for s in self.students if s.name.lower() == name.lower()]
        if found:
            return "\n".join(str(student) for student in found)
        else:
            return f"No student found with name {name}."

    def update_student(self, name, new_name, new_age, new_grade):
        for student in self.students:
            if student.name.lower() == name.lower():
                if new_name:
                    student.name = new_name
                if new_age:
                    try:
                        student.age = int(new_age)
                    except ValueError:
                        return "Invalid age. Please enter a number."
                if new_grade:
                    student.grade = new_grade
                return "Student updated successfully."
        return f"No student found with name {name}."

    def delete_student(self, name):
        for student in self.students:
            if student.name.lower() == name.lower():
                self.students.remove(student)
                return f"Student {name} deleted successfully."
        return f"No student found with name {name}."

class StudentManagementGUI:
    def __init__(self, root):
        self.sms = StudentManagementSystem()
        self.root = root
        self.root.title("Student Management System")
        self.root.geometry("500x400")

        # Buttons
        self.add_button = tk.Button(root, text="Add Student", command=self.add_student)
        self.add_button.pack(pady=5)

        self.view_button = tk.Button(root, text="View Students", command=self.view_students)
        self.view_button.pack(pady=5)

        self.search_button = tk.Button(root, text="Search Student", command=self.search_student)
        self.search_button.pack(pady=5)

        self.update_button = tk.Button(root, text="Update Student", command=self.update_student)
        self.update_button.pack(pady=5)

        self.delete_button = tk.Button(root, text="Delete Student", command=self.delete_student)
        self.delete_button.pack(pady=5)

        self.exit_button = tk.Button(root, text="Exit", command=root.quit)
        self.exit_button.pack(pady=5)

        # Text area for displaying results
        self.display_text = tk.Text(root, height=10, width=50)
        self.display_text.pack(pady=10)

    def add_student(self):
        name = simpledialog.askstring("Add Student", "Enter name:")
        if not name:
            return
        age = simpledialog.askstring("Add Student", "Enter age:")
        if not age:
            return
        grade = simpledialog.askstring("Add Student", "Enter grade:")
        if not grade:
            return
        message = self.sms.add_student(name, age, grade)
        messagebox.showinfo("Result", message)

    def view_students(self):
        result = self.sms.view_students()
        self.display_text.delete(1.0, tk.END)
        self.display_text.insert(tk.END, result)

    def search_student(self):
        name = simpledialog.askstring("Search Student", "Enter name to search:")
        if not name:
            return
        result = self.sms.search_student(name)
        self.display_text.delete(1.0, tk.END)
        self.display_text.insert(tk.END, result)

    def update_student(self):
        name = simpledialog.askstring("Update Student", "Enter name to update:")
        if not name:
            return
        new_name = simpledialog.askstring("Update Student", "Enter new name (or leave blank):")
        new_age = simpledialog.askstring("Update Student", "Enter new age (or leave blank):")
        new_grade = simpledialog.askstring("Update Student", "Enter new grade (or leave blank):")
        message = self.sms.update_student(name, new_name, new_age, new_grade)
        messagebox.showinfo("Result", message)

    def delete_student(self):
        name = simpledialog.askstring("Delete Student", "Enter name to delete:")
        if not name:
            return
        message = self.sms.delete_student(name)
        messagebox.showinfo("Result", message)

def main():
    root = tk.Tk()
    gui = StudentManagementGUI(root)
    root.mainloop()

if __name__ == "__main__":
    main()
