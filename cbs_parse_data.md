# Description
This script takes as input your raw data export (in a .csv file) from the CBS admin portal, extracts and calculates hidden score features, and reformats the data into a tidy wideform format with one row per user / timepoint. That is, the resulting data file will contain users' assessments as individual rows and test scores / features as columns. This is the most commonly requested pre-processing step when working with CBS data, because the raw data export is longform (one row per test score) with lots of extraneous data fields and buried data features.

