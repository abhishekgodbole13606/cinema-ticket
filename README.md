#include <stdio.h>

int main() {
    int age;
    float price;
    float base_price = 250;

    printf("Enter the age of the customer: ");
    scanf("%d", &age);

    if (age < 12)
        price = base_price * 0.50;
    else if (age >= 13 && age < 19)
        price = base_price * 0.80;
    else if (age >= 20 && age <= 60)
        price = base_price;
    else
        price = base_price * 0.60;

    printf("Ticket price for customer is: Rs %.2f\n", price);

    return 0;
}
