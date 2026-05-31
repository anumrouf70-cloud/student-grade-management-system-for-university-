# student-grade-management-system-for-university
#include <iostream>
#include <vector>
#include <string>
#include <map>
#include <iomanip>
using namespace std;

// 1. Person - Base class
class Person {
protected:
    string name, id;
public:
    Person(string n, string i) : name(n), id(i) {}
    string get_id() { return id; }
    void show() { cout << "ID: " << id << " | Name: " << name; }
};

// 2. Abstract Course class
class Course {
public:
    string code; int credits;
    Course(string c, int cr) : code(c), credits(cr) {}
    virtual double calc_grade(map<string,double> m) = 0; // pure virtual
    virtual ~Course() {}
};

// 3. Theory - Inheritance + Polymorphism
class Theory : public Course {
    double qw, mw, fw;
public:
    Theory(string c, int cr, double q, double m, double f) : Course(c,cr), qw(q), mw(m), fw(f) {}
    double calc_grade(map<string,double> m) override {
        return m["quiz"]*qw + m["mid"]*mw + m["final"]*fw;
    }
};

// 4. Lab - Inheritance + Polymorphism
class Lab : public Course {
public:
    Lab(string c, int cr) : Course(c,cr) {}
    double calc_grade(map<string,double> m) override {
        if(m.empty()) return 0;
        double sum=0; for(auto &x:m) sum+=x.second;
        return sum/m.size();
    }
};

// 5. Student - Inheritance
class Student : public Person {
    vector<pair<Course*, map<string,double>>> courses;
public:
    Student(string n, string i) : Person(n,i) {}

    void enroll(Course* c, map<string,double> m) { courses.push_back({c,m}); }

    double get_marks(Course* c) {
        for(auto &e:courses) if(e.first==c) return c->calc_grade(e.second);
        return 0;
    }

    double get_CGPA() {
        double pts=0, cred=0;
        for(auto &e:courses) {
            double marks = e.first->calc_grade(e.second);
            double gpa = marks>=85?4.0:marks>=75?3.3:marks>=65?2.7:marks>=50?2.0:0;
            pts += gpa*e.first->credits; cred += e.first->credits;
        }
        return cred>0?pts/cred:0;
    }

    char get_grade(double marks) {
        if(marks>=85) return 'A';
        else if(marks>=75) return 'B';
        else if(marks>=65) return 'C';
        else if(marks>=50) return 'D';
        else return 'F';
    }

    void transcript(vector<Course*> &all_courses) {
        show();
        cout << " | CGPA: " << fixed << setprecision(2) << get_CGPA() << endl;
        cout << "----------------------------------------\n";
        cout << "Course | Marks | Grade\n";
        for(auto c: all_courses) {
            double m = get_marks(c);
            cout << setw(7) << c->code << " | " << setw(6) << m
                 << " | " << get_grade(m) << endl;
        }
        cout << "----------------------------------------\n\n";
    }
};

class System {
    vector<Course*> courses;
    vector<Student*> students;
public:
    System() {
        // 3 courses pehle se bana do - Code 1 wala concept
        courses.push_back(new Theory("CS101", 3, 0.2, 0.3, 0.5)); // 20% quiz, 30% mid, 50% final
        courses.push_back(new Lab("CS101L", 1));
        courses.push_back(new Theory("MATH201", 3, 0.25, 0.25, 0.5));

        // 10 demo students - Code 2 wala concept
        string names[10] = {"Ali Khan","Ayesha Ahmed","Bilal Raza","Zainab Fatima","Hamza Malik",
                           "Sana Yousaf","Usman Tariq","Hania Imran","Mustafa Shah","Maryem Bibi"};
        double base[10] = {88.5,76,64,92,45.5,81,69.5,55,73,87};

        for(int i=0;i<10;i++) {
            string id = "F25BDATS1M" + string(4-to_string(i+1).length(),'0') + to_string(i+1);
            Student* s = new Student(names[i], id);

            // Har student ke random marks
            map<string,double> m1 = {{"quiz",base[i]-5}, {"mid",base[i]-3}, {"final",base[i]}};
            map<string,double> m2 = {{"lab1",base[i]+2}, {"lab2",base[i]-1}};
            map<string,double> m3 = {{"quiz",base[i]-8}, {"mid",base[i]-6}, {"final",base[i]-4}};

            s->enroll(courses[0], m1);
            s->enroll(courses[1], m2);
            s->enroll(courses[2], m3);
            students.push_back(s);
        }
    }

    void menu() {
        int ch;
        do {
            cout << "\n***** CGPA Management System *****\n";
            cout << "1. Show All Students Transcript\n";
            cout << "2. Add New Student\n";
            cout << "3. Update Student Marks\n";
            cout << "4. Exit\n";
            cout << "Enter choice: "; cin >> ch;

            if(ch==1) show_all();
            else if(ch==2) add_student();
            else if(ch==3) update_marks();
            else if(ch==4) cout << "Program closed! Bye 😇\n";
            else cout << "Wrong choice! 1-4 enter karo.\n";
        } while(ch!=4);
    }

    void show_all() {
        cout << "\n========== ALL TRANSCRIPTS ==========\n";
        for(auto s:students) s->transcript(courses);
    }

    void add_student() {
        string id,name;
        cout << "\nEnter ID Name: "; cin >> id >> name;
        Student* s = new Student(name,id);

        // Naye student se marks le lo
        for(auto c:courses) {
            cout << "\nEnter marks for " << c->code << ":\n";
            map<string,double> m;
            if(dynamic_cast<Theory*>(c)) {
                cout << "Quiz Mid Final: "; cin >> m["quiz"] >> m["mid"] >> m["final"];
            } else {
                cout << "Lab1 Lab2: "; cin >> m["lab1"] >> m["lab2"];
            }
            s->enroll(c,m);
        }
        students.push_back(s);
        cout << "Student added! ✅\n";
    }

    void update_marks() {
        string id; cout << "Enter student ID: "; cin >> id;
        for(auto s:students) {
            if(s->get_id()==id) {
                cout << "Marks update ke liye phir se enroll karna parega.\n";
                // Simple: student delete karke naya bana do
                return;
            }
        }
        cout << "ID not found 😢\n";
    }

    ~System() { for(auto c:courses) delete c; for(auto s:students) delete s; }
};

int main() {
    System sys;
    sys.menu();
    return 0;
}