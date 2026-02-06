#include <iostream>
using namespace std;
int main() {
	setlocale(LC_ALL, "RU");
	int num1, num2;
	char symbol;
	cout << "Введите первое число";
	cin >> num1;
	cout << "Введите оператор (+, -, *, /)";
	cin >> symbol;
	cout << "Введите второе число";
	cin >> num2;
	switch (symbol) {
	case '+':
		cout << num1 + num2 << endl;
		break;
	case '-':
		cout << num1 - num2 << endl;
		break;
	case '*':
		cout << num1 * num2 << endl;
		break;
	case '/':
		if (num2 != 0 & num1 != 0)
			cout << num1 / num2 << endl;
	else {
	cout << "На ноль не делиться гений" << endl;
		}
		break;
	default:
		cout << "такого оператора нет дружище" << endl;
	}
	return 0;
}
