Option A: [have not actually done yet]
* Get CSV directly from Deep Lab Cut

Option B: [current workflow]
* smr files through locoproc.py, save corrected knee joint positions
* run h5_extractor.py
* fix formatting per AutoGaitA, especially note the three columns of labeling at top
* save as CSV

Option C: [not recommended because we are lacking the knee joint & I'm not sure about export settings]
* open smr files in spike2
* optimize all channels on y axis
* export as 'spreadsheet txt' file
    * output sample rate = 200Hz, except I'm thinking perhaps it should be 100Hz because of other issues I have had
    * keep time shift output box checked; keeps first line at 0.0 seconds, this may not be correct
    * both of these settings I'm not as sure about, because when I tried processing the files in AutoGaitA, most of the step cycles were skipped since they did not align correctly
* open in excel/libreoffice calc and save as csv