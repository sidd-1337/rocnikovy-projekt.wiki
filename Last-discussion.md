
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

Create a new database Subjects which will store subjects for a certain programmes.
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


* Endpoints

Let us create endpoints for frontend, lets start with this.. first, frontend will give me information about these attributes: faculty, type of study, form of study, grade, school year, programme, I will get the data and browse the mongoDB database Programmes and when all the attributes match with the json file I will get the oborId and with the obor Id I search My Subjects database, when it is there I return all the Json files to frontend, when not I call stag and fill in the database and return the data to frontend
1) Frontend -> faculty, type of study, form of study, grade, school year and backend -> programme
2) Frontend -> faculty, type of study, form of study, grade, school year, programme -> backend finds oborId, returns -> schedule.
If oborId not in mongoDB Subjects call STAG, if yes return JSON (filter to doporucenyRocnik)
3) Subjects.


Second endpoint, it will work like this: from Frontend I will get this information nazevCZ, fakultaOboru, typ, forma. First I need to get oborId from my database  Programmes (when all atributes nazevCZ, fakultaOboru, typ, forma match), then I will ask if there is any item in database Subjects with oborId that maches, 1) if not, I will call this    public CommandLineRunner run(SubjectsService subjectsService) {
        return args -> {
            // Call fetchDataAndSave with the desired parameters
            subjectsService.fetchDataAndSave(oborId, semester);
        }; the function is implemented, it works, semester will be static "LS" then for each item in the database Subjects where oborId = oborId, I will get zkratka and katedra attributes, then I will call for each this   /*@Bean
    public CommandLineRunner run(TempSubjectsService tempSubjectsService) {
        return args -> {
            // Call fetchDataAndSave with the desired parameters
            tempSubjectsService.fetchDataAndSave(katedra, zkratka);
        };
    //} I will then return all the files