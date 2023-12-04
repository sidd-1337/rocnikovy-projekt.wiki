
* Backend - Frontend discussion


First I need to create a database in MongoDB called - _Programmes_. 
I need to fill the database Programmes with JSON files, in order to do that I call 
requests.get(f'https://wsstag.osu.cz/ws/services/rest2/programy/getOboryQRAMInfo?outputFormat=JSON&fakulta={faculty}&rok={year}&pouzePlatne=true')

Faculty can be this ["FAU","FFI","FPD","FPR","FSS","FZS"] and year is a constant "2023/2024"
that's it. 

---------------------------------
Create a database _TempSubjects_
For separate subjects:
The faculties are  ["FAU","FFI","FPD","FPR","FSS","FZS"], 
It is necessary to know all the departments. Deparments are .................
year 2023

---------------------------------
Frontend is in React 
we are building a website where a person can spend less time creating the timetable by loading subjects from STAG - insert faculty, Type of study (master's, bachelor's), Form of study (combined, full-time), grade (1,2,3.. ), school year (2023/2024), semester (LS,ZS), programme (Information systems, ..).

These six things are a drop down menu:
Faculty can be anything from ["FAU","FFI","FPD","FPR","FSS","FZS"] (frontend). 
Type of study 'typ' can be anything from unique faculty type ["Bakalářský, "Magisterský", "Magisterský navazující"] (frontend)
Form of study (frontend)
Grade depends on the programme type (frontend - "Bakalářský": 1-3, .. )
School year is only one 2023/2024 (frontend)
Semester (frontend "LS","ZS")
Programme we know the faculty and the type and the year (the Programmmes database - nazevCZ, nazevEN)

The student then clicks on confirm and the data will be sent to backend.

Create a new database _TempTimetable_ which will store data temporarily.
Frontend sends requests to the backend, when it sends a particular request to get data, I first check the mongoDB TempTimetable. If it already has the data, I send the JSON file from mongoDB, 
if not:

From database Programmes the ID "oborIdno" of the programme is found e.g. "3071"
I send the request like this:

requests.get(f'https://wsstag.osu.cz/ws/services/rest2/predmety/getPredmetyByObor?oborIdno={oborIdno}&rok={year}&outputFormat=JSON'), year is 2023

Then we call for each subject this
requests.get(f'https://wsstag.osu.cz/ws/services/rest2/rozvrhy/getRozvrhoveAkce?zkrPredm={zkratka}&pracoviste={katedra}&rokVarianty={year}&outputFormat=JSON')
and we store it in TempTimetable. 

From there we want to get the timetable of subjects where doporucenyRocnik = "grade" and doporuceny semeter = "semester". This filtered file is sent to frontend - then the client chooses (frontend).
Necessary to have - The names of the subjects, tyden, typHodiny, den,hodinaOd,hodinaDo,budova,mistnost,vsichniUciteleJmenaTituly will go to frontend.

---------------------------------------------------------
Separate subjects - Tempsubjects
Check the DB, if not there:
response = requests.get(f'https://wsstag.osu.cz/ws/services/rest2/rozvrhy/getRozvrhoveAkce?zkrPredm={zkratka}&pracoviste={katedra}&rokVarianty={year}&outputFormat=JSON')
saves into TempSubjects returns json to frontend

---------------------------------------------------------------
For all temporary data we need to add a timestamp Date Created.
---------------------------------------------------------------

* Backend Steps:
Create MongoDB Databases:

Create the "Programmes" database.
Create the "TempSubjects" database.
Create the "TempTimetable" database.
Fetch Data and Populate "Programmes" Database:

Fetch data from the STAG API for each faculty and year using requests.get.
Insert the obtained JSON data into the "Programmes" database.
Handle Requests from Frontend:

Set up endpoints in your Spring Boot application to handle requests from the frontend.
Define an endpoint to receive the initial data when the student clicks "confirm."
Check "TempTimetable" Database:

When receiving a request, check the "TempTimetable" database.
If data is found, send the JSON file from the database to the frontend.
Retrieve and Store Timetable Data:

If data is not found in "TempTimetable," fetch data for each subject using the appropriate API.
Store the obtained data in the "TempTimetable" database.
Filter Timetable Data:

Retrieve the timetable of subjects based on the selected grade and semester.
Filter the data based on doporucenyRocnik and doporucenySemester.
Send the filtered data to the frontend.
Handle Separate Subjects - TempSubjects:

Check the "TempSubjects" database for the subject.
If not found, fetch data from the STAG API for the specific subject.
Save the obtained data into the "TempSubjects" database.
Return the JSON data to the frontend.
