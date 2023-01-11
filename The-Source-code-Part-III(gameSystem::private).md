In this page, we are going to talk about the functions in *private*, and we might spilt this whole thing into many chapters.

So, here we go  !(>_<)!
# Chapter I(rule printing)
It's a easy function, using `puts()`s to print all of the rules.
```cpp
void PrintRules() {
    puts("                              MASTERMIND");
    puts("The rules of this game is:\n  1. The computer will randomly create a number.");
    puts("And every number in this number is different.");
    puts("  2. You will guess the number in each round, and the computer will give you two hints.");
    puts("The first number output is the number of numbers and positions guessed correctly");
    puts(", and the second number output is the number of numbers guessed correctly only.GoodLuck!");
}
```
# Chapter II(Input functions)
There are three input functions (functions which receive inputs) in total.
## Function I: GetDigit()
This function receives the digits of the number which will be generated later by a random number generator function.
```cpp
void GetDigit() {
    printf("Please enter the digit of the number that you want to challange in this round of 'MASTERMIND'(3 to 7):");
    while (1) {
        cin >> digit;
        if (digit <= 7 && digit >= 3) break;
        else puts("\nWrong input, please enter again"); // check the range of the input
    }
    printf("\n");
}
```
## Function II: getInput()
This function receives the player's guessing number and use the `checkInput()` function to check it.
```cpp
void getInput() {
    while (1) {
        cin >> guess;
        if (checkInput()) break;
        else printf("Wrong input, please enter again:");
    }
}
```
## Function III: checkInput()
This function checks the legality of the input and returns a boolean.
```cpp
bool checkInput() {
    string comp = "";
    for (int i = 0; i < guess.size(); ++i) {
        if (count(comp.begin(), comp.end(), guess[i]) > 0) return false;
        else comp += guess[i];
    }
    return guess.size() == digit;
    return true;
}
```
# Chapter III(game-processing function(s))