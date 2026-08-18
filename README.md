import random
import os
import time


# Clear the terminal screen
def clear_screen():
    os.system("cls" if os.name == "nt" else "clear")


# Display the game title
def show_title():
    print("=" * 55)
    print("          NUMBER GUESSING CHALLENGE ")
    print("=" * 55)
    print("        Can you find the hidden number?")
    print("=" * 55)


# Choose difficulty level
def choose_difficulty():

    print("\nSELECT DIFFICULTY")
    print("-" * 55)
    print("1.  Easy   → Number between 1 and 50")
    print("2.  Medium → Number between 1 and 100")
    print("3.  Hard   → Number between 1 and 500")
    print("-" * 55)

    while True:
        choice = input("Enter your choice (1/2/3): ")

        if choice == "1":
            return 50

        elif choice == "2":
            return 100

        elif choice == "3":
            return 500

        else:
            print("❌ Invalid choice! Please enter 1, 2 or 3.")


# Main game function
def play_game():

    clear_screen()
    show_title()

    # Select difficulty
    maximum = choose_difficulty()

    # Generate random number
    secret_number = random.randint(1, maximum)

    attempts = 0

    print("\n" + "=" * 55)
    print(f" I have selected a number between 1 and {maximum}.")
    print(" Try to find it using the hints!")
    print("=" * 55)

    while True:

        # Get user's guess
        try:
            guess = int(input("\nEnter your guess: "))

        except ValueError:
            print(" Please enter a valid number.")
            continue

        # Check range
        if guess < 1 or guess > maximum:
            print(f" Enter a number between 1 and {maximum}.")
            continue

        attempts += 1

        # Correct answer
        if guess == secret_number:

            print("\n" + "=" * 55)
            print(" CONGRATULATIONS!  ")
            print("=" * 55)
            print(f"✅ Correct Number : {secret_number}")
            print(f" Total Attempts : {attempts}")

            # Calculate score
            if attempts == 1:
                score = 100
            elif attempts <= 3:
                score = 80
            elif attempts <= 5:
                score = 60
            else:
                score = 40

            print(f" Your Score      : {score}/100")

            if score == 100:
                print(" PERFECT! First attempt!")
            elif score >= 80:
                print(" Excellent guessing!")
            elif score >= 60:
                print(" Good job!")
            else:
                print(" You got it! Keep practicing!")

            print("=" * 55)

            break

        # Guess is too high
        elif guess > secret_number:

            print(" TOO HIGH!")
            print(" Hint: Try a smaller number.")

        # Guess is too low
        else:

            print(" TOO LOW!")
            print(" Hint: Try a larger number.")

        # Show attempt information
        print(f" Attempts so far: {attempts}")


# Start the game
while True:

    play_game()

    print("\n Would you like to play again?")
    choice = input("Enter Y for Yes or N for No: ").lower()

    if choice != "y":
        print("\n" + "=" * 55)
        print(" Thanks for playing!")
        print(" See you next time!")
        print("=" * 55)
        break# number-guessing-game
