## Input Data

The data used for training our AI was gathered from the [Daily Racing Form](drf.com) website, using their formulator webapp to export data in csv format.  We exported in single-file format, giving us a good number of files in the form `[PLACE][Date]_sf.csv`, (e.g. `PRX170503_sf.csv`).  

These files were organized into folders of tracks (e.g. `PRX`), subfolders of dates (e.g. `170503`), where any relevant files were placed by a bash script that sorts files placed into `data/unsorted`.  The data was located in a shared folder on Hamilton's CS server Gemini, at `/opt/summer17/data`.  A symbolic link in the git repo reflects this.

## Labels

However, the data exported from DRF's formulator did not include labels. This information could not be exported easily, so a significant portion of time was dedicated to downloading individual race's result PDFs, which were then converted to CSV files through a script that made use of multiple services to detect the table in the PDF, and parse the information there into a CSV for use with our AI.  These files were sorted into the appropriate folders in `data/` as well.  

The labels we acquired included the place each horse came in, their time, and their assigned [Beyer Speed Figure (BSF)](https://en.wikipedia.org/wiki/Beyer_Speed_Figure) for the race.  As the times and BSFs were downloaded separately, the two labels were placed in separate files of the format `[PLACE][Date]_lt.csv` and `[PLACE][Date]_lb.csv` for times and Beyer Figures respectively, (e.g. `PRX170503_lt.csv`).

## Compilation

Once the labels and input data were collected in `data/`, a script (`compile_data.py`) was written to compile the data into two files, `data.csv` and `LABELS.data.csv` (NOTE: the filename `data.csv` is the default, and can be changed in the config file, `config.yml`).

### Labels

This was done by scraping the data folder and first searching for the label files in `create_labels()`.  The script iterates through each directory and subdirectory, looking for filenames that end with `lt.csv`, the label file containing horses' finishing times.  The decision to single out these files rather than the `*lb.csv` files was arbitrary.  

Once one of these files was found, then a separate function is called on the filename, `writeLabelInfo()`.  This function gathers the data from the label file it was passed, and also locates another file with the same name, but ending in `lb.csv`.  The horses' BSFs are then gathered from that file as well.  

The BSFs, Times, and Ranks are written to `LABELS.data.csv`, as well as identifying info such as the location, date, race number, and horses' names.  Once the labels file has been written, the end result is a CSV file shaped approximately 7 columns by 27k rows.

### Input Data

The script then uses this newly generated labels file to search for the necessary input data. By searching using strictly information found in the labels file, we don't gather any data that happens to be missing a label, and we also write data to the file in the correct order. 

Using the identifying information in the label file (Location and Date), we can find the `sf.csv` file that contains the data we're looking for.  The script then iterates through the file, searching for the row that matches the race number and horse name.  Upon finding the correct row of data, it is then written to `data.csv` and we move onto the next label.

Occasionally (~800 instances of 27,000 labels) none of the horse names in a certain race will match the given name.  This was nearly always due to imperfect PDF to CSV conversion, adding odd unicode characters to the horses name in the labels file.  To circumvent this, we check each of the horses names against the one we're searching for, and compare how similar they are.  If a horses name is within a threshold of similarity (>80% of characters in the possible name are in the label's name as well), then we assume that is the correct name, and adjust accordingly.  

After retrieving the input data, the end result is a large `data.csv` file, with approximately 1,000 columns and 27,000 rows of information.