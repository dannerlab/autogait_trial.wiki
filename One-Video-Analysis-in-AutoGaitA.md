AutoGaitA documentation is pretty helpful; here are some points I found helpful + the exact process I used

1. put annotation file (.xlsx) and DLC file(s) (.csv) in a folder
2. cd to AutoGaitA repo, run `python -m AutoGaitA` per AutoGaitA documentation
3. Select AutoGaitA_DLC, if you have Ubuntu it might just be a green line to click on
4. Set sampling rate to 100 fps; I tried 200Hz and it did not correspond with H5 extracted data
5. Advanced cfg -> Customise joints and angles -> make updates -> I am done, update cfg!x2
    - Hindlimb Joints: ToeTip, Metatarsal, Ankle, Knee, Hip, Crest
    - Angle 1: Ankle, Lower Joint: Metatarsal, Upper Joint: Knee
    - Angle 2: Knee, Ankle, Hip
    - Angle 3: Hip, Knee, Crest
    - CAPITALIZATION SENSITIVE
6. One Video -> fill in information -> I am done, pass the info!-> Run!
    - subject number = 303; numeric required, this does not work with gp#m# naming scheme
    - trial number = 1; integer
    - directory location: use absolute path for folder containing desired files (see step 1)
    - name of annotation table: include .xlsx extension 
    - G = JointTracking; anything between E and file extension, hyphen does not need to be included
    - G the second is if you have a beam tracker file. I don't so I left it blank
    - C = _levelwalk; underscore technically optional but used to be required
    - D = Run; watch capitalization
    - E = -6DLC; hyphen technically optional but used to be required
7. Analysis is in the file, should view to see if you like it

![Screenshot from 2024-08-02 14-55-44](https://github.com/user-attachments/assets/080d08f9-c29e-4d76-8175-05f725e53f36)
