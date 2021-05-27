# Face Images

This document explains the basic usage of the Face Images Folder of the Facial Recognition System. Each user has their own folder named the User's ID number. Images are usually numbered and in PNG format.(though face recognition training also accepts jpg, most of the program only works with png not that it's a limitation but it's just easier since some old code only took png into account and it would take time adding jpg everywhere). The default format is PNG because it compresses the image without losing any of the original information (lossless) unlike jpg which is lossy. This is because artefacts from lossy compression may affect the face recognition training.

The location of the folder is 'rsc > Face Images' relative to the face recognition systems folder path on the machine.

## Contents

*   [1. Take Photo](#TakePhoto)
*   [2. Import Image](#ImportImage)
*   [3. Delete Image](#DeleteImage)
*   [4. Delete User](#DeleteUser)

* * *

## <span id="TakePhoto">1.Take Photo</span>

* * *

Takes new photos of the User and adds to their Face Image Folder

#### Basic Usage:

Select User by UserID

Input Number of Images to be taken

Note* make sure the current machine has a webcam

Note* you can do this task by hand in the 'Face Images' folder under 'rsc' and just take photos using any camera, number them(optional but preferred) and copy-paste to the relevant User's folder using file explorer.

* * *

## <span id="ImportImage">2.Import Image</span>

* * *

Allows the Admin to import images from elsewhere on the machine. Selected images will be copied and converted (using ImageMagick®) to png. Please note the quality of images, try to avoid lossy compression images or bad quality lossless images where possible.

#### Basic Usage:

Select UserID

Select Images

Note* you can also do this task by hand in the 'Face Images' folder under 'rsc' and just copy and paste the images to the relevant User using file explorer. It is up to you whether to convert them but please note that the face recognition trainer only works with jpg and png files and the majority of the program only works with png files.

* * *

## <span id="DeleteImage">3.Delete Image</span>

* * *

Opens a 'Delete Image' Dialog that allows the Admin to select and delete images from a list. An image preview is show on the top right.

#### Basic Usage:

Select Image and press the Discard button

Note* this can be done by hand in the 'Face Images' folder under 'rsc' using file explorer.

* * *

## <span id="DeleteUser">4.Delete User</span>

* * *

Allows the Admin to select a User and delete all their Images and their User Folder in Face Images. This is useful in case the Admin would like to update the User's Face Images from scratch by deleting them all and adding new ones. There is also an option to delete all Users that are not in the Postgre database, these could be old Users that have enrolled but have left the company.

#### Basic Usage:

Select a User or Select 'All Users not in Database'

Note* This can be done by hand in the 'Face Images' folder under 'rsc' using File explorer and deleting User folders.

Note* the DELETE option in the Manage GUI under Edit>Database only deletes the enrolled User from the PostgresSQL database. Images for that User is dealt with using this option. This is in case the images need to be saved/used later so it's not done automatically.

* * *

<footer>

[Manage](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Manage) | [Monitor](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Monitor) | [Enrol](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Enrol) | [Security](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Security) | [Face Images](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Face-Images) | [Postgre](https://github.com/J3B60/Facial-Recognition-Final-Project/wiki/Postgre)

By Milan Lacmanovic - University of Reading

</footer>