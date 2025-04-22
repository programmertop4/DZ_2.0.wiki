/*1.Розв’язати систему рівнянь (дробові коефіцієнти a і b вводяться з клавіатури)*/
//рішення
#include <iostream>
using namespace std;
int main() {
	float x;
	float a;
	cout << "Enter a number a: ";
	cin >> a;
	float b;
	cout << "Enter a number b: ";
	cin >> b;
	if (a > b) {
		x = b - 5 * a;
		cout << "x = " << x << endl;
	}

	else if (a == b) {
		x = (5 - b) / a;
		cout << "x = " << x << endl;
	}

	else if (a < b) {
		x = (a - 5) / b;
		cout << "x = " << x << endl;
	}
	return 0;

}

/*2.Визначити, чи паралельна пряма осі ординат або осі абсцис*/
//рішення

#include <iostream>
using namespace std;
int main() {
	float x1;
	cout << "Enter x1: ";
	cin >> x1;
	float x2;
	cout << "Enter x2: ";
	cin >> x2;
	float y1;
	cout << "Enter y1: ";
	cin >> y1;
	float y2;
	cout << "Enter y2: ";
	cin >> y2;
	if (x1 == x2) {
		cout << "A line parallel to the ordinate (Y) axis" << endl;
	}

	else if (y1 == y2) {
		cout << "A line parallel to the abscissa (X) axis" << endl;
	}

	else {
		cout << "The line is not parallel to any axis." << endl;
	}
	return 0;
}

/* 3Програма розрахунку знижок. Вводиться кількість товару та вартість за штуку. Визначити суму знижки:  
   - якщо загальна вартість 100 грн, знижка складає 3%  
   - якщо 200 грн – 5%  
   - якщо 300 грн і більше – 7%  
   Виконати розрахунок, використовуючи оператори if або switch.  */
//рішення


#include <iostream>
using namespace std;

int main() {
	int quantity_of_goods;
	cout << "Enter the quantity of goods: ";
	cin >> quantity_of_goods;

	float cost_per_piece;
	cout << "Enter the cost per piece: " << endl;
	cin >> cost_per_piece;

	float total_cost = quantity_of_goods * cost_per_piece;
	float discount_amount = 0;

	if (total_cost >= 300) {
		discount_amount = total_cost * 0.07;
		cout << "Discount is 7% (" << discount_amount << " грн)\n";
	}
	else if (total_cost >= 200) {
		discount_amount = total_cost * 0.05;
		cout << "Discount is 5% (" << discount_amount << " грн)\n";
	}
	else if (total_cost >= 100) {
		discount_amount = total_cost * 0.03;
		cout << "Discount is 3% (" << discount_amount << " грн)\n";
	}
	else {
		cout << "No discount.\n";
	}

	float final_price = total_cost - discount_amount;
	cout << "Total cost: " << total_cost << " грн\n";
	cout << "Final price after discount: " << final_price << " грн\n";

	return 0;
}

/*4.Перевірити, чи має введене дробове число десяткову частину, тобто чи рівна вона нулю.   */

//рішення

#include <iostream>
using namespace std;
int main() {
	float x;
	cout << "Enter x: ";
	cin >> x;
	float decimal = x - int(x);
	if (decimal == 0) {
		cout << "No decimal part";
	 }
	else {
		cout << "Decimal part: " << decimal << endl;
	}
	return 0;

}

/*5. Перевірити, чи має введене дробове число десяткову частину, тобто чи рівна вона нулю. */
//рішення

#include <iostream>
using namespace std;
int main() {
	int number;
	cout << "Enter the day of the week number: ";
	cin >> number;
	switch (number) {
	case 1:
		cout << "Monday" << endl;
		break;
	case 2:
		cout << "Tuesday" << endl;
		break;
	case 3:
		cout << "Wednesday" << endl;
		break;
	case 4:
		cout << "Thursday" << endl;
		break;
	case 5:
		cout << "Friday" << endl;
		break;
	case 6:
		cout << "Saturday" << endl;
		break;
	case 7:
		cout << "Sunday" << endl;
		break;
	default:
		cout << "Invalid number" << endl;
		break;
	}
	return 0;
}


/*6.Ввести координати точки (x, y) і визначити номер чверті, в якій 
знаходиться точка. Також передбачити випадок, коли точка лежить на осях 
або в початку координат.   */

//рішення


#include <iostream>
using namespace std;
int main() {
	float x;
	cout << "Enter x: ";
	cin >> x;
	float y;
	cout << "Enter y: ";
	cin >> y;
	if (x > 0 && y > 0) {
		cout << "This is the first quarter";
	}
	else if (x < 0 && y > 0) {
		cout << "This is the second quarter";
	}
	else if (x < 0 && y < 0) {
		cout << "This is the third quarter";
	}
	else if (x > 0 && y < 0) {
		cout << "This is the fourth quarter";
	}
	if (x == 0 && y == 0) {
		cout << "The point is at the origin.";
	}
	else if (x == 0) {
		cout << "The point lies on the Y-axis.";
	}
	else if (y == 0) {
		cout << "The point lies on the X-axis.";
	}
	else {
		cout << "Error";
	}

	return 0;
}

/*7. Написати програму для конвертації грошової суми з гривень у євро, долари або російські рублі.Використати if та switch.*/
//рішення

#include <iostream>
using namespace std;
int main() {
	float amount;
	cout << "Enter the amount in UAH: ";
	cin >> amount;
	int currency;
	cout << "Select the currency to convert to:\n";
	cout << "1. Euro "<< endl;
	cout << "2. Dollar" << endl;
	cout << "3. Russian Ruble" << endl;
	cin >> currency;
	switch (currency) {
	case 1:
		float euroRate = 47.0; 
		float result = amount / euroRate;
		cout << "Amount in Euro: " << result << " €" << endl;
		break;
	case 2:
		float dollarRate = 41.0;
		float resultDollar = amount / dollarRate;
		cout << "Amount in Dollar: " << resultDollar << " $" << endl;
		break;
	case 3:
		float rubleRate = 0.55;
		float resultRuble = amount / rubleRate;
		cout << "Amount in Russian Ruble: " << resultRuble << " ₽" << endl;
		break;
		
	default:
		cout << "Invalid currency selection." << endl;
		break;
	}
	return 0;
}

/*8. Ввести дату та час (кожен компонент вводиться окремо) і перевірити коректність введених значень.  */
//рішення

#include <iostream>
using namespace std;

int main() {
	int day, month, year, hour, minute, second;

	cout << "Enter day: ";
	cin >> day;

	cout << "Enter month: ";
	cin >> month;

	cout << "Enter year: ";
	cin >> year;

	cout << "Enter hour: ";
	cin >> hour;

	cout << "Enter minute: ";
	cin >> minute;

	cout << "Enter second: ";
	cin >> second;

	if (day >= 1 && day <= 31 &&
		month >= 1 && month <= 12 &&
		hour >= 0 && hour <= 23 &&
		minute >= 0 && minute <= 59 &&
		second >= 0 && second <= 59) {

		cout << "The date and time are valid!" << endl;
	}
	else {
		cout << "Invalid input." << endl;
	}
	return 0;
}

/*9. Ввести з клавіатури номер трамвайного (тролейбусного) квитка і визначити, чи є він щасливим.  */
// рішення

#include <iostream>
using namespace std;
int main() {
	int ticketNumber;
	cout << "Enter the ticket number: ";
	cin >> ticketNumber;
	int firstHalf = ticketNumber / 1000;
	int secondHalf = ticketNumber % 1000;
	int sumFirstHalf = (firstHalf / 100) + ((firstHalf / 10) % 10) + (firstHalf % 10);
	int sumSecondHalf = (secondHalf / 100) + ((secondHalf / 10) % 10) + (secondHalf % 10);
	if (sumFirstHalf == sumSecondHalf) {
		cout << "The ticket is lucky!" << endl;
	}
	else {
		cout << "The ticket is not lucky." << endl;
	}
	return 0;
}

/*10. Ввести вік людини і визначити, чи пора їй на пенсію.*/

//рішення

#include <iostream>
using namespace std;
int main() {
	int age;
	cout << "Enter your age: ";
	cin >> age;
	if (age >= 60) {
		cout << "It's time to retire." << endl;
	}
	else {
		cout << "You are not yet eligible for retirement." << endl;
	}
	return 0;
}

/*11. Ввести порядковий номер карти (від 0 до 35) і визначити її масть та гідність.  */

//рішення

#include <iostream>
using namespace std;
int main() {
	int cardNumber;
	cout << "Enter the card serial number (from 0 to 35): ";
	cin >> cardNumber;
	if (cardNumber < 0 || cardNumber > 35) {
		cout << "Invalid card number." << endl;
		return 1;
	}
	string suit;
	int suitIndex = cardNumber / 9;
	switch (suitIndex) {
	case 0:
		suit = "трефи";
		break;
	case 1:
		suit = "бубни";
		break;
	case 2:
		suit = "черви";
		break;
	case 3:
		suit = "піки";
		break;
	}
	string rank;
	int rankIndex = cardNumber % 9;
	switch (rankIndex) {
	case 0:
		rank = "6";
		break;
	case 1:
		rank = "7";
		break;
	case 2:
		rank = "8";
		break;
	case 3:
		rank = "9";
		break;
	case 4:
		rank = "10";
		break;
	case 5:
		rank = "валет";
		break;
	case 6:
		rank = "дама";
		break;
	case 7:
		rank = "король";
		break;
	case 8:
		rank = "туз";
		break;
	}

	cout << "Card: " << rank << " " << suit << endl;

	return 0;
}

/*12.Ввести час (години та хвилини) — програма виводить привітання, 
відповідне введеному часу (наприклад, ввели 15 годин 6 хвилин — 
виводиться привітання «Добрий день»).  */

//рішення

#include <iostream>
using namespace std;
int main() {
	int hours, minutes;
	cout << "Enter hours: ";
	cin >> hours;
	cout << "Enter minutes: ";
	cin >> minutes;
	if (hours < 0 || hours > 23 || minutes < 0 || minutes > 59) {
		cout << "Invalid time input." << endl;
		return 1;
	}
	if (hours >= 6 && hours < 12) {
		cout << "Good morning!" << endl;
	}
	else if (hours >= 12 && hours < 18) {
		cout << "Good afternoon!" << endl;
	}
	else if (hours >= 18 && hours < 22) {
		cout << "Good evening!" << endl;
	}
	else {
		cout << "Good night!" << endl;
	}
	return 0;
}

/*Програма розрахунку  ідеальної ваги за ростом. Ввести ріст і вагу, вивести повідомлення про 
те, скільки кг необхідно набрати або скинути (ідеальна вага = ріст - 
110).  */

//рішення

#include <iostream>
using namespace std;
int main() {
	float height;
	cout << "Enter your height in cm: ";
	cin >> height;
	float idealWeight = height - 110;
	float currentWeight;
	cout << "Enter your current weight in kg: ";
	cin >> currentWeight;
	float weightDifference = currentWeight - idealWeight;
	if (weightDifference > 0) {
		cout << "You need to lose " << weightDifference << " kg." << endl;
	}
	else if (weightDifference < 0) {
		cout << "You need to gain " << -weightDifference << " kg." << endl;
	}
	else {
		cout << "Your weight is ideal!" << endl;
	}
	return 0;
}
/*14. Ввести будь-яку дату (день, місяць, рік вводяться окремо) і вивести наступну за нею дату.   */

//рішення

#include <iostream>
using namespace std;

int main() {
	int day, month, year;
	cout << "Введіть день: ";
	cin >> day;
	cout << "Введіть місяць: ";
	cin >> month;
	cout << "Введіть рік: ";
	cin >> year;

	
	if (month == 2) { 
		if (day == 28) {
			day = 1;
			month = 3;
		}
		else {
			day = day + 1;
		}
	}
	else if (month == 4 || month == 6 || month == 9 || month == 11) { 
		if (day == 30) {
			day = 1;
			month = month + 1;
		}
		else {
			day = day + 1;
		}
	}
	else { 
		if (day == 31) {
			day = 1;
			if (month == 12) {
				month = 1;
				year = year + 1;
			}
			else {
				month = month + 1;
			}
		}
		else {
			day = day + 1;
		}
	}

	
	cout << "Наступна дата: " << day << "." << month << "." << year << endl;

	return 0;
}

/*15.Ввести п’ятизначне число. Перевірити, чи складається воно з цифр, які є
 простими числами, і повідомити результат перевірки.  */

 //рішення

#include <iostream>
using namespace std;

int main() {
	int number;
	cout << "Enter a five-digit number: ";
	cin >> number;

	if (number < 10000 || number > 99999) {
		cout << "Error! Enter a five-digit number." << endl;
		return 0;
	}

	int digit1 = number / 10000;      
	int digit2 = (number / 1000) - (digit1 * 10);  
	int digit3 = (number / 100) - (digit1 * 100) - (digit2 * 10); 
	int digit4 = (number / 10) - (digit1 * 1000) - (digit2 * 100) - (digit3 * 10);
	int digit5 = number - (digit1 * 10000) - (digit2 * 1000) - (digit3 * 100) - (digit4 * 10);  


	int allPrime = 1; 

	if (digit1 != 2 && digit1 != 3 && digit1 != 5 && digit1 != 7) {
		allPrime = 0;
	}
	if (digit2 != 2 && digit2 != 3 && digit2 != 5 && digit2 != 7) {
		allPrime = 0;
	}

	if (digit3 != 2 && digit3 != 3 && digit3 != 5 && digit3 != 7) {
		allPrime = 0;
	}

	if (digit4 != 2 && digit4 != 3 && digit4 != 5 && digit4 != 7) {
		allPrime = 0;
	}

	if (digit5 != 2 && digit5 != 3 && digit5 != 5 && digit5 != 7) {
		allPrime = 0;
	}

	if (allPrime == 1) {
		cout << "Digit" << number << " consists only of prime numbers (2, 3, 5, 7)." << endl;
	}
	else {
		cout << "Digit  " << number << " has numbers that are not prime." << endl;
	}
	return 0;
}

/*16.Ввести рік і перевірити, чи є він високосним. (Високосний рік обов’язково кратний 
4, а якщо рік закінчується на два нулі, то він також має бути кратним 
400. Наприклад, 8, 16, 800, 1600, 2000, 2008 — високосні роки, а 15, 
1700, 1800, 2007 — не високосні.)*/

//рішення

#include <iostream>
using namespace std;

int main() {
	int year;

	
	cout << "Введіть рік: ";
	cin >> year;
	
	int isLeapYear = 0; 
	int div100 = year / 100;
	if (div100 * 100 == year) {
	
		int div400 = year / 400;
		if (div400 * 400 == year) {
			isLeapYear = 1;
		}
	}
	else {
	
		int div4 = year / 4;
		if (div4 * 4 == year) {
			isLeapYear = 1;
		}
	}
	if (isLeapYear == 1) {
		cout << year << " - високосний рік" << endl;
	}
	else {
		cout << year << " - не високосний рік" << endl;
	}

	return 0;
}


