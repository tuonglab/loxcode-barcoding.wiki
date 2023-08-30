Here are the step-by-step instructions to use LoxCode Barcoding:

1. Download the supplementary files from this link: https://zenodo.org/record/7840235/files/zenodo.zip?download=1 to your development environment or an environment that has a C++ compiler (g++) installed.
2. Unzip the downloaded file and navigate to the unzipped folder `zenodo`, then navigate to the `bulk` folder, and finally navigate to the `loxcode_alignement` folder.
3. Open/Naivgate your terminal at/to that location. The path should be `where_you_unzipped_the_folder/zenodo/bulk/loxcode_alignement`.
4. Run the following command in your terminal: `g++ -I edlib/include loxcode_align.cpp -std=c++1y edlib/src/edlib.cpp -o loxcode_align`. This will create an executable file called `loxcode_align`.
5. Create an output folder. Here we will name the folder `output`.
5. You can now use the `loxcode_align` executable file. For example, if you have a folder called `test_fastq` containing the fastq files (sample_1_R1_001.fastq and sample_1_R2_001.fastq), you can run the following command: `./loxcode_align test_fastq/ R1_001.fastq R2_001.fastq output/`.
6. Navigate to the output folder, and you will see a file named `sample_1_loxcode_counts.csv`. That is your loxcode counts.

I hope this helps! Let me know if you have any further questions. 😊