[Scrum issue here](https://github.com/TheRadRabbidRabbit/Team-Lovelace/issues/64)

### Requirements:
* Take input from user, device, online data stream, or file
* Use at least one list/collection to manage data and program complexity
* At least one procedure with name, return type, and parameters
* Algorithm in procedure using selection, sequencing, and iteration
* Calls to procedure
* Instructions for output based on input and program functionality

### Idea: Hangman game. 
* User plays by entering letters and/or guessing the word (input)
* Word is randomly selected at start of program from list/dictionary that can be cleared/updated (custom word bank)
* Hangman procedure uses while loop with parameters win=false, also has counter for incorrect letter guesses
* Text output provides player with updates on wrong guesses, tries left, and what letters they have guessed

### Submission:
* ONE program file (Python or JS)
* One-minute runtime video with NO talking, only captions
* Short-answer questions, where you explain which parts of code meet requirements

***
### Allie's work
[Video demo](https://youtu.be/yKi6ucISImA)
[Alternate answer document](https://docs.google.com/document/d/1O2SFuxhPD1LO9QpGeQGzehhuvchrMXoD9n9z7bcuFhE/edit?usp=sharing)
1. The purpose of this program is to simulate a game of hangman, where a word is randomly selected from a predefined list of words and the user is given several tries to guess the word by guessing individual letters. The runtime video shows two games with different words, one winning game and one losing game. The inputs demonstrated are the user entering 1 to start playing and their letter guesses. The outputs demonstrated are the user’s updated guess strings, the hints, and the game result. 

2.  ```word_list = ["slippery","marriage","system","overeat","requirement","ballot","democratic","producer","victory","therapist","layer","action","blue","parade","inch","dough","curve","potato","tomato","request","dream","apparatus","outer","carrot","hangman","stick","wheel","car","galaxy","chest","best","number","space","cry","shock","lightning","veteran","man","woman","presidential","goat", "horse", "soccer", "football", "person", "people", "someone", "boot", "shoes", "diet", "stop", "name", "mute", "unmute", "piano", "guitar", "cat", "dog", "bread", "chocolate", "cake", "loyalty", "punish", "throne", "fight", "student", "garfield", "movie", "million", "blubber", "minion", "lamb", "goofy", "funny","science", "weather", "fridge", "punish", "creed", "virus", "pandemic", "medic", "assault", "helper", "sniper", "explosion", "attract", "exclusive", "search", "available"]

word = random.choice(word_list)
```
The name of list is word_list. The words in the list represent the words that could be chosen for each round of the game. The program would be difficult to write without the list, because it would be almost impossible to manage the range of possible words without storing them in one list

3.  ```def hangman():
  word = random.choice(word_list)
  c_l = []
  w_l = []
  win = False

  def add_to_hangman():
    misses = len(w_l)

  while win == False and len(w_l) != 7:
    display = ""

    guess = input("Guess a letter: ")
    if guess in word:
      c_l.append(guess)
    else:
      w_l.append(guess)
      add_to_hangman()

    display = ""

    if len(w_l) == 5 and len(c_l) < 4:
      print("Hint: " + random.choice(word))

    for letter in word:
        if letter in c_l:
            display += letter + " "
        else:
            display += "_" + " "
            win = False

    if len(c_l) == len(word):
      win = True

    print(display)

  if win == True:
      print("You WIN!")
  else:
    print("You LOSE :(")

if start == "1":
  hangman()
```
The hangman procedure contributes to the functionality of the code by ensuring that the developers and anyone else who may modify the code can see all of the functions in the proper sequence. 
The procedure constitutes the basic function of a hangman game by randomly choosing a word from the list and setting it as the unknown word, and creating two empty lists for right and wrong guesses. After each input the word is checked and if the letter appears in the string, it is added to the word display. When the number of wrong guesses exceeds 7 the player loses and the program terminates. Furthermore, there is also a hint system that gives the player a random letter in the word if they have 5 wrong guesses and less than 4 correct guesses.

4. The two calls in this case are different starting guesses when the word is “pandemic”. The first input is “a”. The program will check to see if it is a letter found in the word (which is it), so the program will add “a” to the empty list c_l as a correct guess, and display “_a______”. It will then prompt the user to enter another guess.
The second input is “q”, which is not in the word. The program will check and see that it isn’t, so it will add “q” to the empty list w_l as a wrong guess and display “________”, then prompt the user to enter another guess.

***
### Tianbin's work
[One minute video for hangman game](https://drive.google.com/file/d/1s9p4CYy8hmPx3tnzFOQbCdaWFc8mVfQf/view)

3a. 
The purpose of the program, the hangman game, is to practice our coding skills with cs knowledge we had learned already. And also learned how to collaborate with others to do teamwork. The functionality of the program in the video is to produce two different results of the game. One is to produce the result of winning if you guess all the letters in the word correctly. And one is to produce the result of losing if you guess more than 7 wrong letters. The input of the program is what letters you guess and type it on the board. And the output of the program is the two results, win or lose, based on your input.

3b.  i. The first program code segment must show how data have been stored in the list.
```
word_list = ["slippery","marriage","system","overeat","requirement","ballot","democratic","producer","victory","therapist","layer","action","blue","parade",
"inch","dough","curve","potato","tomato","request","dream","apparatus","outer","carrot","hangman","stick","wheel","car","galaxy","chest","best",
"number","space","cry","shock","lightning","veteran","man","woman","presidential","goat", "horse", "soccer", "football", "person", "people", 
"someone", "boot", "shoes", "diet", "stop", "name", "mute", "unmute", "piano", "guitar", "cat", "dog", "bread", "chocolate", "cake", "loyalty", "punish", "throne", "fight", "student", "garfield", "movie", "million", "blubber", "minion", "lamb", "goofy", "funny","science", "weather", 
"fridge", "punish", "creed", "virus", "pandemic", "medic", "assault", "helper", "sniper", "explosion", "attract", "exclusive", "search", "available"]
```

ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose.
```
word = random.choice(word_list)
```

iii. Identifies the name of the list being used in this response
* The name of the list being used in this response is "word_list"

iv. Describes what the data contained in the list represent in your program
* It represents the dictionary of the word that the game is being used. Every time the game start, it will pick one of the words in "word_list" and the player should guess the letters on chosen word correctly to win.
     
v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list 
* The list helped us to manage the hundreds of words that were being used. Without the list, the code will be more complex because we need to type the whole word list into our code. 

3c. 
```
def hangman():
  word = random.choice(word_list)
  c_l = []
  w_l = []

  win = False

  def add_to_hangman():
    misses = len(w_l)

  while win == False and len(w_l) != 7:

    display = ""

    guess = input("Guess a letter: ")
    if guess in word:
      c_l.append(guess)
    else:
      w_l.append(guess)
      add_to_hangman()

    display = ""

    if len(w_l) == 5 and len(c_l) < 3:
      print("Hint: " + random.choice(word))

    for letter in word:
        if letter in c_l:
            display += letter + " "
        else:
            display += "_" + " "
            win = False

    if len(c_l) == len(word):
      win = True


    print(display)

  
    

  if win == True:
      print("You WIN!")

  else:
    print("You LOSE :( The answer was: " + word)

start = input("Welcome to the Hangman Game! Press 1 to start playing or press any other key to exit: ")
if start == "1":
  hangman()
if start != "1":
  print("Bye!")
```

iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program
* The identified procedure includes almost all the work we had done in this program. It used the word_list we made and formed the main function the program did. Like the code that decides the player win or loses. Like the hint appear when you had five wrong answers and three less correct answers.
   
iv. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.
* First It gives a produce name "hangman", then it picks a random word in "word_list", and makes two blank lists for correct letters you guess"c_l" and wrong letters you guess"w_l". Each time the letters you guess will send into the lists. And if you guess five more wrong letters and three less correct letters, it will give you a hint about a random letter in the word. Each time you guess the correct letters it will replace "_" with "correct letter". And each time you guess the wrong letters it will remain "_". If you guess more than seven wrong letters then you lose.


3d. i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.
       First call:

       Second call:

    ii. Describes what condition(s) is being tested by each call to the procedure 
        Condition(s) tested by the first call:

        Condition(s) tested by the second call:

    iii. Identifies the result of each call
         Result of the first call:

         Result of the second call:

