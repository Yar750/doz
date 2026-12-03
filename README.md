# doz


<img width="837" height="194" alt="image" src="https://github.com/user-attachments/assets/b0b04bbb-4ba1-42bf-9107-1a6fafe71061" />

## Реализация:

```cpp
#include <iostream>
#include <string>
#include <cmath>

using namespace std;

class Figure {
protected:
    string* name;
    bool* isCreated;

public:
    Figure(string n = "Фигура") {
        cout << "[Figure Constructor]" << endl;
        name = new string(n);
        isCreated = new bool(true);
    }

    Figure(const Figure&) = delete;
    Figure& operator=(const Figure&) = delete;

    virtual ~Figure() {
        cout << "[Figure Destructor]" << endl;
        delete name;
        delete isCreated;
    }

    void setName(string n) { *name = n; }
    string getName() { return *name; }

    bool getIsCreated() { return *isCreated; }

    virtual void info() {
        cout << "[Figure::info()] Фигура: " << *name << endl;
    }

    virtual double CalcArea() = 0;
};

class Circle : public Figure {
private:
    double* radius;

public:
    Circle(string n = "Круг", double r = 1.0) : Figure(n) {
        cout << "[Circle Constructor]" << endl;
        radius = new double(r);
    }

    Circle(const Circle&) = delete;
    Circle& operator=(const Circle&) = delete;

    ~Circle() override {
        cout << "[Circle Destructor]" << endl;
        delete radius;
    }

    void setRadius(double r) { *radius = r; }
    double getRadius() { return *radius; }

    void info() override {
        cout << "[Circle::info()] Круг: " << *name
            << ", радиус: " << *radius << endl;
    }

    double CalcArea() override {
        cout << "[Circle::CalcArea()] Вычисление площади круга" << endl;
        return 3.141592653589793 * (*radius) * (*radius);
    }
};

class Rectangle : public Figure {
private:
    double* width;
    double* height;

public:
    Rectangle(string n = "Прямоугольник", double w = 2.0, double h = 3.0) : Figure(n) {
        cout << "[Rectangle Constructor]" << endl;
        width = new double(w);
        height = new double(h);
    }

    Rectangle(const Rectangle&) = delete;
    Rectangle& operator=(const Rectangle&) = delete;

    ~Rectangle() override {
        cout << "[Rectangle Destructor]" << endl;
        delete width;
        delete height;
    }

    void setWidth(double w) { *width = w; }
    void setHeight(double h) { *height = h; }
    double getWidth() { return *width; }
    double getHeight() { return *height; }

    void info() override {
        cout << "[Rectangle::info()] Прямоугольник: " << *name
            << ", ширина: " << *width
            << ", высота: " << *height << endl;
    }

    double CalcArea() override {
        cout << "[Rectangle::CalcArea()] Вычисление площади прямоугольника" << endl;
        return (*width) * (*height);
    }
};

class Triangle : public Figure {
private:
    double* sideA;
    double* sideB;
    double* sideC;

public:
    Triangle(string n = "Треугольник", double a = 3.0, double b = 4.0, double c = 5.0) : Figure(n) {
        cout << "[Triangle Constructor]" << endl;
        sideA = new double(a);
        sideB = new double(b);
        sideC = new double(c);
    }

    Triangle(const Triangle&) = delete;
    Triangle& operator=(const Triangle&) = delete;

    ~Triangle() override {
        cout << "[Triangle Destructor]" << endl;
        delete sideA;
        delete sideB;
        delete sideC;
    }

    void setSideA(double a) { *sideA = a; }
    void setSideB(double b) { *sideB = b; }
    void setSideC(double c) { *sideC = c; }
    double getSideA() { return *sideA; }
    double getSideB() { return *sideB; }
    double getSideC() { return *sideC; }

    void info() override {
        cout << "[Triangle::info()] Треугольник: " << *name
            << ", стороны: " << *sideA << ", " << *sideB << ", " << *sideC << endl;
    }

    double CalcArea() override {
        cout << "[Triangle::CalcArea()] Вычисление площади треугольника" << endl;
        double p = (*sideA + *sideB + *sideC) / 2.0;
        return sqrt(p * (p - *sideA) * (p - *sideB) * (p - *sideC));
    }
};

int main() {
    setlocale(LC_ALL, "Russian");

    cout << "Выберите фигуру:" << endl;
    cout << "1 - Круг" << endl;
    cout << "2 - Прямоугольник" << endl;
    cout << "3 - Треугольник" << endl;
    cout << "Ваш выбор: ";

    int choice;
    cin >> choice;

    Figure* fig = nullptr;

    if (choice == 1) {
        double r;
        cout << "Введите радиус: ";
        cin >> r;
        fig = new Circle("Мой круг", r);
    }
    else if (choice == 2) {
        double w, h;
        cout << "Введите ширину: ";
        cin >> w;
        cout << "Введите высоту: ";
        cin >> h;
        fig = new Rectangle("Мой прямоугольник", w, h);
    }
    else if (choice == 3) {
        double a, b, c;
        cout << "Введите сторону A: ";
        cin >> a;
        cout << "Введите сторону B: ";
        cin >> b;
        cout << "Введите сторону C: ";
        cin >> c;
        fig = new Triangle("Мой треугольник", a, b, c);
    }
    else {
        cout << "Неверный выбор" << endl;
        return 1;
    }

    cout << endl;
    fig->info();
    cout << "Площадь: " << fig->CalcArea() << endl;

    delete fig;

    return 0;
}
```

<img width="579" height="435" alt="image" src="https://github.com/user-attachments/assets/746b18bd-f821-44a6-8a2d-5e0df38b19db" />
