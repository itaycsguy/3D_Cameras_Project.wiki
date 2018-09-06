# Documentation - Pair Interaction Detector

`What is this project about? We records videos of people at group meeting and monitor the people who they were interacting`

`Why is it important to solve? There are many group meetings that need to detect who the strong or the weak is`

[Download '3D_Project'](https://drive.google.com/file/d/1t9bKqNCGifTsU9xnDGQ7fyCbzjG18PN4/view?usp=sharing)

* Don't change the folders/files order and name anyway!
* The Cameras can work using usb 2.0 and intel GPU only [if you have NVIDIA try to use but you'll need a specific version]

## How To Config?
    * Installation:
        * Into 'Install' folder - Run the file 'Install_Env_Var.bat'
    * Uninstallation:
        * Into 'Cleanup' folder - Run the file 'Uninstall_Env_Var.bat'		
## How To Execute The Application?
    1. Connect four physical cameras [logitech c920 is recommended] to your computer
    2. Execute the script named 'Pair_Interaction_Detector.bat' by double click - you'll see a graphic user interface for handling this application
    3. You have a few buttons to use:
        * 'Start Calibration' : Open four cameras for making the calibration by sitting order [or from cmd: py Runner.py --cal]
        * 'Start RT Recording' : Open four cameras for scene real rime recording [or from cmd: py Runner.py --rtrec]
        * 'Save Output Video' : Save the output. it is including the files - Matches.csv [participate sights,bi-directional sights between participates], Processed_Frames folder that contains processed video recorded frames for next matches analyzing, Video.avi file that contains processed video of last scene [or from cmd: py Runner.py --save]
        * 'Save And Show Output Video' : Performing 'Save Output Video' method and than showing the processed video as a service [or from cmd: py Runner.py --outputsh]
* For more information about the cmd parameters run: py Runner.py --help
## How To Compute Calibration Key-points?
        * Using PoseDetector.py script you can fetch each frames key-points as an application service.
        * run: py PoseDetector.py --help to see all your options

### Example 1 - No Interactions:
![No_Interaction](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/no_one.jpg)
### Example 2 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/pair_down.jpg)
### Example 3 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/pair_left.jpg)
### Example 4 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/pair_right.jpg)
### Example 5 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/pair_up.jpg)
### Example 6 - Two Interactions:
![Two_Interactions](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/stright.jpg)
### Example 7 - Two Interactions:
![Two_Interactions](https://github.com/itaycsguy/3D_Cameras_Project/blob/master/snapshots/pairs_hosrizontal.jpg)

[Video Of Pair Interaction Detector at Group Meeting In Action](https://www.youtube.com/embed/knaY8AsZOH4)

Thanks and have fun!