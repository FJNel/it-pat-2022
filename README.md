# Tournament Planner

**Developer:** Johan Nel<br>
**Grade:** 11<br>
**School:** Hoërskool Secunda<br>
**Year:** 2022<br>
**Project Type:** IT PAT (Practical Assessment Task)<br>
**Language:** Delphi 2010<br>
**Database:** Microsoft Access (`TournamentDB.mdb`)

---

## Overview

For my Grade 11 IT PAT, I wrote the Tournament Planner to help teachers organise a school eisteddfod. Participants enter their own items, so the teacher can draw up a programme without having to capture everyone's details first.

[User guide](docs/application-guide.md) · [Application guide (PDF)](IT%20PAT%202022%20Application%20Documentation.pdf) · [Project documentation](docs/documentation.md) · [Project report (PDF)](IT%20PAT%202022%20Documentation.pdf) · [Video demonstration](https://youtu.be/EJMGtWttWfw)

---

## Running the Program

1. Open [Tournament_p.dproj](Tournament_p.dproj) in Delphi 2010 on Windows. Keep `imgHide.jpg` and `imgShow.jpg` in the working directory for the password controls.
2. Build and run the project from the project folder. Keep `TournamentDB.mdb`, the text files and the subfolders together. The program uses relative paths to find them.
3. Select **Sign Up** and make a note of the username the program generates. The program checks the details in `Teachers.txt` to identify organisers.

The database starts empty. To test the organiser screen, sign up with the first name `Demo` and surname `Teacher`. Use fictional details and a test password. Entries start closed. To try a new entry, select **Yes** under **Can still enter?** on the organiser's schedule screen. This changes `Enter.txt` from `No` to `Yes`.

---

## Planning an Eisteddfod

### Participant

Choose one item, for example poetry or public speaking, then enter the title and approximate duration of your performance. When you log in again, you can see your latest score, the adjudicator's comments, the amount you owe and whether you're through to the next round.

John Smith scored 65% in the first round. He didn't go through to the next round and still owes R250.

![John Smith’s score, amount owed and comments from the judge](docs/media/entry.png)

### Organiser

Choose the item, date and starting time for the round. The planner uses the duration of each performance to work out when the next participant should start. You can add breaks for tea, lunch and coffee.

![Schedule setup for Ensembles](docs/media/schedule.png)

After each performance, record the score, comments and payment. Retrieve the round's results before choosing how many participants go through to the next round.

![Results for round 2 of Ensembles, sorted from 89% to 66%](docs/media/results.png)

---

## Project Files

- [Tournament_u.pas](Tournament_u.pas) handles registration and login. The database stores accounts in `tblUsers` and entries in `tblScore`.
- [frmView_u.pas](frmView_u.pas) handles participant entries. [Items.txt](Items.txt) lists the categories and [Items](Items/) keeps track of the item codes.
- [frmManage_u.pas](frmManage_u.pas) handles scheduling, scoring and elimination. [Schedules](Schedules/) and [Results](Results/) store the reports as you create them. [Scores](Scores/) stores scores as you enter them.

---

## Resources & References

- [Delphi Basics](https://www.delphibasics.co.uk/)
- Password encryption technique (Embarcadero article, no longer online)
