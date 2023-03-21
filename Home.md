### Next Meeting: **Tuesday, March 21, 2023 @ 5:30pm, ILC room 224**
 * [Meeting Notes: March 21, 2023](https://github.com/jerdu13/ELEC-390/wiki/Meeting-Notes:-March-21,-2023)

## Task list: Week 9 (Mar 14-20):
* Reformat our individual datasets according to our agreed upon conventions:
  * combine all csv files into one big csv file
  * create two new columns on the far right:
    * second-last column: Header will be "Action"; and value will either be 0 for walking, 1 for jumping
    * last column: Header will be "Placement"; and value will either be 0 for on body, 1 for in hand
* Write our datasets to our groups in the HDF5 file
  * Edit the hdf5.py file, adding lines to import your csv file and then transfer the data to a dataset in your Group
  * ~~Use Pandas to import csv file into a DataFrame~~ Use NumPy to import csv file into a float array
  * ~~Write the DataFrame into a dataset in your Group~~ Write the NumPy array into a dataset in your Group
* Jeremy: learn/create code for shuffling/splitting data, for the train/test datasets
* Ryan, Louie: Begin work on Step 3 - Visualization
  * Decide on what types of visualization are needed and how much
  * Create scripts for the different visualization types (can be general for now, since we don't have all our datasets ready in HDF5 file yet)