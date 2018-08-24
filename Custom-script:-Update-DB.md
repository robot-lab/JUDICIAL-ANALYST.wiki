**_updateing steps_**
1. you can open update main page **http:// [  url  ] /update**
2. you can see on it a file loading form
3. for uploading you must enter a correct password (admins of service know it)
4. you can choose a file of special format:
* **it has a special format**
* it must get in self only judgments text
* an delimiter after each judgment:
'------------------------------------------------------------------'
* the file will be in cp1251 encodeing
* if your file will be in another format you will get an error after its uploading if you write correct password to do it
5. after what you can push a button called upload
6. if your password was wrong your page remains the same
7. if file was in wrong format - there will be a text of error
8. if everything goes well you will be redirect to the search page


**_some remarks:_**
* we use a password because you can upload a lot of big files, but our system can't work with then at this moment
* if you use API for loading you can get an error because we use an csrf security
* the base updating is not a fast operating so please wait some time and don't close ppage
* be careful and report of all bugs that you find :)