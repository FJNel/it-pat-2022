# Tournament Planner and Viewer

Johan Nel, Hoërskool Secunda | [Application documentation (PDF)](../IT%20PAT%202022%20Application%20Documentation.pdf)

I wrote this program to help the teachers at school plan the eisteddfod. Instead of a teacher having to enter everyone's information, you can enter your own item. The organisers can then draw up a schedule for each category, right down to when the judges have tea.

- [Signing up and logging in](#signing-up-and-logging-in)
- [Entering your item](#entering-your-item)
- [Viewing your item](#viewing-your-item)
- [For organisers and teachers](#for-organisers-and-teachers)
- [Navigating the program files](#navigating-the-program-files)

## Signing up and logging in

You can skip sign-up to try the [sample tournament](../README.md#trying-the-sample-tournament). Log in as `LoriWatson17` to view an entry or `DemoTeacher30` to manage the tournament. Both use `Reading22!` as the password. The screenshots show Ensembles, while the database contains the Reading entries.

To enter a new item, first open entries as the organiser by selecting **Yes** on the schedule screen. Then create a participant account.

1. On the Login screen, click the blue text below the Login button.
2. Enter your name and surname (2 to 20 characters each) and a password (5 to 30 characters). Don't use spaces. Click the eye to show or hide the password.
3. Type your date of birth in the format `YYYY/MM/DD` or click the calendar to select it.
4. Click **Sign Up**. The confirmation message gives you your username. It's your name, surname and age when you signed up, all in one word. Your username stays the same on your birthday.
5. Back on the Login screen, enter that username and the password you chose. Click **Login**.

If the username already exists, check whether you've signed up before. If someone else has the same name, surname and age, change a character in your name or surname and try again. If you've forgotten your password, contact an administrator.

If you're listed in `Teachers.txt`, the program asks whether you want to manage or view the tournament. Organisers can't enter an item and viewers can't manage the tournament.

If the username or password is wrong, check the message and try again. A successful login welcomes you by name and opens the Manage form for organisers or the View form for participants. Use the Help button on any screen to see its instructions.

## Entering your item

The first time you log in as a participant, you'll go straight to **Enter your item**.

1. Select a category from the alphabetical list.
2. Enter the name of your item as you'd like it to appear on the schedule and results.
3. Estimate how long you'll need, from 5 to 15 minutes. The organisers use this to work out the starting time of the next item.
4. Click **Enter item**. Once the program confirms your entry, it opens the View item screen.

You can enter only one item. To enter a different one, ask an administrator to remove the first one. Once entries close, you can't enter the eisteddfod.

## Viewing your item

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

![Creating a schedule for a category](media/schedule.png)

Click the red **No** button to close entries before drawing up the schedule. Select the category. The program works out the round from the participants still in the running.

Tick the breaks you'd like to include. The planner checks the time before scheduling an item. It adds each selected break once, only during the hour shown below. For example, tea can start at 11:10, but if the schedule starts at 12:00, the planner skips tea.

| Break | Time | Duration |
| --- | --- | --- |
| Tea | 11:00 | 20 minutes |
| Lunch | 13:00 | 30 minutes |
| Coffee | 15:00 | 15 minutes |

Select the date and starting time and click **Create**. Check the category, round and date at the top. Each line gives the time, item code, participant, duration and item name. Participants can now see their times on the View item screen.

The program offers to print the schedule on your default printer. Put a copy up at school and keep one for scoring. You can print it again from `Schedules`. Creating the schedule again overwrites the previous one.

### 2. Score the participants

You can score without a schedule, but I'd keep the latest one in front of you. Leave the database grid in the middle of the screen alone.

1. Enter the first item code and the round on the schedule.
2. Click **Start Scoring**. Check the participant's name, item and starting and finishing times.
3. Enter the score from 1 to 100, the judge's comments and the amount paid today. Enter the payment without the R. If nothing was paid, enter `0`. The program adds this payment to the running total.
4. Click **Submit**, then **Next**. Check the new item code against the next one on your schedule.
5. Repeat from step 2 until you've scored everyone.

### 3. Retrieve this round's results

Select the category and round and click **Retrieve results**. You can retrieve only the latest round here. The results list the position, item code, participant, score and item name in descending order of score.

Print the results and put them up at school. Participants can see their own scores in the program, but they can't see their positions. You can reprint earlier results from `Results`.

### 4. Eliminate participants

**You can't undo an elimination.** Select the category and round and enter the number of participants who should go through. For example, if you enter 5, the top five go through. Check the number before clicking **Eliminate the rest**.

The message lists the participants going through to the next round and says that the rest were eliminated. If you keep one participant, the program declares that person the winner and marks them as no longer participating. That ends the category.

After announcing the winner at school, I'd give everyone a week to check their information. Selecting the category and clicking **Delete** permanently removes every entry in that category.

## Navigating the program files

The Reading files cover the first three rounds. You can compare the [round 3 schedule](../Schedules/Reading3.txt) with the [results](../Results/Reading3.txt) to see how each participant did.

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
