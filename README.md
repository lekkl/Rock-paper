# Rock-paper

The Rock-Paper-Scissors Game

Overview In this project, you have to create a ROCK-PAPER-SCISSORS game in which a player plays either 'Rock', 'Paper' or 'Scissors' and a computer tries to beat the player based on the player's previous moves. This game is generally played between two people. The rules of this game are:

Rock beats scissors.

Scissors beat paper.

Paper beats rock.

Click on the link provided below to know how the game is played between two players in real life.

How to Play Rock-Paper-Scissors

For every move, either a human player gets 1 point or the computer gets 1 point. The game runs till either a human player or the computer reaches a score of 10 points.

Player Input Format

A player should play his/her move by entering the numbers 0, 1 and 2 where-

0 denotes ROCK.

1 denotes PAPER.

2 denotes SCISSORS.

The Algorithm In the algorithm, the computer should keep a count of player moves (i.e., the counts for 0, 1 and 2) in three separate variables - count_rock, count_paper and count_scissors. The algorithm should decide the computer's move based on the following possibilities:

If the value of the count_rock variable is greater than the values of the count_paper and count_scissors variables, then the computer's move should be ROCK.

If the value of the count_paper variable is greater than the values of thecount_rock and count_scissors variables, then the computer's move should be PAPER.

If the value of the count_scissors variable is greater than the values of the count_rock and count_paper variables, then the computer's move should be SCISSORS.

In all other cases, the computer should play ROCK, PAPER and SCISSORS randomly.

Gameplay In this game, you should maintain the scores for both - the player and the computer. The game should continue till either the player or the computer has reached a score of 10 points. At every move, the output should consist of the following:

The player move and the computer move.

The player score and the computer score.

Import The random Module & Create The Count Variables As a first step to create this game, import the random module.

Create the count_rock, count_paper and count_scissors variables and set their initial values equal to 0.

Create The update_counts() Function Now create a function and name it update_counts(). It should take user_input variable as input and update the count variables based on the following logic.

If the player plays ROCK (or user_input == 0), then increase the value of count_rock variable.

Else if the player plays PAPER (or user_input == 1), then increase the value of count_paper variable.

Else if the player plays SCISSORS (or user_input == 2), then increase the value of count_scissors variable.

The update_counts() function should not return anything. In other words, it should not contain the return statement. It should only perform the actions prescribed above. Make sure that you add the global keyword before the count_rock, count_paper and count_scissors variables before incrementing their values. Without it you will face an error while running the game.

[ ]

Create The predict() Function Next, you need to create a function called predict() which should return -

ROCK (or 0), if the value of the count_rock variable is greater than the values of the count_paper and count_scissors variables.

PAPER (or 1), if the value of the count_paper variable is greater than the values of the count_rock and count_scissors variables.

SCISSORS (or 2), if the value of the count_scissors variable is greater than the values of the count_rock and count_paper variables.

Use the and keyword to check two conditions simultaneously. For example, the code below should return True because 5 is less than 8 and 5 is less than 10.

Now, create the predict() function.

[ ]

Scores Now, create two variables player_score and comp_score to keep a track of the points secured by a player and a computer, respectively. Set their initial values equal to 0.

The update_scores() Function Create a function and name it update_scores(). It should take the user_input variable as input and update the scores of the computer and a player. For every player input, there are 3 possible responses from the computer. In total, there are 9 possible situations.

Player plays ROCK, computer plays ROCK, resulting in a tie.

Player plays ROCK, computer plays PAPER, the computer wins.

Player plays ROCK, computer plays SCISSORS, the player wins.

Player plays PAPER, computer plays PAPER, resulting in a tie.

Player plays PAPER, computer plays ROCK, the player wins.

Player plays PAPER, computer plays SCISSORS, the computer wins.

Player plays SCISSORS, computer plays SCISSORS, resulting in a tie.

Player plays SCISSORS, computer plays ROCK, the computer wins.

Player plays SCISSORS, computer plays PAPER, the player wins.

This function needs to cover all the 9 possible situations to update the scores. To correctly create this function, do the following tasks:

Write the global keyword before the player_score and comp_score variables.

Create a variable called pred and store the value returned by the predict() function.

Write an if statement to cover the first 3 possible situations. The code for this part has been provided to you already as a reference to enable you to write the remaining statements.

Write an elif statement to cover the next 3 possible situations.

Write the else statement to cover the remaining 3 possible situations.

For every possible situation you must print the following:

You played X, computer played Y.

Computer Score:

Your Score:

Here, X is either ROCK, PAPER or SCISSORS and Y is also either ROCK, PAPER or SCISSORS.

Note: The \n is called the newline character. It adds an empty newline at the beginning if placed it is before a string or at the end if it is place after a string. Refer to the code shown below.

[ ]

Placing \n before a string.
print("\nPlacing the newline character before the string.")

Placing the newline character before the string. As you can see, an empty new line is added before the string.

[ ]

Placing \n after a string.
print("Placing the newline character before the string.\n") Placing the newline character before the string.

As you can see, an empty new line is added after the string.

Now, create the update_scores() function.

Gameplay Now, it is time to run the game.

Create a list: ['0', '1', '2'] and store it in the variable called valid_entries, i.e, valid_entries = ['0', '1', '2'].

Create an infinite while loop. Inside the loop, create a variable called user_input to store the input taken by the player.

Use the input() function to take input from a player. Inside the input() function, write the Enter 0 for ROCK, 1 for PAPER and 2 for SCISSORS: statement to show it as a message to a player.

Write another while loop to check whether the input provided by a player exists in the valid_entries list or not.

If the input provided by a player does not exist in the valid_entries list, then print Invalid Input! message. In the next line, rewrite the user_input = input("Enter 0 for ROCK, 1 for PAPER and 2 for SCISSORS: ") statement.

Now, outside the inner while loop, convert the user_input value to an integer value using the int() function.

Call the update_scores() function with the user_input as an input to update the scores of the computer and the player.

Call the update_counts() function with the user_input as an input to update the counts of the inputs provided by the player.

Write an if statement to check if the score is 10 for any of the player. If the comp_score == 10, then print the Computer Won! message and break the loop. Else if the player_score == 10, then print the You won! message and break the loop.

After writing code for the gameplay, the game should run smoothly till either the computer or the human player has reached a score of 10 points.
