import random

while True:
    number = (random.randint(1,100))
    guess = 0
    attempts = 0

    while guess != number:
        guess = int(input("Enter your Guess: "))
        attempts += 1

        if guess > number:
            print("Too High")
        elif guess < number:
            print("Too Low")
        else:
            print("Correct")
            print(f"You guessed it in {attempts} attempts")
    play_again = input("Do you want to play again? (yes/no): ")

    if play_again.lower() != "yes":
        print("Thank you for playing")
        break
