#include <iostream>
using namespace std;

int main() {
double num1, num2;
char operation;

```
cout << "=== Calculator ===" << endl;
cout << "Enter first number: ";
cin >> num1;

cout << "Enter operation (+  -  *  /): ";
cin >> operation;

cout << "Enter second number: ";
cin >> num2;

cout << "Result: ";

if (operation == '+') {
    cout << num1 + num2 << endl;
} 
else if (operation == '-') {
    cout << num1 - num2 << endl;
} 
else if (operation == '*') {
    cout << num1 * num2 << endl;
} 
else if (operation == '/') {
    if (num2 == 0) {
        cout << "Error! Cannot divide by zero." << endl;
    } else {
        cout << num1 / num2 << endl;
    }
} 
else {
    cout << "Invalid operation!" << endl;
}

return 0;
```

}