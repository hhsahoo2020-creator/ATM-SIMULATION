# ATM-SIMULATION
#include <stdio.h>
#include <stdlib.h>

int main() {
    int choice;
    double balance = 1000.0; // initial balance
    double amount;

    while (1) {
        printf("\n===== ATM Menu =====\n");
        printf("1. Check Balance\n");
        printf("2. Deposit\n");
        printf("3. Withdraw\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Your balance: $%.2f\n", balance);
                break;

            case 2:
                printf("Enter deposit amount: ");
                scanf("%lf", &amount);
                if (amount > 0) {
                    balance += amount;
                    printf("Deposited successfully! New balance: $%.2f\n", balance);
                } else {
                    printf("Invalid deposit amount.\n");
                }
                break;

            case 3:
                printf("Enter withdrawal amount: ");
                scanf("%lf", &amount);
                if (amount > 0 && amount <= balance) {
                    balance -= amount;
                    printf("Withdrawn successfully! New balance: $%.2f\n", balance);
                } else {
                    printf("Invalid withdrawal amount or insufficient funds.\n");
                }
                break;

            case 4:
                printf("Thank you for using the ATM. Goodbye!\n");
                exit(0);

            default:
                printf("Invalid choice. Please try again.\n");
        }
    }

    return 0;
}
