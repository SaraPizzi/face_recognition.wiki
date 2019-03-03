## Init
Set correct path in `path.txt` in > `face_recognition/Application/path.txt`.
## Create your own gallery
Run `GUI4matrix.py`, save to folder > `face_recognition/Dataset/Image` the image of subject that you want to enrolled in the gallery

![Load Image](https://github.com/SaraPizzi/face_recognition/blob/master/Wiki/img1.JPG)

Press `load` to see the preview of image

![Store Image](https://github.com/SaraPizzi/face_recognition/blob/master/Wiki/img2.JPG)

Insert name of id and press `store` to compute features extraction and saving the vector into the gallery

**The gallery must contains at least 2 ids!**
***
_Take care about size of_ `id.txt` _and_ `gallery.txt`_, wrong match causes exception during recognition_.
***
## Start your Application
After filling your gallery, save your videos into > `./face_recognition/Media`, then run `start_application.py`.