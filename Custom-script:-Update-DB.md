**_Updating_**
1. Open the update page: **http:// [  url  ] /update**
2. Find a file loading form.
3. To upload a file you must enter a correct password (which is owned by admins of the service) 
4. The file must be of a certain format:
* **It has a special format**
* It's name must be written in English in Unicode codding
* It's size must be under 99 MB
* It must contain only texts of opinions.
* Each opinion must be separated with a delimeter:
'------------------------------------------------------------------'
* The file must be in cp1251 encoding.
* If your file is of another format you will get an error.
* If your file is bigger than 99 MB you will get an error 413 from nginx 
5. Push the upload button.
6. If your password was wrong the page will remain the same.
7. If a file was of a wrong format you will get an error.
8. If everything goes well you will be redirected to the search page.


**_Some remarks:_**
* We use a password because you can upload a lot of big files, but our system can't work with them at this moment.
* If you use API for loading files you can get an error, because we use a csrf security.
* An update of the base is not a fast operation, so please wait for some time and don't close the page.
* Be careful and report all bugs that you can find :)