### Next Meeting: **~Tuesday, March 28~ Thursday, March 30, 2023 @ 5:30pm, ILC room 221**
 * [Meeting Notes: March 21, 2023](https://github.com/jerdu13/ELEC-390/wiki/Meeting-Notes:-March-21,-2023)

## Task list: Week 10 (Mar 14-20):
* Jeremy: finish script for splitting data into 5sec segments, then shuffling, then dividing to train/test datasets
* Ryan, Louie: Continue working on Step 3 - Visualization
  * Create scripts for the different visualization types (can be general for now, since we don't have all our datasets ready in HDF5 file yet)
* All: Start looking ahead at Step 4 and Step 5 if you have some time, would like to get them at least started before next meeting
  * Hope is that in Week 11 (after next meeting), will be working on Step 6 + 7 (Classifier)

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

Notes:
* make more modular accel vs time script
* Next meeting at 6:30pm next Thursday
* get part 2/3 done
* Work on part 4/5 together, we reviewed it last meeting
* starting next week, want to work on parts 6/7
* set up a word document to start adding info and plots to (Ryan)