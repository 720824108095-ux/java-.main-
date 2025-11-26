//# java-.main-
import java.util.*;

class Student {

    private int id;
    private String name;
    private double marks;

    public Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        setMarks(marks);
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getMarks() {
        return marks;
    }

    public void setMarks(double marks) {
        if (marks < 0 || marks > 100) {
            throw new IllegalArgumentException("Marks must be between 0 and 100.");
        }
        this.marks = marks;
    }

    @Override
    public String toString() {
        return "Student {" +
                "ID = " + id +
                ", Name = '" + name + '\'' +
                ", Marks = " + marks +
                '}';
    }
}

class StudentService {

    public void printStudentDetails(Student student) {
        System.out.println("=== Student Details ===");
        System.out.println("ID: " + student.getId());
        System.out.println("Name: " + student.getName());
        System.out.println("Marks: " + student.getMarks());
    }

    public String getGrade(Student student) {
        double marks = student.getMarks();

        if (marks >= 90) return "A";
        if (marks >= 75) return "B";
        if (marks >= 60) return "C";
        if (marks >= 40) return "D";
        return "F";
    }
}

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();
        sc.nextLine(); // clear buffer

        System.out.print("Enter Student Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Student Marks: ");
        double marks = sc.nextDouble();

        Student student = new Student(id, name, marks);
        StudentService service = new StudentService();

        System.out.println("\n--- Output ---");
        service.printStudentDetails(student);
        System.out.println("Grade: " + service.getGrade(student));
    }
}
