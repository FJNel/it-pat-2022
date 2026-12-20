# Tournament Planner and Viewer

Johan Nel, Hoërskool Secunda | [Application documentation (PDF)](../IT%20PAT%202022%20Application%20Documentation.pdf)

I wrote this program to help the teachers at school plan the eisteddfod. Instead of a teacher having to enter everyone's information, you can enter your own item. The organisers can then draw up a schedule for each category, right down to when the judges have tea.

- [Signing up](#signing-up) and [logging in](#logging-in)
- [Entering your item](#entering-your-item)
- [Viewing your item](#viewing-your-item)
- [For organisers and teachers](#for-organisers-and-teachers)
  1. [Create a schedule](#1-create-a-schedule)
  2. [Score the participants](#2-score-the-participants)
  3. [Retrieve the results](#3-retrieve-this-rounds-results)
  4. [Eliminate participants](#4-eliminate-participants)
- [Navigating the program files](#navigating-the-program-files)

## Signing up and logging in

You can skip sign-up to try the [sample tournament](../README.md#trying-the-sample-tournament). Log in as `LoriWatson17` to view an entry or `DemoTeacher30` to manage the tournament. Both use `Reading22!` as the password. The screenshots show Ensembles, while the database contains the Reading entries.

To enter a new item, first open entries as the organiser by selecting **Yes** on the schedule screen. Then create a participant account.

### Signing up

[In-program help](../Help/SignUp.txt)

![The sign-up form](media/sign-up.png)

1. On the Login screen, click the blue text below the Login button.
2. Enter your name and surname (2 to 20 characters each) and a password (5 to 30 characters). Don't use spaces. Click the eye to show or hide the password.
3. Type your date of birth in the format `YYYY/MM/DD` or click the calendar to select it.
4. Click **Sign Up**. The confirmation message gives you your username. It's your name, surname and age when you signed up, all in one word. Your username stays the same on your birthday.

Fill in all four fields before clicking **Sign Up**. If you leave one out or select a date of birth that hasn’t passed yet, the program stops and tells you what to correct. Use a test password. The program changes the characters before storing them, but the change is reversible.

If the username already exists, check whether you've signed up before. If someone else has the same name, surname and age, change a character in your name or surname and try again.

If you're listed in `Teachers.txt`, the program asks whether you want to manage or view the tournament. Organisers can't enter an item and viewers can't manage the tournament.

### Logging in

[In-program help](../Help/Login.txt)

![Login screen](media/login.png)

After signing up, you’ll be back on the Login screen. Enter the username from the confirmation message and the password you chose. You need both before clicking **Login**. Click the eye if you want to check what you typed.

If you forgot your username, put your name, surname and age **when you signed up** together, without spaces. For example, Lori Watson signed up at 17, so she uses `LoriWatson17`. If you forgot your password, contact an administrator. There’s no password reset button.

If the username or password is wrong, check the message and try again. A successful login welcomes you by name and opens the Manage form for organisers or the View form for participants. Use the Help button on any screen to see its instructions.

## Entering your item

[In-program help](../Help/Enter.txt)

The first time you log in as a participant, you'll go straight to **Enter your item**.

![Entering the category, item name and approximate time](media/enter-item.png)

1. Select a category from the alphabetical list.
2. Enter the name of your item as you'd like it to appear on the schedule and results.
3. Estimate how long you'll need, from 5 to 15 minutes. The organisers use this to work out the starting time of the next item.
4. Click **Enter item**. Once the program confirms your entry, it opens the View item screen.

The program checks all three fields before it saves your item. Once you’ve entered, you can still go back to see the item code, but you can’t use the same form to change the entry.

You can enter only one item. To enter a different one, ask an administrator to remove the first one. Once entries close, you can't enter the eisteddfod.

## Viewing your item

[In-program help](../Help/View.txt)

Before the first round, the screen shows **No score yet** and **Not participated yet**. If you’re still participating and the organisers haven’t drawn up the next schedule, you’ll see which round you’re waiting for. Once they have, you’ll see the date and time.

![An entry before the first round](media/display-item.png)

John Smith scored 65% in the first round. He didn't go through to the next round and still owes R250.

![John Smith’s score, amount owed and comments from the judge](media/entry.png)

If you go back to the entry screen, you'll see your item code. Open **View item** for the rest of your information.

| Field | What you'll see |
| --- | --- |
| Username | The account linked to this entry |
| Item code | The first three letters of the category in capitals, followed by your entry number, starting at 01 |
| Item name | The name printed on the schedule and results |
| Most recent score | Your percentage for the last round you took part in |
| Last round participated | The round for which you received that score |
| Still participating? | Whether you're through to the next round and, once it's scheduled, when you'll perform |
| Amount owed | R250 per round you've taken part in, less what you've paid |
| Latest comments | The judge's comments from your last round |

Pay at the judge's table straight after your performance so the organiser can record the payment with your score. Ask an organiser if you'd like to see your earlier scores and comments or if you think there's a mistake.

## For organisers and teachers

On the Manage category form, follow these four steps in order for each round.

### 1. Create a schedule

[In-program help](../Help/Schedule.txt)

![Creating a schedule for a category](media/schedule.png)

Click the red **No** button to close entries before drawing up the schedule. Select the category. The program works out the round from the participants still in the running. Use the date and time pickers to set the start of the round.

Tick the breaks you'd like to include. The planner checks the time before scheduling an item. It adds each selected break once, only during the hour shown below. For example, tea can start at 11:10, but if the schedule starts at 12:00, the planner skips tea.

| Break | Time | Duration |
| --- | --- | --- |
| Tea | 11:00 | 20 minutes |
| Lunch | 13:00 | 30 minutes |
| Coffee | 15:00 | 15 minutes |

Click **Create**. The program saves each participant’s starting time in the database and displays the schedule on the screen. Check the category, round and date at the top. Each line gives the time, item code, participant, duration and item name. Participants can now see their times on the View item screen.

The program offers to print the schedule on your default printer. Put a copy up at school and keep one for scoring. You can print it again from `Schedules`. Creating the schedule again overwrites the previous one.

### 2. Score the participants

[In-program help](../Help/Score.txt)

![Scoring an Ensembles entry](media/scoring.png)

You can score without a schedule, but I'd keep the latest one in front of you. Leave the database grid in the middle of the screen alone.

1. Enter the first item code and the round on the schedule.
2. Click **Start Scoring**. Check the participant's name, item and starting and finishing times. Use the finishing time to check whether you’re falling behind. Without a schedule, both times read **No schedule**.
3. Enter the score from 1 to 100, the judge's comments and the amount paid today. Enter the payment without the R. If nothing was paid, enter `0`. The program adds this payment to the running total.
4. Click **Submit**. Once the program confirms it’s saved the score, comments and payment, click **Next**. The program fills in the next item code. Check the new item code against the next one on your schedule.
5. Repeat from step 2 until you've scored everyone.

### 3. Retrieve this round's results

[In-program help](../Help/Results.txt)

![The results of round 2 of Ensembles](media/results.png)

Select the category and round and click **Retrieve results**. Check the heading for the category and round before printing. You can retrieve only the latest round here. The results list the position, item code, participant, score and item name in descending order of score.

Retrieve and print the results **before** eliminating anyone. The program only includes participants still in the running. If you repeat this step after eliminating someone, their name won’t appear in the new list.

When prompted, print the results on the default printer and put them up at school. Participants can see their own scores in the program, but they can't see their positions. You can reprint earlier results from `Results`.

### 4. Eliminate participants

[In-program help](../Help/Eliminate.txt)

![Choosing how many participants should go through](media/elimination.png)

**You can't undo an elimination.** Select the category and round and enter the number of participants who should go through. For example, if you enter 5, the top five go through. Check the number before clicking **Eliminate the rest**.

The message lists the participants going through to the next round and says that the rest were eliminated. If you keep one participant, the program declares that person the winner and marks them as no longer participating. That ends the category. The winner can see **WINNER!** followed by the judge’s last comments on the View item screen.

#### Deleting a category’s entries

After announcing the winner at school, I'd give everyone a week to check their information. Selecting the category and clicking **Delete** asks you to confirm how many entries will be removed. **Yes** permanently removes all the entries in that category. Even if you choose **No**, the program [resets the item counter](documentation.md#eliminate-participants). Make a copy of the folder before you try this.

## Navigating the program files

The Reading files cover the first three rounds. You can compare the [round 3 schedule](../Schedules/Reading3.txt) with the [results](../Results/Reading3.txt) to see how each participant did.

The following examples use Reading. The original guide used Ensembles, so the corresponding files were `Items\Ensembles.txt`, `Schedules\Ensembles3.txt`, `Scores\ENS01 JohanNel0.txt` and `Results\Ensembles3.txt`.

| File or example | What it's for |
| --- | --- |
| `Teachers.txt` | Administrators can add teachers' names and surnames so they can sign up as organisers. |
| `Items.txt` | The categories loaded at login. Change these between eisteddfods. |
| `Current.txt` | The current or most recent username. The program updates it. |
| `Enter.txt` | Whether entries are open. Use the program to change this setting. |
| `Items\Reading.txt` | The latest item code for this category. The program resets it when you delete the category's entries. Editing it by hand can cause errors. |
| `Schedules\Reading3.txt` | A copy of the schedule for round 3 of Reading. |
| `Scores\REA11 LoriWatson17.txt` | Previous scores and comments for one participant. The filename is `<item code> <username>.txt`, with a space between the two. The program keeps these files after the eisteddfod. |
| `Results\Reading3.txt` | The results for round 3 of Reading. |
| `Help\SignUp.txt` | The instructions the program displays when you click Help on the sign-up screen. Each screen has its own file. |
| `TournamentDB.mdb` | The Access database. Use the program to update it. Opening it separately or changing it by hand can cause errors. |

### Which files can I change?

- Add new teachers to [Teachers.txt](../Teachers.txt) before they register. Put each first name and surname on a separate line. Change the categories in [Items.txt](../Items.txt) between eisteddfods. The program reads the list when you log in.
- Leave `Current.txt`, `Enter.txt` and the counters in `Items` to the program. **Yes** in `Enter.txt` means participants can enter. **No** means entries are closed.
- You can edit or reprint a saved schedule or results file. Editing a printout won’t change anyone’s time or score in the database.
- The first time you score an item, the program creates a file in [Scores](../Scores/). Each round adds the score and comments to that file. After the eisteddfod, keep a copy if you want the history. You can then delete old score files yourself.
- The **Help** buttons load the instructions from [Help](../Help/) and display them in a message box. You can correct the text in those files without having to change the Delphi code. Keep the filenames the same.

[Compare the schedules, results and comments for all three rounds](reading-tournament.md)
