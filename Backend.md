Endpoints

1. PROGRAMMES DROPDOWN FOR STAG LOAD

Frontend -> fakultaOboru, typ, forma and backend -> programmes
http://localhost:8080/api/data/getProgrammes?fakultaOboru=FPR&typ=Navazující magisterský&forma=Prezenční
fakultaOboru .. "FAU","FFI","FPD","FPR","FSS","FZS"
typ .. "Bakalářský, "Magisterský", "Magisterský navazující"
forma .. 1,2,3
![image](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/fd3006bc-ff4a-4f0d-b994-f3512c3e028a)



2. STAG LOAD

Frontend -> nazevCZ, fakultaOboru, typ, grade, forma -> backend finds oborId, returns -> schedule. If oborId not in mongoDB Subjects call STAG, if yes return data (filter doporucenyRocnik)
http://localhost:8080/api/data/getOborId?nazevCZ=Umělá inteligence&fakultaOboru=FPR&typ=Navazující magisterský&forma=Prezenční&grade=1
![image](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/e23a1b5a-3f93-4790-ba04-07d2f7efd7b1)



3. SINGLE SUBJECTS

Frontend -> zkratka, katedra -> backend returns schedule
http://localhost:8080/api/data/getSubject?zkratka=1INS1&katedra=KKN
![image](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/2f09c681-241f-4ab2-8543-e71668617035)


