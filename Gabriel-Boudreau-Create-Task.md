# Requirements
# Planning
# Code
import random
words = ["constellation","recruit","arch","whisper", "cottage", "intellegence", "budge", "finish", "new", "village", "photocopy", "beg", "improvement", "sofa", "banana", "carrot", "ruby", "squirrel", "strawberry"]

def game():

  word = random.choice(words)

  won = False

  lost = False

  end = False

  guessedletters = []

  word_completion = []

  tries = 7

  print("Begin Hangman")

  while not end:

    print("")

    print("tries left:", tries)

    print("guessed letters:", guessedletters)

    word_completion_display = ""

    guess = input("Guess a letter:").lower()

    if guess in guessedletters:

      print("Already Guessed, try again:") 

    elif guess not in word:

      print("This letter is not in the word, try again")

      tries -= 1

      guessedletters.append(guess)

    elif guess in word:

      word_completion.append(guess)

      guessedletters.append(guess)

    for x in word:

      if x in word_completion:

        word_completion_display += x + ""

      else: 

        word_completion_display += "_" + ""  

    print(word_completion_display)

    if word_completion_display == word: 

      won = True

      end = True

    if tries <= 0:

      lost = True

      end = True

  if won == True:

    print("Good Job! You won")

  if lost == True:

      print("Sorry you lost. The word was " + word)

start = input("Press S to start: ")

if start == "S":

  game()

# Explanation
## Link to 1 minute video
