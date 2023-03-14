# Team Updates
_Everyone provides short update on work done since last meeting._

# Meeting Topics
...

# Questions, Comments, Concerns
_Discuss current/future issues related to project, good methods for completing work, feedback, etc._
* operate on main hdf5 creating file, so will remake file every time

* Combining csv files into one for individual dataset groups in HDF5 file
* Method for transferring csv files into hdf5 "dataset" format -> use NumPy?
* **Adding new 'Label' column in csv file**
  * Do we want this column to be numeric (i.e., 0 for walking, 1 for jumping) OR string (i.e., 'walk', 'jump')
  * have to ensure we label the segments accurately
  * we should probably add a md or txt file somewhere to document what specific actions are being done at which time/row (e.g., walking with phone in hand vs. walking with phone in pocket)
    * so we have some documentation if the data causes issues for our classifier and stuff down the line
* How to deal with first column (Time) in csv files? 
  * e.g., I (Ryan) did 10-second csv files
  * Should we worry about it or will we never use the exact time? -> so long as we assume each new row is a specified time interval apart (for plots, calculating accel/velocity, tracking an action over several seconds)


# Next Steps (Week 9)
* Add individual datasets to HDF5 file (_single_ CSVs inside each folder, with new label column on far right)
* read up here: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html or wait until they cover how to efficiently shuffle/split the data in lecture (apparently soon), so that we can store datasets in our Train/Test folders
* Start considering Step 3 -> how we want to visualize our data (what kinds of visualization, for what data, and how much)

* Everyone add their individual datasets to HDF5
* one person work on shuffling/splitting data for train/test datasets
* two people work on Step 3 -> deciding what types of visualization, how much, then creating scripts to get plots

# Notes
* add 2 new columns to csv files, second last is 0 for walk, 1 for jump, last column is 0 for body, 1 for hand
* Time column (1st) not relevant for our use

