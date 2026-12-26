# Quiz-Application
A menu-driven Quiz Application developed using C programming with arrays, strings and file handling.
1. Abstract
This mini project is a menu-driven Quiz Application developed using the C programming language. It displays
multiple-choice questions, accepts answers from the user, checks the answers and calculates the final score.
The application stores the participant's name and score in a text file so that the result history can be viewed
later. Arrays are used to store questions, options and correct answers, while strings are used to handle question
text and the participant's name. Loops and decision-making statements control the quiz, and file handling
functions are used to save and retrieve results. The project demonstrates the use of arrays, strings, loops,
conditional statements, functions and file operations.
2. Introduction
A quiz is a useful way to test a person's knowledge of a particular subject. When quizzes are evaluated
manually, checking every answer and calculating the total marks can take time and may lead to errors. A
computer-based quiz application can make this process easier by displaying questions, accepting answers and
calculating the score automatically. This project develops a simple quiz application in C with a menu that allows
a participant to start a quiz, view previously saved results or exit the program.
2.1 Problem Statement
Manual quiz evaluation takes time and may lead to errors while checking answers and calculating marks. A
simple computer-based application is therefore needed to present questions, evaluate answers automatically,
display the score and maintain a record of previous results.
2.2 Objectives
The main objective of this project is to develop a simple and user-friendly quiz application using C. The
application is designed to display multiple-choice questions with four options and accept and validate the user's
answer for each question. It calculates and displays the score automatically, saves the participant's name and
score in a text file, and allows users to view previously saved quiz results. The project also provides practical
experience in using arrays, strings, loops, functions and file handling in the C programming language.
2.3 Scope and Limitations
The application contains a fixed set of five multiple-choice questions in the source code. Each correct answer
carries one mark and there is no negative marking. The result history is stored in a text file named
quiz_results.txt in the same folder as the program. The current version supports one participant per quiz
attempt. Question editing, user login, timer-based quizzes and multiple subject categories are not included in the
present version and may be added in future versions.
3. System Requirements
The program can run on any computer capable of running a C compiler and requires 2 GB RAM or above. It
supports Windows, Linux or macOS operating systems. GCC, MinGW or any standard C compiler can be used
to compile the program. The source code can be written and edited using Code::Blocks, Visual Studio Code,
Dev-C++ or any text editor. Only a few megabytes of free storage space are required for the program and its
result file.
4. Syllabus Concepts Used
Arrays are used to store the quiz questions, the four options for each question and the correct answers. This
concept belongs to Module 1. Strings or character arrays are used to store the participant's name and display
the question text, and they are also covered in Module 1. Loops are used to repeat the menu and display all the
quiz questions, while decision-making statements are used to check answers and handle menu choices. These Quiz Application Mini Project Report Page 3
concepts are also part of Module 1. Functions are used to separate the quiz, result display and history
operations, which relates to Module 2. File handling is used to write and read quiz results through the functions
fopen(), fprintf(), fscanf() and fclose(), and this is also part of Module 2.
5. System Design
The system is designed as a menu-driven application. The main function displays the menu and calls the
selected operation. When the participant chooses to start the quiz, the program reads the participant's name,
displays each question with four options, checks the selected answer and calculates the score. After all
questions are completed, the program displays the final score and saves the result. The View Results option
reads the saved records from the result file, while the Exit option terminates the program.
5.1 Data Structures
The character array questions[5] stores the five quiz questions. The three-dimensional character array
options[5][4][80] stores four options for each of the five questions, with space for each option's text. The integer
array answers[5] stores the correct option number for each question. The character array name[50] stores the
participant's name. The integer variables score, choice and i are used to store the score, the selected menu or
answer choice, and the loop counter. A file pointer named fp is used to access the result text file.
5.2 Functions
The main() function displays the menu and calls the operation selected by the user. The startQuiz() function
reads the participant's name, displays the questions, checks the answers and calculates the score. The
saveResult() function appends the participant's name and score to the file named quiz_results.txt. The
viewResults() function reads the previously saved quiz results from the file and displays them to the user.
5.3 Scoring Rule
Each correct answer is awarded one mark, while each wrong answer receives zero marks. There is no negative
marking, and the maximum score is five marks. A score of 5 out of 5 is classified as Excellent, 4 out of 5 is
classified as Very good, and 3 out of 5 is classified as Good. A score between 0 and 2 is described as Keep
practising.
5.4 Algorithm
The program starts by displaying the main menu containing the options Start Quiz, View Results and Exit. It then
reads the user's menu choice. If the user selects Start Quiz, the program reads the participant's name and
initializes the score to zero. It displays each question and its four options using a loop, reads the selected option
and compares it with the correct answer. Whenever the answer is correct, the score is increased by one. After
all five questions have been displayed, the program shows the final score and saves the participant's name and
score in the result file. If the user selects View Results, the program opens the result file and displays the saved
records. If the user selects Exit, the program terminates. For any invalid menu choice, an invalid-choice
message is displayed. The process then stops.
5.5 Flowchart
The flowchart begins with the Start symbol and proceeds to display the main menu. The user's choice is read
and checked. If the choice is Start Quiz, the participant's name is accepted, the score is initialized and the five
questions are displayed one by one. Each answer is checked, and the score is updated when the answer is
correct. After the final question, the score is displayed and saved in the result file. If the user chooses View
Results, the program opens the result file and displays the available records. If the user chooses Exit, the
program ends. An invalid choice produces an error message and returns the user to the menu.
Figure 1: Flowchart of the Quiz Application. Quiz Application Mini Project Report Page 4
6. Implementation
The Quiz Application is implemented in the C programming language. The program uses arrays to store
questions and options, functions to divide the work into separate operations, loops to display the questions
repeatedly and conditional statements to check the answers. File handling is included so that the participant's
result can be stored and viewed later.
6.1 File Organisation
The program stores quiz results in a text file named quiz_results.txt. The file is opened in append mode ("a")
when a new result is saved, so earlier results are retained. The file is opened in read mode ("r") when the user
selects View Results. The program checks whether the file was opened successfully and displays a suitable
message if no result file is available.
6.2 Source Code
The source code is stored in a file named quiz_application.c. The complete program is given below.
#include <stdio.h>
#include <string.h>
#define Q 5
#define FILE_NAME "quiz_results.txt"
char questions[Q][150] = {
 "Which language is known as the mother of all languages?",
 "Which symbol ends a statement in C?",
 "Which function is the starting point of a C program?",
 "Which data type is used to store whole numbers?",
 "Which header file is needed for printf()?"
};
char options[Q][4][80] = {
 {"A. Sanskrit", "B. Latin", "C. Tamil", "D. English"},
 {"A. :", "B. ;", "C. ,", "D. ."},
 {"A. start()", "B. main()", "C. run()", "D. begin()"},
 {"A. float", "B. char", "C. int", "D. double"},
 {"A. stdio.h", "B. math.h", "C. string.h", "D. stdlib.h"}
};
int answers[Q] = {3, 2, 2, 3, 1};
void saveResult(char name[], int score)
{
 FILE *fp = fopen(FILE_NAME, "a");
 if (fp == NULL) {
 printf("Unable to save result.\\n");
 return;
 }
 fprintf(fp, "%s %d/%d\\n", name, score, Q);
 fclose(fp);
 printf("Result saved successfully.\\n");
}
void startQuiz(void)
{
 char name[50];
 int i, j, choice, score = 0;
 printf("\\nEnter your name: ");
 scanf("%49s", name);
 printf("\\n----- QUIZ STARTED -----\\n");
 for (i = 0; i < Q; i++) {
 printf("\\nQ%d. %s\\n", i + 1, questions[i]);
 for (j = 0; j < 4; j++) {
 printf("%s\\n", options[i][j]);
 }
 printf("Enter your option (1-4): ");
 if (scanf("%d", &choice) != 1) {
 printf("Invalid input. Quiz stopped.\\n");
 return;
 } Quiz Application Mini Project Report Page 5
 if (choice >= 1 && choice <= 4) {
 if (choice == answers[i]) {
 printf("Correct answer!\\n");
 score++;
 } else {
 printf("Wrong answer. Correct option: %d\\n",
 answers[i]);
 }
 } else {
 printf("Invalid option. No mark awarded.\\n");
 }
 }
 printf("\\n----- QUIZ RESULT -----\\n");
 printf("Name : %s\\n", name);
 printf("Score : %d/%d\\n", score, Q);
 saveResult(name, score);
}
void viewResults(void)
{
 FILE *fp;
 char name[50];
 int score, total, found = 0;
 fp = fopen(FILE_NAME, "r");
 if (fp == NULL) {
 printf("\\nNo saved results found.\\n");
 return;
 }
 printf("\\n----- PREVIOUS QUIZ RESULTS -----\\n");
 printf("%-20s %s\\n", "Name", "Score");
 while (fscanf(fp, "%49s %d/%d", name, &score, &total) == 3) {
 printf("%-20s %d/%d\\n", name, score, total);
 found = 1;
 }
 if (!found)
 printf("No records available.\\n");
 fclose(fp);
}
int main(void)
{
 int choice;
 do {
 printf("\\n===== QUIZ APPLICATION =====\\n");
 printf("1. Start Quiz\\n");
 printf("2. View Results\\n");
 printf("3. Exit\\n");
 printf("Enter your choice: ");
 if (scanf("%d", &choice) != 1) {
 printf("Invalid input.\\n");
 break;
 }
 switch (choice) {
 case 1:
 startQuiz();
 break;
 case 2:
 viewResults();
 break;
 case 3:
 printf("Thank you for using the Quiz Application.\\n");
 break;
 default:
 printf("Invalid choice. Try again.\\n");
 }
 } while (choice != 3);
 return 0;
}
7. Testing and Results Quiz Application Mini Project Report Page 6
The application was tested using different inputs to verify that each feature works as expected. When the user
selects menu choice 1 and enters a participant name such as Anu, all five questions are displayed. When a
correct option is selected, the message "Correct answer!" is displayed and the score increases by one. When a
wrong option is selected, the message "Wrong answer" is displayed and the score does not increase. If an
invalid answer option such as 7 is entered, an invalid-option message is displayed and no mark is awarded.
After the quiz is completed, the participant's name and score are appended to quiz_results.txt. When menu
choice 2 is selected, previously saved names and scores are displayed. If the result file is not present, the
message "No saved results found" is displayed. If an invalid menu choice such as 8 is entered, the program
displays an invalid-choice message.
7.1 Test Cases
The first test checks whether the quiz starts and displays five questions after the user selects menu choice 1
and enters a name. The second test checks whether a correct answer displays the correct-answer message and
increases the score by one. The third test checks whether a wrong answer displays the wrong-answer message
without increasing the score. The fourth test checks whether entering an invalid option such as 7 displays an
invalid-option message and awards no mark. The fifth test checks whether completing the quiz appends the
participant's name and score to quiz_results.txt. The sixth test checks whether selecting menu choice 2 displays
previously saved names and scores. The seventh test checks whether the application displays the
no-saved-results message when the user views results before any quiz has been completed. The eighth test
checks whether an invalid menu choice such as 8 displays an invalid-choice message.
7.2 Sample Output
When the program is executed, it displays the heading QUIZ APPLICATION and the menu options Start Quiz,
View Results and Exit. In the sample run, the user enters 1 to start the quiz and enters the name Anu. The
program displays the first question, which asks which language is known as the mother of all languages, along
with the options Sanskrit, Latin, Tamil and English. The user enters option 3, and the program displays "Correct
answer!". The second question asks which symbol ends a statement in C, and the user enters option 2, which is
also accepted as correct. The remaining questions are displayed in the same way. In the illustrated full-mark
attempt, the final result is displayed as Name: Anu and Score: 5/5, followed by the message "Result saved
successfully." When the user selects View Results, the program displays the previously saved record showing
Anu with a score of 5/5. When the user selects Exit, the program displays "Thank you for using the Quiz
Application." The sample run illustrates a full-mark attempt; the actual score depends on the answers entered by
the participant.
7.3 Result
The Quiz Application successfully displays multiple-choice questions, checks user answers, calculates the score
and stores the result in a text file. The saved result can be viewed later through the menu. The tests
demonstrate that the application performs the main quiz operations and handles invalid choices and missing
result files with suitable messages.
8. Conclusion and Future Enhancements
The Quiz Application was developed successfully using the C programming language. It demonstrates the use
of arrays to store questions and options, strings to handle text, loops to repeat the quiz, decision-making
statements to check answers, functions to divide the program into modules and file handling to store quiz
results. The application provides a simple way to conduct a quiz and maintain score records. In future versions,
the application may be improved by adding more questions, subject-wise quiz categories, a countdown timer,
random question selection, user login, negative marking and a facility to add or edit questions through a file.
9. References Quiz Application Mini Project Report Page 7
The references used for this project include Brian W. Kernighan and Dennis M. Ritchie's The C Programming
Language, Second Edition, published by Prentice Hall; Reema Thareja's Programming in C, published by
Oxford University Press; and Yashavant Kanetkar's Let Us C, published by BPB Publications. The GNU
Compiler Collection documentation was also referred to at https://gcc.gnu.org/onlinedocs/.
Appendix A: Team Contribution
The project work was divided among the team members. Sahana SG contributed to designing the quiz
questions and arrays. Sangamithra KJ worked on writing the quiz functions and answer-checking logic.
Sanjeevini Shri T contributed to file handling, testing and report preparation.
Appendix B: Source Code Screenshot
This appendix is intended to contain the source code screenshot of the Quiz Application implemented in C. The
screenshot should show the program code in the development environment.
Appendix C: Program Output Screenshot
This appendix is intended to contain the program output screenshot of the Quiz Application. The screenshot
should show the menu-driven execution of the application.