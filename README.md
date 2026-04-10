## Guessing_Number-
It's my first time upload project on this platform. From the roadmap.sh!
```Python
import random
def main():
    number = random.randint(0, 100)
    chances = 0
    print("Welcome! Guess a number between 0 and 100.")
    print("Please select a difficulty.\n1.easy (15 chances) \
          \n2.medium (10 chances) \
          \n3.hard (5 chances)")
    while True:
        diff = input("Enter your choice:")
        try:
            diff == int(diff)
            break
        except ValueError:
            print("Doesn't match with number")
            continue
    diff = int(diff)
    if diff == 1:
        chances = 15
        print("You have chosen easy difficulty!, your chances are now 15!")
    elif diff == 2:
        chances = 10
        print("You have chosen medium difficulty!, your chances are now 10!")
    elif diff == 3:
        chances = 5
        print("You have chosen hard difficulty!, your chances are now 5!")
    else:
        print("Doesn't match with number.")
    while chances > 0:
        guess = int(input("Your guess: "))
        if guess == number:
            print("🎉 Correct! You win!")
            break
        elif guess < number:
            print("Too low!")
        else:
            print("Too high!")
        chances -= 1
        print(f"You have {chances} chances left.")'

    if chances == 0:
        print(f"You lost! The number was {number}.")

    restart = input("Do you want to play again? (y/n): ").strip().lower()
    if restart == "y":
        main()
    else:
        print("Exiting...")
main()
```
https://roadmap.sh/projects/number-guessing-game
