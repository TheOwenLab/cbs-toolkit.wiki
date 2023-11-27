# Disclaimer

- This application is under construction and the instructions are still incomplete. 
- I'm not convinced that this is the best to do these kinds of analyses. A better approach might be to use the normative data and regression-based approach from [Wild et al. 2022](https://github.com/TheOwenLab/2021-Wild-et-al-COVID-Cognition).
- Use this script at your own risk!
- the CBS Python Docker image `ghcr.io/theowenlab/cbspython:latest` currently has a WORKING version of this script.

# Introduction

This app is intended to be used with data downloaded from the Cambridge
Brain Sciences research (admin) portal. Given data from your research trial,
this program will:

- create custom age-/gender-matched norms for your participants
- calculate z-scores for every test score and feature
- calculate domain scores based on the tests you have (using a conditional-mean
    [method](https://www.sciencedirect.com/science/article/abs/pii/S016974399600007X) to replace missing scores)
- create age-/gender-matched norms for those domain scores, and
- calculate z-scores for the domain scores

The data used for creating norms and calculating the the PCA loadings (used to calculate domain scores) come from [Hampshire et al. 2012](https://www.sciencedirect.com/science/article/pii/S0896627312005843). These data are obviously quite old, and were collecting using an older version of the tasks with different graphics running in a different language. So, there might be unaccounted differences between this legacy dataset and your modern CBS data. See the Disclaimers above!

Nonetheless, this exact method (in fact, this code) has been used in published [studies](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0215203).

# Limitations
1. It only runs from the command line, and there is no user interface.
3. Error messages are not very helpful.
4. Your data has to conform to a specific format (see Instructions 2 & 3).

# Installation
Simply install the [CBS Python Docker image](https://github.com/TheOwenLab/cbs-toolkit/wiki/CBS-Python-(Docker)) and then you can run this script using a `docker run ...` command.

# Help
```shell_session
$ cbs_score_calculator --help

usage: score_calculator [-h] [-n NAME] [-i INPUT_DIRECTORY] [-o OUTPUT_DIRECTORY] [-b [1-100]] [-m [1-1000]] score_data_filename subject_info_filename

CBS Score Calculator

positional arguments:
  score_data_filename   The filename of the .csv that contains subjects' CBS test scores. Must be a raw .csv file exported from CBS.
  subject_info_filename
                        The filename of the .csv that contains subjects' demographic information. The file should contain one row per subject, with their CBS identifer, age, and gender in adjacent columns. Column
                        headers should be 'User', 'Age', 'Gender'. The 'Gender' field should contain only 'Male' or 'Female'.

optional arguments:
  -h, --help            show this help message and exit
  -n NAME, --name NAME  You can provide an optional 'analysis name' or identifier for the set of files created by the score calculator. By default, will use the the score_data_filename. (default: None)
  -i INPUT_DIRECTORY, --input-directory INPUT_DIRECTORY
                        The path where your input data files (required arguments) are found. For best results, should be an absolute path from the root of the filesystem. A value of None indicates the current working
                        directory. (default: None)
  -o OUTPUT_DIRECTORY, --output-directory OUTPUT_DIRECTORY
                        The path where your output data files will be saved. For best results, should be an absolute path from the root of the filesystem. A value of None indicates that files will be saved in the same
                        location as the input files. (default: None)
  -b [1-100], --age-bin-width [1-100]
                        The width of the age bins in years, centred around each subjects' age, for creating age-matched norms. (default: 3)
  -m [1-1000], --min-bin-size [1-1000]
                        The minimum number of data points that must be within each age bin. If there are fewer than this number, then the bin width is increased by 1 year until the minimum number of data points has
                        been reached. (default: 50)
```

# Instructions
1. Obtain a spreadsheet containing all your test scores from the CBS admin interface; that is, a raw .csv export for your CBS trial. Make sure you check the options on the far right to include all the data fields (Include Raw Score, Include Legacy Raw Score, and Include Legacy Raw Data); don't split into multiple files (the fourth checkbox). Don't modify anything in this file by hand, but you can rename it something less cumbersome than the default. You can call it something like `my_scores.csv`.


2. Create another .csv file that has participant data (age, gender, identifier) called something like `my_participants.csv`. Put it in the same folder as your CBS data. In this file, there hould be three columns: i) `user`, ii) `age`, and iii) `gender`. Use EXACTLY these names in the first row, and don't format anything. Don't add empty columns or rows. Just make a simple spreadsheet with three columns and one row header.

    - The `user` column contains the (email) identifier that links each row of the participant data to the CBS data; that is, you should see this ID in the CBS data spreadsheet under User Email.
    - The `age` column contains the participants' ages in years. Don't do anything weird like "21 year old!". Just put the number 21.
    - The `gender` column should contain `Male` or `Female` for each person (row). Don't do anything like add quotation marks. Don't use abbreviations.

    For example:

    | **user**            | **age** | **gender** |
    |---------------------|---------|------------|
    | subj001@mystudy.com | 31      | Female     |
    | subj002@mystudy.com | 78      | Male       |
    | subj003@mystudy.com | 45      | Female     |

3. In your terminal, go to the directory where your two data files are located.

4. If you are using the Docker iamge, run the script like this:
```
# Make sure to replace CBS_DATA.CSV and SUBJECT_INFO.CSV with the actual filenames!
docker run --rm -it -v $PWD:/tmp -w /tmp ghcr.io/theowenlab/cbspython:latest cbs_score_calculator CBS_DATA.CSV SUBJECT_INFO.csv
```

* There are other useful options that you can use to modify the analysis. See `--help` (also shown above).
* Changing the input and output paths using `-i` and `-o` may not work as expected when running this inside Docker, because paths are relative to the running container's point of view. Directories *inside* your present working directory will be fine, but directories above or beside will not work. If this is your use case, a workaround would be to map those folders as volumes to the Docker container (e.g., `-v /mydatadirectory:/data`) then use the mapped folder name as the option for `-i` or `-o`.


# Problems with Step 4?
- Re-check the file names
- Make sure the order of arguments is correct. The first file is your raw CBS scores and the second one should be the subject info.
- Double check the paths
- Triple check that the files named properly and exist in the correct locations
- Quadruple check sure that .csv files are formatted properly

# Success?

If you made it this far, there should be 6 new .csv files in your `cbs_data`
folder:

1. `_raw_scores.csv` has the raw test data re-organized for each participant.
    There is one row for each subject's timepoint (a collection of test plays),
    and one column for each measure / test. Most tests provide multiple outputs,
    so there are more than 12 columns here. For example, Spatial Span gives two
    measures: the `max score` and the `avg_score`.

2. `_matched_norms.csv` contains the normative data, matched on age and gender,
    for each of your participants. You probably won't need to directly use these
    numbers - they are only used to calculated the matched z-scores. Anyway, in
    this spreadsheet there is one row for each of your participants, and the
    corresponding sample size (count), mean, and standard deviation for each
    test output as columns. On the far right (columns DH/DI) you can see what
    ages and gender were included for each subject's matched sample. The age
    bins were three years wide, centred around each subject's age. However,
    I enforced a minimum of 50 data points per matched sample, which means that
    bins had to be wider for older participants (because there is less data for
    older participants in our norms).

3. `_matched_z-scores.csv` contains the age/gender matched z-scores, for each of
    your participants (rows) for each test output (column).

4. `_domain_scores.csv` contains the raw domain scores (STM, Reasoning, and
    Verbal ability) for each of your participants. These are kind of like
    z-scores, but relative to the population (not a matched sample). For
    example, a domain score of 0.0 indicates that subject performed exactly
    average, compared to the population. >0 is better than average, <0 is less
    than average. There is an additional column in this file called "recipe".
    This indicates which particular combination of tests contributed to the
    domain scores for each participant. A recipe of 0 indicates that the domain
    scores are calculated from all 12 tests, whereas other number indicate that
    some tests were missing (and those missing test scores were imputed).

    **Ref:** Nelson, P. R. C., Taylor, P. A., & MacGregor, J. F. (1996). Missing
    data methods in PCA and PLS: Score calculations with incomplete
    observations. Chemometrics and Intelligent Laboratory Systems, 35(1), 45–65.

5. `_matched_domain_score_norms.csv` has the age/gender matched norms for the
    domain scores, for each participants, calculated from scores of the same
    "recipe".

6. `_matched_domain_z-scores.csv` contains the domain scores that have been
    converted into z-scores using the norms from step 5.

# Future plans?
Yes, there are plans to improve this - like make it into a web application.

