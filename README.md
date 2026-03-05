#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
#include <string>

using namespace std;

/* ===================== GLOBAL ID SYSTEM ===================== */

int globalCounter = 1000;

void loadCounter() {
    ifstream f("counter.txt");
    if (f) f >> globalCounter;
}

void saveCounter() {
    ofstream f("counter.txt");
    f << globalCounter;
}

string generateID(string prefix) {
    globalCounter++;
    saveCounter();
    return prefix + to_string(globalCounter);
}

bool exists(string file) {
    ifstream f(file);
    return f.good();
}

/* ===================== SAMPLE DATA ===================== */

void loadSampleData() {
    if (!exists("doctors.txt")) {
        ofstream f("doctors.txt");
        f << "D1001|Dr.Smith|Cardiologist|doc123\n";
        f << "D1002|Dr.Adams|Dermatologist|doc123\n";
    }

    if (!exists("shops.txt")) {
        ofstream f("shops.txt");
        f << "S1001|CityMedical|shop123\n";
    }

    if (!exists("staff.txt")) {
        ofstream f("staff.txt");
        f << "N1001|NurseA|nurse123\n";
        f << "W1001|WardboyA|ward123\n";
    }

    if (!exists("admin.txt")) {
        ofstream f("admin.txt");
        f << "admin|admin123\n";
    }

    if (!exists("medicines.txt")) {
        ofstream f("medicines.txt");
        f << "M1001|Paracetamol|50\n";
        f << "M1002|Ibuprofen|80\n";
    }
}

/* ===================== LOGIN SYSTEM ===================== */

bool login(string file, string &idOut) {
    string id, pass;
    cout << "ID: ";
    cin >> id;
    cout << "Password: ";
    cin >> pass;

    ifstream f(file);
    string line;

    while (getline(f, line)) {
        stringstream ss(line);
        string fid, name, pw;
        getline(ss, fid, '|');
        getline(ss, name, '|');
        getline(ss, pw, '|');

        if (fid == id && pw == pass) {
            idOut = id;
            return true;
        }
    }
    cout << "Invalid Login\n";
    return false;
}

/* ===================== PATIENT ===================== */

void registerPatient() {
    string id = generateID("P");
    string name, contact, pass;

    cin.ignore();
    cout << "Name: ";
    getline(cin, name);
    cout << "Contact: ";
    getline(cin, contact);
    cout << "Password: ";
    getline(cin, pass);

    ofstream f("patients.txt", ios::app);
    f << id << "|" << name << "|" << contact << "|" << pass << "\n";
    cout << "Registered. ID: " << id << endl;
}

string patientLogin() {
    string id, pass;
    cout << "Patient ID: ";
    cin >> id;
    cout << "Password: ";
    cin >> pass;

    ifstream f("patients.txt");
    string line;

    while (getline(f, line)) {
        stringstream ss(line);
        string pid, name, contact, pw;
        getline(ss, pid, '|');
        getline(ss, name, '|');
        getline(ss, contact, '|');
        getline(ss, pw, '|');

        if (pid == id && pw == pass)
            return id;
    }
    cout << "Invalid Login\n";
    return "";
}

/* ===================== BILL SYSTEM ===================== */

void createBill(string pid, string service, int amount) {
    string id = generateID("B");
    ofstream f("bills.txt", ios::app);
    f << id << "|" << pid << "|" << service << "|" << amount << "|Unpaid\n";
}

void payBill(string pid) {
    ifstream f("bills.txt");
    ofstream temp("temp.txt");
    string line;

    while (getline(f, line)) {
        stringstream ss(line);
        string id, p, service, amount, status;
        getline(ss, id, '|');
        getline(ss, p, '|');
        getline(ss, service, '|');
        getline(ss, amount, '|');
        getline(ss, status, '|');

        if (p == pid)
            status = "Paid";

        temp << id << "|" << p << "|" << service << "|" << amount << "|" << status << "\n";
    }

    f.close();
    temp.close();
    remove("bills.txt");
    rename("temp.txt", "bills.txt");
}

/* ===================== SEARCH DOCTOR ===================== */

void searchDoctor() {
    string spec;
    cout << "Enter Specialization: ";
    cin >> spec;

    ifstream f("doctors.txt");
    string line;

    while (getline(f, line)) {
        if (line.find(spec) != string::npos)
            cout << line << endl;
    }
}

/* ===================== APPOINTMENT ===================== */

void bookAppointment(string pid) {
    string did, date;
    cout << "Doctor ID: ";
    cin >> did;
    cout << "Date: ";
    cin >> date;

    string id = generateID("A");
    ofstream f("appointments.txt", ios::app);
    f << id << "|" << pid << "|" << did << "|" << date << "|Booked\n";

    createBill(pid, "Consultation", 500);
}

void cancelAppointment(string pid) {
    ifstream f("appointments.txt");
    ofstream temp("temp.txt");
    string line;

    while (getline(f, line)) {
        if (line.find(pid) != string::npos)
            continue;
        temp << line << "\n";
    }

    f.close();
    temp.close();
    remove("appointments.txt");
    rename("temp.txt", "appointments.txt");
}

/* ===================== MEDICINE ORDER ===================== */

void orderMedicine(string pid) {
    string mid;
    cout << "Medicine ID: ";
    cin >> mid;

    string id = generateID("O");
    ofstream f("orders.txt", ios::app);
    f << id << "|" << pid << "|" << mid << "|Pending\n";

    createBill(pid, "Medicine", 300);
}

void processOrders() {
    ifstream f("orders.txt");
    ofstream temp("temp.txt");
    string line;

    while (getline(f, line)) {
        stringstream ss(line);
        string id, pid, mid, status;
        getline(ss, id, '|');
        getline(ss, pid, '|');
        getline(ss, mid, '|');
        getline(ss, status, '|');

        status = "Delivered";

        temp << id << "|" << pid << "|" << mid << "|" << status << "\n";
    }

    f.close();
    temp.close();
    remove("orders.txt");
    rename("temp.txt", "orders.txt");
}

/* ===================== TRANSPORT ===================== */

void bookTransport(string pid) {
    string date;
    cout << "Date: ";
    cin >> date;

    string id = generateID("T");
    ofstream f("transport.txt", ios::app);
    f << id << "|" << pid << "|" << date << "|Booked\n";

    createBill(pid, "Transport", 1000);
}

/* ===================== ADMIN DASHBOARD ===================== */

void adminDashboard() {
    cout << "\n--- Admin Analytics ---\n";
    cout << "Patients Registered: ";

    ifstream f("patients.txt");
    int count = 0;
    string line;
    while (getline(f, line)) count++;
    cout << count << endl;
}

/* ===================== PATIENT MENU ===================== */

void patientMenu(string pid) {
    int ch;
    do {
        cout << "\n1.Search Doctor\n2.Book Appointment\n3.Cancel Appointment\n4.Order Medicine\n5.Book Transport\n6.Pay Bills\n0.Logout\nChoice: ";
        cin >> ch;

        switch (ch) {
            case 1: searchDoctor(); break;
            case 2: bookAppointment(pid); break;
            case 3: cancelAppointment(pid); break;
            case 4: orderMedicine(pid); break;
            case 5: bookTransport(pid); break;
            case 6: payBill(pid); break;
        }
    } while (ch != 0);
}

/* ===================== MAIN ===================== */

int main() {
    loadCounter();
    loadSampleData();

    int choice;
    do {
        cout << "\n===== MediConnect++ ENTERPRISE =====\n";
        cout << "1.Patient Register\n2.Patient Login\n3.Doctor Login\n4.Shop Login\n5.Staff Login\n6.Admin Login\n0.Exit\nChoice: ";
        cin >> choice;

        string id;

        switch (choice) {
            case 1: registerPatient(); break;
            case 2: {
                string pid = patientLogin();
                if (!pid.empty()) patientMenu(pid);
                break;
            }
            case 3:
                if (login("doctors.txt", id)) cout << "Doctor Logged In\n";
                break;
            case 4:
                if (login("shops.txt", id)) {
                    cout << "Shop Logged In\n";
                    processOrders();
                }
                break;
            case 5:
                if (login("staff.txt", id)) cout << "Staff Logged In\n";
                break;
            case 6:
                if (login("admin.txt", id)) adminDashboard();
                break;
        }
    } while (choice != 0);

    return 0;
}
