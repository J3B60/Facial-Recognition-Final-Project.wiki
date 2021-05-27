# Manage GUI

The Manage Program brings together SQL, File Explorer and other functionality into a single program for easier management of the facial recognition system. This program is password protected requiring the user to have Access Level 4.

The main text window (text browser) operates as a console of sorts that outputs the results of executing certain tasks.

Note: Nothing is typed into the main text window. It only serves as an output. Functions are performed using the top menu bar.

The top menu bar has a number of different operations it can perform on the system.

## Contents

* [1\. File](#File)
    - [1.1 Save As...](#SaveAs)
    - [1.2 Run > .sqlFile](#RunFile)
    - [1.3 Export](#Export)
    - [1.4 Backup](#Backup)
    - [1.3 Exit](#Exit)
* [2\. Edit](#Edit)
    - [2.1 Database](#Database)
    - [2.1.1 INSERT](#INSERT)
    - [2.1.1 DELETE](#DELETE)
    - [2.1.1 UPDATE](#UPDATE)
    - [2.2 Camera](#Camera)
    - [2.2.1 Add](#TakePhotos)
    - [2.2.2 Delete](#ImportImg)
    - [2.2.3 Delete Image](#DelImg)
    - [2.2.4 Delete User](#DelUsr)
* [3\. View](#View)
    - [3.1 Table](#Table)
    - [3.2 Images](#ViewImages)
    - [3.2 Clear](#ViewClear)
* [4\. Run](#Run)
    - [4.1 Recognition Training](#RecogTrain)
* [5\. Settings](#Settings)
* [6\. Tools](#Tools)
* [7\. Help](#Help)
    - [7.1 Help](#Help2)
    - [7.2 About](#About)

* * *

## <span id="File">1\. File</span>

* * *

#### <span id="SaveAs">1.1 Save As...</span>

Save the Text in the main window into a selected location as a file.

#### <span id="RunFile">1.2 Run >.sqlFile</span>

Select an SQL file and execute the SQL statement on the Postgre server.

#### <span id="Export">1.3 Export</span>

The user is presented with a dialog that allows the user to select which table in the database to export. Then a file dialog opens allowing the user to select the location of the exported file. The database table is then exported to a csv file in that requested location.

#### <span id="Backup">1.4 Backup</span>

This option allows the user to backup the Face Images folder. The user is shown a warning message that the operation may take a long time and that the program will become non-operational until the backup has finished. The resulting backup 7zip file is located in the backups folder of the program, named [DD-MM-YYYY HH-MM-SS]Face Images - Backup.7z. Once the operation is completed the program can continue functioning as normal.

#### <span id="Exit">1.5 Exit</span>

Stop and exit the program.

* * *

## <span id="Edit">2\. Edit</span>

* * *

This program can edit both the Postgre databases or the image files associated with the facial recognition system.

Note, the program only provides convenience and these tasks can all be done manually by either using pgAdmin4/Postgre console or modifying "Face Images" manually.

#### <span id="Database">2.1 Database</span>

More information on the Postgre Databases can be found ([here](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Postgre)).

#### <span id="INSERT">2.1.1 INSERT</span>

First, opens a dialog that allows the user to select a table to operate on. Then opens a text input dialog allowing the user to input the table records parameters. Once the OK button is clicked then the input is checked to see whether it matches the tables columns. If the match is successful then the entry is added into the database, if not then the INSERT is cancelled.

#### <span id="DELETE">2.1.2 DELETE</span>

First, opens a dialog that allows the user to select a table to operate on. Then opens a text input dialog allowing the user to input an SQL WHERE condition. Once the OK button is clicked and the condition is satisfied, the operation is performed, if not the DELETE is cancelled.

#### <span id="UPDATE">2.1.3 UPDATE</span>

First, opens a dialog that allows the user to select the table to operate on. Then opens a text input dialog allowing the user in input both an SQL SET and WHERE statement. Once the OK button is clicked the WHERE condition is checked and if the SET is valid then the operation is performed on the database, otherwise the UPDATE is cancelled.

#### <span id="Images">2.2 Images</span>

More information on Face Images can be found ([here](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Face-Images))

#### <span id="TakePhotos">2.2.1 Take Photos</span>

The user is presented with a dialog asking how many photos they wish to take. Next the user can select which user's folder the new photos will be added to. Then the photos are taken and saved.

#### <span id="ImportImg">2.2.2 Import Images</span>

The user is presented with a warning that the program will be non-operational until the import process has been completed. The user is then presented with a dialog allowing them to choose which user to import the images for. Upon selecting a user, a file dialog is shown allowing the user to select multiple files, of different file types. The file types support for the import are available in the Image Magick documentation.

#### <span id="DelImg">2.2.3 Delete Images</span>

The user is shown a dialog with an image preview and a list of all face images with their corresponding file path, including user ID. A discard button discards the currently selected image from the Face Images folder.

#### <span id="DelUsr">2.2.4 Delete User</span>

The user is shown a dialog with a list of users. These users correspond to the users in the Face Images folder. The user can select a user from the list and delete their folder from Face Images. This removes all the user's images. Another option is to delete all users in Face Images folder that are not in the Postgres database, this syncs up the folder and database.

* * *

## <span id="View">3\. View</span>

* * *

#### <span id="Table">3.1 Table</span>

The user is presented with a dialog which allows them to select a database table. When the OK button is clicked, the tables contents is shown in the programs main text window.

#### <span id="ViewImages">3.1 Images</span>

When clicked, the contents of the Face Images folder is printed, this includes the user's ID and the Image name/path.

#### <span id="ViewClear">3.1 Clear</span>

When clicked, the programs main text window is cleared.

* * *

## <span id="Run">4\. Run</span>

* * *

#### <span id="RecogTrain">4.1 Recognition Training</span>

The program runs the facial recognition training process. This is the same process as the enrol GUI however there are no dialogues, no addition of users just the training and output of the trainner.yml file.

* * *

## <span id="Settings">5\. Settings</span>

* * *

N/A for now, settings can be manually edited from the config folder and editing the .ini files using a text editor.

* * *

## <span id="Tools">6\. Tools</span>

* * *

Provides quick access to the other gui's of the facial recognition system. (See bottom of page for links to other programs)

* * *

## <span id="Help">7\. Help</span>

* * *

#### <span id="Help2">7.1 Help</span>

Opens this Manage.html file you are reading

#### <span id="About">7.2 About</span>

Opens the About File corresponding to this GUI.

* * *

<footer>

[Manage](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Manage) | [Monitor](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Monitor) | [Enrol](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Enrol) | [Security](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Security) | [Face Images](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Face-Images) | [Postgre](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Postgre)

By Milan Lacmanovic - University of Reading

</footer>