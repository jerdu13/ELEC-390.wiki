### Next Meeting: **Tuesday, April 11, 2023 @ 2:30pm, ILC room 221**


## Task list: Week 12 (Apr 6-11):
Jeremy: 
* Finish script for splitting data into 5sec segments, then shuffling, then dividing to train/test datasets
* Start working on Step 5 - Feature extraction (taking feature from 5-second windows)
* Comfortable taking lead on desktop app (Step 7) 

Ryan: 
* Finish Step 3 - Visualization (metadata, accel vs. time plots) 
* Work on Step 4 - Pre-processing (i.e., make script(s) to normalize csv files)
* Create + start adding to our report document for stuff we've already done

Louie: 
* Finish Step 3 - Visualization (bar graph comparing max/min acceleration values)
* Start working on Step 6 - Creating classifier (390 Lab 6 + lecture notes are a good starting point)

All:
* If not done yet:
  * Reformat our individual datasets according to our agreed upon conventions:
    * combine all csv files into one big csv file
    * create two new columns on the far right:
      * second-last column: Header will be "Action"; and value will either be 0 for walking, 1 for jumping
      * last column: Header will be "Placement"; and value will either be 0 for on body, 1 for in hand
  * Write our datasets to our groups in the HDF5 file
    * Edit the hdf5.py file, adding lines to import your csv file and then transfer the data to a dataset in your Group
    * Use NumPy to import csv file into a float array
    * Write the NumPy array into a dataset in your Group

## Project Progress:
* Step 1 ✔️
* Step 2 ➖ (in progress, have the individual datasets stored but just need the split/shuffled Train and Test)
* Step 3 ➖ (in progress, have only 2 more visualization scripts to make)
* Step 4 ✖️ (working on this week)
* Step 5 ✖️ (working on this week)
* Step 6 ✖️ (working on this week)
* Step 7 ✖️
* Step 8 ✖️
* Step 9 ✖️ (working on this week)


