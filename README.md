// Vedika Patel - 240390107035

interface Exam {
    boolean isPassed(int mark);
}

interface Classify {
    String getDivision(double average);
}

class StudentResult implements Exam, Classify {

    public boolean isPassed(int mark) {
        return mark >= 40;
    }

    public String getDivision(double average) {
        if (average >= 60) {
            return "First Division";
        } else if (average >= 50) {
            return "Second Division";
        } else if (average >= 40) {
            return "Third Division";
        } else {
            return "Fail";
        }
    }
}

public class StudentResultDemo {
    public static void main(String[] args) {

        StudentResult s = new StudentResult();

        int mark = 55;
        double average = 62.5;

        if (s.isPassed(mark)) {
            System.out.println("Student Passed");
        } else {
            System.out.println("Student Failed");
        }

        System.out.println("Division: " + s.getDivision(average));
    }

