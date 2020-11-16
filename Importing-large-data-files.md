If a large amount of data needs to be backfilled, a file can be dropped in the S3 bucket for import, and will be processed along with the usual overnight deliveries of files.

The bucket is called 'es-production-data-amr-data' (and 'es-test-data-amr-data' for test).

The entire file is read into memory during import, so if larger than a month or so, should be split into separate files which will be processed one by one (otherwise the server will grind to a halt and need drastic intervention, like rebooting).

There's a script in the bin directory to split a file into months. Run it like this:

    ./bin/split_huge_banes_file.sh <file.csv>

The output will be a series of files, one per month in each year (you'll need to tweak the list of years to process - set to just 2020 currently).

The script requires a utility called 'dos2unix' to be installed (otherwise for some reason the output files have incorrect line terminations). The utility can be installed with 'brew install dos2unix' (Mac) or 'sudo apt-get install -y dos2unix' (Linux).