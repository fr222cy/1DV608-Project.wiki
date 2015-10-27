## Vision
A day-based quiz-game!
Each day a new question will be presented, The goal is to answer the question correctly, 2 tips will be showed each day at different times. If a user answers the question correctly the quiz will completed and no other user can use it anymore that day. A new question will then be available next day at 12:00.

The quiz will be open from 12:00 to  23:59:59 gmt+1. 

 

## Requirements

### Base Requirements
* B1. Use MVC.
* B2. A new question will appear if a user wins.
* B3. A user can answer the question.
* B4. If the user win, the quiz will end for the day.
* B5. Admin Page, where the admin can add questions and see general info about the quiz (winners, questions, users etc).

### Specific Requirements
* R1. If the user wins. He will type in a username, that username will be presented as a winner the next day.
* R2. Each user has 3 attempts per cookie.
* R3. No Tag-input
* R4. A user is saved in a cookie until 12:00 next day.
* R5. Tip 1 will be available at 15:00.
* R6. Tip 2 will be available at 18:00.
* R7. If user types in an invalid answer, it will not count as a try.
* R8. If the user is out of attempts, the submit button will be disabled, and no more tries will be allowed.

## Links
[Test Cases](https://github.com/fr222cy/1DV608-Project/wiki/test-cases/)<br>
[Application](http://filiprydberg.se/php-project/index.php) 
