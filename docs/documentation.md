# Tournament Planner

IT PAT 2022 · Johan Nel · Grade 11 · Hoërskool Secunda

[Project report (PDF)](../IT%20PAT%202022%20Documentation.pdf) · [Application guide](application-guide.md)

- [Task 0. Research](#task-0-research)
- [Task 1. Task definition and users](#task-1-task-definition-and-users)
- [Task 2. Database design](#task-2-database-design)
- [Task 3. Flow diagram and navigation](#task-3-flow-diagram-and-navigation)
- [Task 4. Data structures](#task-4-data-structures)
  - [Text files](#text-files), [arrays](#arrays) and [subroutines](#subroutines)
- [Task 5. Components, input, processing and output](#task-5-components-input-processing-and-output)
  - [Sign up](#sign-up) and [login](#login)
  - [Enter an item](#enter-an-item) and [view an entry](#view-an-entry)
  - [Create a schedule](#create-a-schedule) and [score participants](#score-participants)
  - [Retrieve results](#retrieve-results) and [eliminate participants](#eliminate-participants)
- [Extra information](#extra-information)
- [Application guide](application-guide.md)

## Task 0. Research

### Topic

The topic of my PAT is the planning and scoring of an eisteddfod.

### Purpose of the program

I will use Delphi 2010 to write a program that allows the teachers to plan the eisteddfod and the participants to see when they have to perform.

### Possible solution

Participants can register for an item, like Music. That adds their entries to the database the teachers use to set dates, enter scores and decide who goes through to the next round.

### Scope

You have to use the computer with the database on it. You can't sign up or log in over the internet.

## Task 1. Task definition and users

### Task 1A. Define the task

The event organisers at my school have always planned and run tournaments by hand. I'd like to save them some of that work. Once everyone has entered, the organisers should be able to draw up a timetable from the entries and record the scores after each performance.

At the end of a round, the organiser decides how many participants should go through. The program works out who they are from the scores. Participants can log in to check how they did and whether they're still in the running. The organiser can retrieve the results after each round, right up to the point where there's a winner.

I won't be adding an option to edit a profile after registration or to send information to other computers, web browsers or phones.

### Task 1B. User stories and acceptance tests

#### Organiser

| Description | What the organiser needs |
| --- | --- |
| Role | Sign up, log in with a generated username and a chosen password, see who entered and set dates for each round. |
| Activity | View the records, create and print schedules, enter scores and comments, retrieve results and decide how many participants go through. Delete the entries once the category is over. |
| Value | Keep track of the eisteddfod as it progresses and keep an electronic copy of the results. |
| Limitations | Manage one tournament at a time. The organiser can't change participants' personal information through the form. |

#### Participant

| Description | What the participant needs |
| --- | --- |
| Role | Register, log in with a generated username and a chosen password and enter an item. |
| Activity | Check the latest score and comments, see whether they got through and find out when they perform next once the schedule is available. |
| Value | Follow their own progress from one round to the next. |
| Limitations | Participants can't edit their profiles, view another participant's details or manage the tournament. They need the printed results to see their positions. |

#### Administrator

I mention administrators in the help files and the application guide. There's no separate admin screen. An administrator is an organiser who also knows how to work with the database and the program's text files.

#### Use cases

- Create an account, store the password using the project's `Encrypt` function and log in again.
- Enter one item. Check that the participant can see the item, the last score, the comments and the next round's time.
- View and update the records as an organiser. Enter a score, comments and a payment.
- Draw up and print a schedule. Participants can see their own times in the program and use the printout for the full schedule.
- Choose how many participants should go through and eliminate the rest. Check that each participant can see the outcome.
- Retrieve the results, announce the winner and delete the category's entries.

## Task 2. Database design

### tblUsers

![Fields and data types in the Access user table](media/users-design.png)

| Field name | Data type | Size or format | Required? |
| --- | --- | --- | --- |
| `Username` | Short Text / String | 42 | Yes |
| `Password` | Short Text / String | 30 | Yes |
| `First_Name` | Short Text / String | 20 | Yes |
| `Last_Name` | Short Text / String | 20 | Yes |
| `Birth_Date` | Date | Short Date yyyy/MM/dd | Yes |
| `User_Type` | Short Text / String | 1 | Yes |
| `Paid` | Currency / Real | Rand, two decimal places | No |

The primary key is `Username`. I use `M` for a tournament manager and `V` for a viewer. The sign-up form creates a viewer first. A teacher can then choose to become a manager.

These are the test accounts I used in Access. The dates of birth are made up.

![Three sample accounts with usernames, dates of birth and amounts paid](media/users-sample.png)

### tblScore

![Field names and descriptions for a tournament entry](media/score-design.png)

| Field name | Data type | Size or format | Required? |
| --- | --- | --- | --- |
| `ItemCode` | Short Text / String | 5 | Yes |
| `Username` | Short Text / String | 42 | Yes |
| `ItemName` | Short Text / String | 50 | No |
| `Score` | Number / Integer | Size: Integer | No |
| `Participating` | Yes/No / Boolean | True/False | No |
| `PartTime` | Number / Integer | Size: Byte | No |
| `TimeRound` | Number / Integer | Size: Byte | No |
| `NextTime` | Date/Time | Scheduled date and time | No |
| `LastRoundPart` | Number / Integer | Size: Byte | No |
| `Comments` | Long Text / String | No size | No |

![Four entries with scores, times and comments](media/score-sample.png)

### Relationship

![Username links tblUsers to tblScore in Access](media/relationship.png)

The primary key of `tblScore` is `ItemCode`. The foreign key `Username` links each entry to the person in `tblUsers`. Access shows a one-to-many relationship. The program checks for a previous entry before accepting a new one.

### Database manipulation

1. At sign-up I add the username, password, first name, surname, date of birth and user type to `tblUsers`. At login I look up the username and compare the passwords.
2. When someone enters, I add their item code, username, item name and approximate duration (`PartTime`) to `tblScore` and set `Participating` to true.
3. To create a schedule I sort by item code. For each participant I save the date and time in `NextTime` and the round in `TimeRound`.
4. After the performance I update `Score`, `Comments` and `LastRoundPart`. I add today's payment to `Paid` in `tblUsers`.
5. The tariff is R250 per round. The amount owed is `LastRoundPart × 250 − Paid`.
6. After each round the organiser chooses how many participants continue. Those who fall out have `Participating` set to false.

## Task 3. Flow diagram and navigation

![From login and registration to the participant and organiser forms](media/flow.png)

### frmLogin.pnlSignUpForm

[Sign up](#sign-up)

![Sign up](media/sign-up.png)

### frmLogin.pnlLoginForm

[Login](#login)

![Login](media/login.png)

### frmView.tbsEnter

[Enter an item](#enter-an-item)

![Enter an item](media/enter-item.png)

### frmView.tbsView

[View an entry](#view-an-entry)

![View an entry](media/entry.png)

### frmManage.tbsSchedule

[Create a schedule](#create-a-schedule)

![Create a schedule](media/schedule.png)

### frmManage.tbsScore

[Score participants](#score-participants)

![Score participants](media/scoring.png)

### frmManage.tbsResult

[Retrieve results](#retrieve-results)

![Retrieve results](media/results.png)

### frmManage.tbsEliminate

[Eliminate participants](#eliminate-participants)

![Eliminate participants](media/elimination.png)

## Task 4. Data structures

I've grouped the variables and components with the input, processing and output for each screen in [Task 5](#task-5-components-input-processing-and-output).

### Text files

#### `Teachers.txt`

I store one name and surname per line, with a space between them. When a name matches at sign-up, I ask the teacher whether they want to manage or view the tournament.

These are the names I used when testing. In this copy, `Demo Teacher` already has an [organiser account](../README.md#trying-the-sample-tournament).

![Example from Teachers.txt](media/teachers.png)

#### `Items.txt`

Each line contains one item category. I sort the names alphabetically before loading the combo boxes. Change the list between eisteddfods.

![Example from Items.txt](media/items.png)

#### `Items\[ItemName].txt`

When the first person enters Poetry, I create `Poetry.txt` with `00`, read it, add one and save `01`. The first item code is `POE01`. The next time the file already exists, so I read `01`, save `02` and use `POE02`. Deleting all the Poetry entries resets the counter. Leave the file alone while the eisteddfod is in progress.

![Example from Items\ItemName.txt](media/item-counter.png)

#### `Current.txt`

The login form saves the username here so the other forms know who logged in last.

![Example from Current.txt](media/current-user.png)

#### `Scores\[ItemCode] [Username].txt`

After each performance I append the round, score and comments to this file. The database shows only the latest score. The files stay on disk until the organiser removes them after the eisteddfod.

![Example from Scores\ItemCode Username.txt](media/score-history.png)

#### `Help\[FormName].txt`

Clicking Help loads the relevant file into a `MessageDlg`. An administrator can edit the instructions without changing the Delphi code.

![Example from Help\FormName.txt](media/help-file.png)

#### `Schedules\[ItemName][Round].txt`

I save a copy of each schedule so the organiser can print it again.

![Example from Schedules\ItemNameRound.txt](media/schedule-file.png)

#### `Results\[ItemName][Round].txt`

I keep a copy of the results for each category and round.

![Example from Results\ItemNameRound.txt](media/results-file.png)

#### `Enter.txt`

The organiser chooses Yes or No. If the file contains `No`, participants can no longer enter.

![Example from Enter.txt](media/entries-open.png)

#### Documentation

I put the instructions for each screen in a separate text file. The [application guide](application-guide.md) follows the same order as the Help buttons. See [Navigating the program files](application-guide.md#navigating-the-program-files) for which files you can change.

### Arrays

#### Sorting the items

I read one line at a time from `Items.txt` into `arrItems`. Here's an example before sorting.

| Position | 1 | 2 | 3 | 4 | 5 | … 30 |
| --- | --- | --- | --- | --- | --- | --- |
| arrItems | Mime | Instrumental | Poetry | Debating | Prose | … |

```pascal
arrItems: array[1..30] of String;
```

The first five entries in the combo box will be Debating, Instrumental, Mime, Poetry and Prose.

#### Deciding who goes through

I use two parallel arrays. I read the scores and usernames of the participants still in the selected category for the selected round from `tblScore`. Whenever I swap two scores, I swap the same two usernames. That way I know who got each score after sorting from highest to lowest.

| Position | 1 | 2 | 3 | 4 | … n |
| --- | --- | --- | --- | --- | --- |
| arrScore | 89 | 74 | 66 | 56 | … |
| arrUser | JohanNel0 | JohnSmith0 | PietCoetzee0 | JanGrobler0 | … |

```pascal
arrScore: array[1..1000] of Integer;
arrUser: array[1..1000] of String;
```

### Subroutines

#### Encrypt

`function Encrypt(sString: String): String;`

I used [Encrypt](../Tournament_u.pas#L65-L77) at sign-up and login to avoid displaying plain text passwords in the database. It uses `Ord`, `not` and `Chr` on each character. The same function reverses the change. This is reversible obfuscation in a school project. Use a test password.

For example, the character `A` has the value 65. The `not` operator flips the bits of the integer. I use `Chr` to store the result as a character. At login I apply the same function to the password entered and compare it with the value in `tblUsers`.

```pascal
function TfrmLogin.Encrypt(sString:String): String;
var k : Integer;
begin
  Result := sString;
  for k := 1 to Length(sString) do
    Result[k] := chr(not(ord(sString[k])));
end;
```

#### DisplayItem

`procedure DisplayItem(sUsername: String);`

[DisplayItem](../frmView_u.pas#L69-L102) reads the entry in `tblScore` and fills in the labels on `tbsView`. For example, `DisplayItem('JohanNel0');` shows the entry for Stand up comedy before the first round.

![Entry details panel](media/display-item.png)

#### Help

`procedure Help(sFile: String);`

I check that the file exists before I try to read it. If it's missing, I display an error and exit. Otherwise I join the lines with `#10`, starting with the second line so the message doesn't start with a blank line. I then display the message and close the file.

```pascal
procedure TfrmLogin.Help(sFile: String);
var
  FHelp : TextFile;
  sMessage, sLine : String;
  iBut : Integer;
begin
  if FileExists('Help\'+sFile+'.txt') =False then
  begin
    iBut := MessageDlg('Help file not found! Contact an admin to fix this error.',mtError,[mbAbort],0);
    Exit;
  end;
  sMessage := '';
  AssignFile(FHelp,'Help\'+sFile+'.txt');
  Reset(FHelp);
  while NOT EOF(FHelp) do
  begin
    ReadLn(FHelp,sLine);
    if sMessage = '' then
    begin
      sMessage := sLine;
    end
    else
    begin
      sMessage := sMessage + #10+ sLine;
    end;
  end;
  iBut := MessageDlg(sMessage,mtInformation,[mbOk],0);
  Closefile(FHelp);
end;
```

#### LoadItem

`procedure LoadItem(sItemCode: String);`

[LoadItem](../frmManage_u.pas#L274-L323) fills in the participant, item and times on the scoring tab. This example shows what happens when there's no schedule yet.

![Scoring panel before scheduling](media/load-item.png)

If I have a schedule, I calculate the finishing time by adding the number of minutes the participant asked for to the starting time.

```pascal
lblFillStart.Caption := FormatDateTime('HH:NN',dmTournamentData.tblScore['NextTime']);
lblFillEnd.Caption := FormatDateTime('HH:NN',IncMinute(dmTournamentData.tblScore['NextTime'],dmTournamentData.tblScore['PartTime']));
```

## Task 5. Components, input, processing and output

I've kept the input and output tables with each screen. The processing steps link to the Delphi code so you can see the full event handlers. The component names below match the forms in this repository.

### Sign up

[View the screen](#frmloginpnlsignupform) · [Delphi form](../Tournament_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleSignUp`, `lblSignUp`, `lblSingupInfo` | Title and instructions |
| `pnlGoLogin` | Back to the login panel |
| `lbledtName`, `lbledtSurname`, `lbedtRegPW` | Name, surname and password |
| `lblDTP`, `dtpDOB` | Date of birth |
| `imgRegisterEye` | Show or hide the password |
| `pnlbtnReg` | Register the account |

[`pnlbtnRegClick`](../Tournament_u.pas#L277-L418)

```pascal
var
  sName, sSurname, sPassword, sUsername, sTest, sLine : String;
  dDOB : TDate;
  iAge, iBut, k, iDateComp : Integer;
  bFound, bTest, bSpace : Boolean;
  FTeach : TextFile;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sName | lbledtName, keyboard | String, 2–20 characters | Required, no spaces |
| sSurname | lbledtSurname, keyboard | String, 2–20 characters | Required, no spaces |
| sPassword | lbedtRegPW, keyboard | String, 5–30 characters | Required, no spaces |
| dDOB | dtpDOB, keyboard or mouse | Date, yyyy/MM/dd | Must be before today |
| sLine | Teachers.txt | String, first name and surname | Report a missing file and stop registration |
| iBut | MessageDlg | Integer, Yes or No | Only ask if the full name matches a teacher |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Calculate the age and username | Use YearsBetween and join the first name, surname and age at registration. Reject a duplicate username. | [Lines 347–363](../Tournament_u.pas#L347-L363) |
| Save the account | Insert the details into tblUsers as a viewer. Show the username, clear the registration panel and focus the login form. | [Lines 364–389](../Tournament_u.pas#L364-L389) |
| Check the teacher list | Read until the full name matches or the file ends. If the teacher accepts, change User_Type to M. | [Lines 391–417](../Tournament_u.pas#L391-L417) |
| Toggle the eye | Change the picture and the password character together. | [Lines 163–179](../Tournament_u.pas#L163-L179) |

```pascal
iAge := YearsBetween(dDOB, Date);
sUsername := sName+sSurname+IntToStr(iAge);
```

I register everyone as a viewer first. If the name matches a line in `Teachers.txt`, I give that person the choice to become an organiser.

```pascal
dmTournamentData.tblUsers.Insert;
dmTournamentData.tblUsers['Username'] := sUsername;
dmTournamentData.tblUsers['Password'] := Encrypt(sPassword);
dmTournamentData.tblUsers['First_Name'] := sName;
dmTournamentData.tblUsers['Last_Name'] := sSurname;
dmTournamentData.tblUsers['Birth_Date'] := dDOB;
dmTournamentData.tblUsers['User_Type'] := 'V';
dmTournamentData.tblUsers.Post;
```

The eye changes the picture and the character used to hide the password. It doesn’t change the password in the edit box.

```pascal
if bRegisterShow = False then
begin
  imgRegisterEye.Picture.LoadFromFile('imgShow.jpg');
  lbedtRegPW.PasswordChar := #0;
  bRegisterShow := True;
end
else
begin
  imgRegisterEye.Picture.LoadFromFile('imgHide.jpg');
  lbedtRegPW.PasswordChar := '*';
  bRegisterShow := False;
end;
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| sUsername | Confirmation with the generated username and an OK button | MessageDlg, then pnlLoginForm |
| Manager choice | Yes or No for a teacher | MessageDlg |

### Login

[View the screen](#frmloginpnlloginform) · [Delphi form](../Tournament_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleLogIn`, `lblLogin`, `lblLoginInfo` | Login title and instructions |
| `lblGoSignUp` | Open the sign-up panel |
| `lbledtUsername`, `lbledtPassword` | Login details |
| `imgLoginEye` | Show or hide the password |
| `pnlbtnLogin` | Check the account and open the appropriate form |

[`pnlbtnLoginClick`](../Tournament_u.pas#L208-L276)

```pascal
var
 sUsername, sPassword : String;
 bFound : Boolean;
 iBut : Integer;
 fCurrent : TextFile;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sUsername | lbledtUsername, keyboard | String, up to 42 characters | Length check at 6 characters, then search tblUsers |
| sPassword | lbledtPassword, keyboard | String, 5–30 characters at registration | Check for fewer than 5 characters and compare with the stored value |
| iBut | MessageDlg | Integer | The program supplies the buttons |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Look up the user | Search tblUsers for the username. Report an unknown username or an incorrect password. | [Lines 220–274](../Tournament_u.pas#L220-L274) |
| Record the login | Clear the edits and write the username to Current.txt. Report an error if the file is missing. | [Lines 236–250](../Tournament_u.pas#L236-L250) |
| Choose a form | Open frmManage for M and frmView for V. The final program makes this choice automatically. | [Lines 251–260](../Tournament_u.pas#L251-L260) |
| Toggle the eye | Switch between the visible and masked password. | [Lines 146–162](../Tournament_u.pas#L146-L162) |

I write the username to `Current.txt` before opening either form. That way the participant form can read it as soon as it opens.

```pascal
AssignFile(fCurrent,'Current.txt');
rewrite(fCurrent);
writeln(fCurrent,sUsername);
closefile(fCurrent);
if dmTournamentData.tblUsers['User_Type'] = 'M' then
begin
    frmLogin.Hide;
    frmManage.Show;
end
  else begin
    frmLogin.Hide;
    frmView.Show;
  end;
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Login confirmation | Welcome followed by the first name | MessageDlg |
| Current user | Username on one line | Current.txt |

### Enter an item

[View the screen](#frmviewtbsenter) · [Delphi form](../frmView_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleEnter`, `lblEnter`, `lblEnterInfo` | Title and instructions |
| `lblItem`, `lblItemName`, `lblApprozTime`, `lblOne` | Input labels and the one-item limit |
| `cmbItem`, `edtItemName`, `spnApproxT` | Category, item name and approximate duration |
| `pnlbtnEnter` | Record the entry |

[`pnlbtnEnterClick`](../frmView_u.pas#L262-L382)

```pascal
var
  sItem, sItemName, sLine, sCode : String;
  iApproxT, iBut, k, iNum : Integer;
  bFound : Boolean;
  rOwed : Real;
  FScore : TextFile;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sItem | cmbItem from Items.txt | String | Select a category |
| sItemName | edtItemName, keyboard | String, 1–50 characters | Reject an empty or overlong name |
| iBut | MessageDlg | Integer | Predefined buttons |
| iApproxT | spnApproxT, keyboard or mouse | Integer, minutes | 5–15, initially 5 |
| sUsername | Current.txt | String, up to 42 characters | Reject a username already in tblScore |
| rOwed | tblScore and tblUsers | Currency | Calculated when displaying the entry |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Check for an entry | Search tblScore by username before assigning a code. | [Lines 279–306](../frmView_u.pas#L279-L306) |
| Update the counter | Create the category file if necessary. Read the last number, increment it and pad single digits with a zero. | [Lines 309–328](../frmView_u.pas#L309-L328) |
| Insert the record | Join the first three letters in capitals to the counter. Store the item, username and duration and mark the entry active. | [Lines 345–353](../frmView_u.pas#L345-L353) |
| Refresh the view | Show the confirmation, switch tabs and sort by item code. | [Lines 354–382](../frmView_u.pas#L354-L382) |

```pascal
dmTournamentData.tblScore.Insert;
dmTournamentData.tblScore['ItemCode'] := Uppercase(Copy(sItem,1,3))+sCode;
dmTournamentData.tblScore['Username'] := sUsername;
dmTournamentData.tblScore['ItemName'] := sItemName;
dmTournamentData.tblScore['PartTime'] := iApproxT;
dmTournamentData.tblScore['LastRoundPart'] := 0;
dmTournamentData.tblScore['Score'] := 0;
dmTournamentData.tblScore.Post;
```

For example, if the last entry in `Reading.txt` was `08`, I read that as an integer, add one and put the zero back in front of the 9.

```pascal
reset(FScore);
readln(FScore,sLine);
sCode := sLine;
iNum := StrToInt(sCode);
inc(iNum);
sCode := IntToStr(iNum);
if Length(sCode)=1 then
  sCode := '0'+sCode;

Rewrite(FSCore);
WriteLn(FScore,sCode);

CloseFile(FSCore);
```

I then join `REA` and `09` to get `REA09`.

```pascal
dmTournamentData.tblScore.Insert;
dmTournamentData.tblScore['ItemCode'] := Uppercase(Copy(sItem,1,3))+sCode;
dmTournamentData.tblScore['Username'] := sUsername;
dmTournamentData.tblScore['ItemName'] := sItemName;
dmTournamentData.tblScore['PartTime'] := iApproxT;
dmTournamentData.tblScore['LastRoundPart'] := 0;
dmTournamentData.tblScore['Score'] := 0;
dmTournamentData.tblScore.Post;
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Confirmation | Item entered successfully | MessageDlg, then tbsView |

### View an entry

[View the screen](#frmviewtbsview) · [Delphi form](../frmView_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnTitleView`, `lblView`, `lblViewInfo` | Title and instructions |
| `lblUsername`, `lblCode`, `lblViewName`, `lblScore` | Identify the entry and score |
| `lblLastPart`, `lblStillPart`, `lblOwed`, `lblComment` | Round, participation, amount owed and comments |
| `redComments` | Latest comments |

[`DisplayItem`](../frmView_u.pas#L69-L102)

```pascal
var
  rOwed : Real;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| Username | tblScore | String, up to 42 characters | Read from the current record |
| ItemCode | tblScore | String, 5 characters | Read from the current record |
| ItemName | tblScore | String, up to 50 characters | Read from the current record |
| Score, LastRoundPart | tblScore | Integer | Zero means no score or no round yet |
| Participating | tblScore | Boolean | Check the schedule for active participants |
| Comments | tblScore | Long text | Display the stored text |
| Paid | tblUsers | Currency | Use the current user's payment total |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Work out the balance | Multiply the last round by R250, then subtract payments. | [Lines 69–102](../frmView_u.pas#L69-L102) |
| Fill the labels | Handle a first entry, a scheduled performance and an eliminated participant separately. | [Lines 74–100](../frmView_u.pas#L74-L100) |
| Check whether entries are open | Read Enter.txt and adjust the entry panel when the form opens. | [Lines 103–220](../frmView_u.pas#L103-L220) |

For example, a participant who took part in two rounds and paid R300 owes R200. I display the balance as currency.

```pascal
rOwed := dmTournamentData.tblScore['LastRoundPart']*250 - dmTournamentData.tblUsers['Paid'];
lblFillOwed.Caption := FloatToStrF(rOwed,ffCurrency,10,2);
redComments.Lines.Clear;
redComments.Lines.Add(dmTournamentData.tblScore['Comments']);
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Username | Up to 42 characters | lblFillUsername |
| Item code | Five characters | lblFillItemCode |
| Item name | Up to 50 characters | lblFillItemName |
| Score | Percentage or No score yet | lblFillScore |
| Last round | Number or Not participated yet | lblFillLastPart |
| Still participating? | No, Yes with a time, or Yes with a note that there is no schedule yet | lblFillStillPart |
| Amount owed | Currency with two decimal places | lblFillOwed |
| Comments | Long text | redComments |

### Create a schedule

[View the screen](#frmmanagetbsschedule) · [Delphi form](../frmManage_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleCreate`, `lblCreate`, `lblCreateInfo` | Title and instructions |
| `lblItem`, `lblLunch`, `lblTime` | Category, break and time labels |
| `cmbItem` | Sorted list of categories |
| `cbxTea`, `cbxLunch`, `cbxCoffee` | Optional breaks |
| `dtpDate`, `dtpTime` | Starting date and time |
| `pnlbtnCreate`, `redCreated` | Generate and display the schedule |
| `pnlbtnYes`, `pnlbtnNo`, `lblYesNo` | Open or close entries and show the current setting |

[`pnlbtnCreateClick`](../frmManage_u.pas#L386-L535)

```pascal
var
  arrUsername : array[0..1000] of String;
  k, iRound, iDash, IbUT, iPrint, iCount : Integer;
  sItem, sTICode, sItemCode, sUsername, sParticipant : String;
  FSchedule : TextFile;
  tStartTime, tNowTime : TTime;
  bLunchAdded, bTeaAdded, bCoffeAdded : Boolean;
```

[`pnlbtnNoClick`](../frmManage_u.pas#L699-L713)

```pascal
var
  FEnter : TextFile;
  sEnter : String;
```

[`pnlbtnYesClick`](../frmManage_u.pas#L950-L960)

```pascal
var
  FEnter : TextFile;
  sEnter : String;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sItem | cmbItem | String | Choose an item |
| iUsernameC | arrUsername | Integer | Stop if there are no active participants for that category |
| Date and time | dtpDate and dtpTime | Date and time | Use the two picker values |
| Tea, lunch and coffee | Check boxes | Boolean | Each break can be inserted once |
| sEnter | Enter.txt | String | Yes or No |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Find the round | Collect active usernames for this category. Round the mean of the last rounds and add one. | [Lines 395–428](../frmManage_u.pas#L395-L428) |
| Insert breaks | Check the hour of the running schedule time. Add tea only during the 11 o’clock hour (20 minutes), lunch during 13:00–13:59 (30 minutes) and coffee during 15:00–15:59 (15 minutes). A missed hour means a missed break. | [Lines 458–475](../frmManage_u.pas#L458-L475) |
| Look up the participant | Match the username in tblUsers. Save the scheduled date, time and round. Advance the clock by the duration. | [Lines 476–509](../frmManage_u.pas#L476-L509) |
| Save the schedule | Write the lines to the category and round file and offer to print. | [Lines 510–525](../frmManage_u.pas#L510-L525) |
| Close entries | Write No to Enter.txt and update the buttons. The Yes button reopens entries. | [Lines 699–713](../frmManage_u.pas#L699-L713) |

I check the time before allocating the next slot. For instance, I only add tea once, even if the next item also starts between 11:00 and 11:59.

```pascal
if (bTeaAdded = False) AND(HourOF(tNowTime) = 11) AND (cbxTea.Checked) then
  begin
    bTeaAdded := True;
    redCreated.Lines.Add(FormatDateTime('HH:NN',tNowTime)+#9'---------- Tea ----------'+#9+'20 min');
    tNowTime := IncMinute(tNowTime,20);
  end;
```

I save the time and round before adding the duration of the item to the running time.

```pascal
tblScore.Edit;
tblScore['NextTime'] := tNowTime;
tblScore['TimeRound'] := iRound;
tblScore.Post;

tNowTime := IncMinute(tNowTime,tblScore['PartTime']);
```

When the organiser closes entries I write `No` to the file and leave only the Yes button enabled.

```pascal
AssignFile(FEnter,'Enter.txt');
rewrite(FEnter);
writeln(FEnter,'No');
  lblYesNo.Caption := 'No';
  pnlbtnYes.Enabled := True;
  pnlbtnNo.Enabled := False;
  closefile(FEnter);
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Participant | Time, code, full name, minutes and item name | redCreated |
| Schedule | Text from redCreated | Schedules folder and printer |

### Score participants

[View the screen](#frmmanagetbsscore) · [Delphi form](../frmManage_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleScore`, `lblScore`, `lblInfoScore` | Title and instructions |
| `lblScoreR`, `lblCommentR`, `lblPaidT`, `lblItemCode`, `lblRound` | Score, comments, payment, item code and round |
| `lblParticipant`, `lblItemName`, `lblStart`, `lblEndTime` | Labels for the loaded entry |
| `edtItemCode`, `spnRound`, `spnScore`, `redComments`, `edtPaid` | Inputs for the organiser |
| `dbScore` | Grid of participant records |
| `pnlbtnNext`, `pnlbtnStart`, `pnlbtnSubmit` | Find the next code, load the entry and submit the score |

[`pnlbtnNextClick`](../frmManage_u.pas#L653-L698)

```pascal
var
  sNumber, sItemCode : String;
  iBut, iRound : Integer;
  bFound : Boolean;
```

[`pnlbtnStartClick`](../frmManage_u.pas#L796-L858)

```pascal
var
  bFound, bValid : Boolean;
  sItemCode : String;
  iRound, iBut : Integer;
```

[`pnlbtnSubmitClick`](../frmManage_u.pas#L859-L949)

```pascal
var
  iRound, iScore, iBut : Integer;
  sComments, sItemCode, sUsername, sParticipant : String;
  rPaid : Extended;
  FScore : TextFile;
  bFound : Boolean;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sItemCode | edtItemCode, keyboard | String, five characters | Next, Start and Submit all need a code |
| iRound | spnRound | Integer, 1–20 | Start checks the next round for the selected participant |
| iScore | spnScore | Integer, 1–100 | The spin edit limits the range |
| sComments | redComments | String | Required to submit |
| rPaid | edtPaid | Currency | Enter a number without the R and use the correct decimal separator |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Next | Sort by item code. Look for a higher entry number in the same category that is still participating. | [Lines 678–698](../frmManage_u.pas#L678-L698) |
| Start | Check that the code exists, the participant is still active and the selected round follows the last one. Load the entry. | [Lines 820–858](../frmManage_u.pas#L820-L858) |
| Submit | Validate the payment and comments and add the payment to the total in tblUsers. | [Lines 869–916](../frmManage_u.pas#L869-L916) |
| Keep a record | Update the score, comments and round. Append all three to the item code and username file. | [Lines 918–946](../frmManage_u.pas#L918-L946) |

```pascal
tblScore.Edit;
tblScore['LastRoundPart'] := iRound;
tblScore['Score'] := iScore;
tblScore['Comments'] := sComments;
tblScore.Post;
```

I add the payment to the participant’s account. I then update the score for the item and keep a history in the participant’s file.

```pascal
tblUsers.Edit;
tblUsers['Paid'] := tblUsers['Paid']+rPaid;
tblUsers.Post;

sUsername := tblScore['Username'];
tblScore.Edit;
tblScore['LastRoundPart'] := iRound;
tblScore['Score'] := iScore;
tblScore['Comments'] := sComments;
tblScore.Post;

AssignFile(FScore,'Scores\'+sItemCode+' '+sUsername+'.txt');
if fileexists('Scores\'+sItemCode+' '+sUsername+'.txt') then
  Append(FScore)
else
begin
  rewrite(FScore);
end;
writeln(FScore,'Round '+IntToStr(iRound));
writeln(FScore,'Score: '+IntToStr(iScore));
writeln(FScore,'Comments: '+sComments);
writeln(FScore,'----------');
writeln(FScore,'');

closefile(fscore);
```

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Next valid code | Category prefix and two digits | edtItemCode |
| Participant | First name and surname | lblFillParticipant |
| Start and end | Time or No schedule | lblFillStart and lblFillEnd |
| Item name | Text from tblScore | lblFillItemName |
| Score | Integer | tblScore.Score |
| Comments | Long text | tblScore.Comments |
| Last round | Integer | tblScore.LastRoundPart |
| Total paid | Currency | tblUsers.Paid |
| History | Round, score and comments | Scores folder |

### Retrieve results

[View the screen](#frmmanagetbsresult) · [Delphi form](../frmManage_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlResultTitle`, `lblResultTtile`, `lblResultInfo` | Title and instructions |
| `lblResultItem`, `lblResultRound` | Category and round labels |
| `cmbResultItem`, `spnResultRound` | Select the category and round |
| `pnlbtnResults`, `redResults` | Retrieve and display the results |

[`pnlbtnResultsClick`](../frmManage_u.pas#L714-L795)

```pascal
var
  sItem, sTICode, sUsername, sParticipant, sItemCode : String;
  iRound, iPos, iPrint, iBut : Integer;
  fResults : TextFile;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sItem | cmbResultItem | String | Select a category |
| iRound | spnResultRound | Integer, 1–20 | Use the last round recorded for the entries |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Sort the results | Sort by score from highest to lowest, then by item code in ascending order. | [Lines 744–746](../frmManage_u.pas#L744-L746) |
| Look up the participant | Match category and last round, then look up the first name and surname using the username. | [Lines 748–777](../frmManage_u.pas#L748-L777) |
| Keep a copy | Write the result sheet to the Results folder and offer to print it. | [Lines 778–795](../frmManage_u.pas#L778-L795) |

```pascal
dmTournamentData.tblScore.Sort := 'Score DESC, ItemCode ASC';
dmTournamentData.tblScore.First;
```

I sort the scores from highest to lowest. If two participants have the same score, the smaller item code comes first.

```pascal
dmTournamentData.tblScore.Sort := 'Score DESC, ItemCode ASC';
dmTournamentData.tblScore.First;
```

I only include rows where the round and category match and `Participating` is true. For example, [Reading, round 3](../Results/Reading3.txt) has the following results.

| Position | Item code | Participant | Score | Item name |
| --- | --- | --- | --- | --- |
| 1 | REA11 | Lori Watson | 92% | The Hobbit |
| 2 | REA08 | Barbara Fod | 87% | The Fault in our Stars |
| 3 | REA05 | Cecil Mattos | 86% | A Wrinkle in Time |

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Participant | Position, code, full name, percentage and item name | redResults |
| Results | Text from redResults | Results folder and printer |

### Eliminate participants

[View the screen](#frmmanagetbseliminate) · [Delphi form](../frmManage_u.dfm)

#### Components and variables

| Components | Use |
| --- | --- |
| `pnlTitleElim`, `lblEliminate`, `lblElimInfo`, `lblComplete`, `lblCompleteInfo` | Instructions for elimination and deletion |
| `lblElimItem`, `lblElimRound`, `lblElimCriteria`, `lblDeleteItem` | Category, round, number going through and category to delete |
| `cmbElimItem`, `spnElimRound`, `spnTop` | Select who goes through |
| `cmbDeleteItem` | Choose the completed category separately |
| `pnlbtnEliminate`, `pnlbtnDelete` | Eliminate participants or delete the category's entries |

[`pnlbtnEliminateClick`](../frmManage_u.pas#L536-L637)

```pascal
var
  sItem, sTemp, sThrough : String;
  iRound, iTop, iSize, k, l, iTemp, iBut : Integer;
  arrScore : array[1..1000] of Integer;
  arrUser : array[1..1000] of String;
```

[`pnlbtnDeleteClick`](../frmManage_u.pas#L324-L380)

```pascal
var
sItem : String;
iCount, iBut : Integer;
FScore : TextFile;
```

#### Input and validation

| Input | Source | Type and format | Validation |
| --- | --- | --- | --- |
| sItem | cmbElimItem | String | Select the category for elimination |
| iRound | spnElimRound | Integer, 1–20 | Match LastRoundPart |
| iTop | spnTop | Integer, 1–1000 | Choose how many participants go through |
| arrScore | tblScore | Integer array | Scores for the selected participants |
| arrUser | tblScore | String array | Usernames in the same positions as the scores |
| iSize | Count of matching records | Integer | Stop if zero and check the round |
| sItem | cmbDeleteItem | String | Select a category before deleting |

#### Processing

| Step | How it works | Delphi |
| --- | --- | --- |
| Load both arrays | Collect active entries matching the category and round and mark them inactive. | [Lines 558–582](../frmManage_u.pas#L558-L582) |
| Order the scores | Compare each position with the remaining positions. Swap both scores and usernames when a higher score is found. | [Lines 584–597](../frmManage_u.pas#L584-L597) |
| Determine the winner | If one person goes through, add a winner message to their comments and leave the category closed. | [Lines 599–616](../frmManage_u.pas#L599-L616) |
| Continue the competition | Otherwise mark the top participants active and list who goes through. | [Lines 617–635](../frmManage_u.pas#L617-L635) |
| Count and confirm | Count the entries matching the category prefix before asking for confirmation. | [Lines 324–355](../frmManage_u.pas#L324-L355) |
| Delete and reset | Delete the matching entries from tblScore and reset the category counter to 00. The next code ends in 01. | [Lines 356–380](../frmManage_u.pas#L356-L380) |

```pascal
for k := 1 to iSize - 1 do
  for l := k+1 to iSize do
    begin
      if arrScore[k] < arrScore [l] then
      begin
        iTemp := arrScore[k];
        arrScore[k] := arrScore[l];
        arrScore[l] := iTemp;
        sTemp := arrUser[k];
        arrUser[k] := arrUser[l];
        arrUser[l] := sTemp;
      end;
    end;
```

Once I have the top scores, I use the username at each position to find the corresponding record.

```pascal
if tblScore.Locate('Username',arrUser[k],[]) then
begin
  tblScore.Edit;
  tblScore['Participating'] := True;
  tblScore.Post;
  sThrough := tblScore['Username'] + ', '+sThrough;
end;
```

If only one participant goes through, I leave `Participating` false and add the winner message to their comments. That way the next schedule won’t include them.

The counter reset in [pnlbtnDeleteClick](../frmManage_u.pas#L368-L377) runs after the confirmation block, even if the organiser clicks **No**. Cancelling keeps the entries but can cause the program to reuse an existing item code.

#### Output

| Data | Format | Destination |
| --- | --- | --- |
| Participants going through | List of usernames or a winner message | MessageDlg |
| Deleted entries | Number of records removed | MessageDlg |

### Use cases

The [organiser and participant tables](#task-1b-user-stories-and-acceptance-tests) describe the two roles. The [flow diagram](#task-3-flow-diagram-and-navigation) shows which screens each one uses.

## Extra information

### Databases

See [Database design](#task-2-database-design) for the Access fields, examples and relationship.

### Credits

- Mr Long's [Delphi playlist](https://www.youtube.com/playlist?list=PLxAS51iVMjv8Xl1FfV9GQ2dwhqttUrAT6) helped me with my PAT.
- I used [Delphi Basics](https://www.delphibasics.co.uk/) to learn how to use `MessageDlg`.
- I based the `Encrypt` function on Embarcadero’s article 28325 on password encryption. The original article is no longer online.

### Delphi plugins and external tools

I didn't use any third-party Delphi plugins or external Delphi tools.

### Declaration of authenticity

**Johan Nel · Grade 11 · 16 October 2022**

I hereby declare that the contents of this assessment task are my own original work (except where there is clear acknowledgement and appropriate reference to the work of others) and have not been plagiarised, copied from someone else or previously submitted for assessment by anyone.

### Program documentation

I recommend reading the [application guide](application-guide.md) before using the program. The **Help** buttons also show the instructions for each screen.

[Application guide (PDF)](../IT%20PAT%202022%20Application%20Documentation.pdf) · [Video demonstration](https://youtu.be/EJMGtWttWfw)
