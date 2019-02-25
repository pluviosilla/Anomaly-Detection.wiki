# The Code

I can’t get the most recent version of the notebook to render on Github, so I uploaded it to the TORGI jupyterhub here.


# The Model

First, a quick review of the model I’m using. We want to capture time structure in 106 partially correlated phone signals without knowing exactly which signals are correlated or exactly when they are correlated. Here’s how I tackle the problem: 

* Cross correlation matrix (CCM): To locate and measure correlation at any particular moment in time, I look ahead 100 time stamps and take the cross correlation matrix of all 106 signals. I then flatten the CCM, append it to the signal values and repeat the process for each time stamp.
* LSTM: I then shape the data for input to an LSTM. This involves yet another look ahead, but this time, I’m collecting the next 100 CCMs. Thus I create a moving window of 100 CCMs (concatenated with signals) and pass these windows into the LSTM instructing the LSTM to treat the CCMs within the window as a “time sequence”.

## Memory Problems with this Model 

This model ought to be able to capture a lot of time structure, but its downside is that it is extremely greedy for memory resource. For example, if I take 5,000 records from the TORGI dataset on one of the days where jamming occurred, then for each record, I get:

* a CCM with dimensions: 106 X 106 ~ 10,000 floating point values
* an LSTM time sequence of 100 CCMs ~ 1MB floating point values
* 5,000 records X 1M = 5 billion floating point values, and since float values ~ 4 bytes
* Final file size: 20GB 

For 5,000 records, I get a 20GB file.

This is why I’ve devoted more time in the last 2 weeks to wrestling with memory management problems than any other aspect of the project. Without the proper precautions, memory errors occur constantly, the jupyter kernel dies and in PyCharm one gets SIGKILL 9 exceptions.

## Solution to memory problems

* Alternatives to Pickle: First step was to abandon Pickle in favor of alternative data storage tools. Pickle recognizes almost any python data structure, and that is hugely convenient if you need to store 3D lists that are shaped just right for serve as input to a Keras LSTM. But Pickle cannot handle really huge files. Initially, I tried and abandoned HDF5, because it couldn’t handle arrays with more than 2,000 columns (mine have over 10,000). Then I tried Dill and PyArrow. In the end, I came back around to HDF5 when I discovered that you can get around the column limitation by used fixed-size arrays and the HDF5 dataset and chunking features. 
* Data generators: Huge files simply won’t fit in memory, so in addition to finding the right storage tool, I needed to find a way to feed input into Keras without loading all of it at once. Fortunately, Keras allows you to use a python data generator in place of a file as input. I wrote a data generator that reads data from an HDF5 dataset in batch-size chunks and supplies them to the Keras LSTM.
* Bad information on internet: None of the Keras data generator examples I found on the internet were working for me. I was starting to wonder if this feature worked at all. 3 undocumented tricks finally gave me good results: (1) encase the for loop with the usual yield statement in another outer while True loop, to ensure that the generator loops indefinitely. (2) close and reopen the HDF5 dataset at the top of the while loop, and most critically of all (3) set the max queue size of Keras fit_generator() to 1!!!

# Work flow

Here’s a summary of the work flow required to build the LSTM model described above:
1.	Extract Data on TORGI
    * Table join on jupyterhub to merge AGC, CN0 and local timestamp info
    * Generate CSV file
2.	Build Sqlite Data Base
    * Read CSV file and load into sqlite db in chunks to avoid using enormous CSV files and make data more accessible
3.	Clean Data
    * Load dataframe, change time stamps to 64 bit integers
    * Sort data by local time
    * Reindex dataframe
    * Remove NaN Values from Attack Column
4.	Data Wrangling
    * Limit Data to Days with Jamming
    * Create SVID Columns, one for each AGC & CN0 signal
    * Normalize Signal Data
    * Generate files with different sampling rates (because memory is a huge problem).
5.	Number Crunching and More Data Wrangling
    * Select various lookahead time windows in which to do Cross Correlation
    * Calculate normalized Cross Correlation Matrix (CCM)
    * Flatten CCM and append to each row in separate column
6.	Shape SigCCM Data for LSTM Input (i.e. more Data Wrangling)
    * In addition to the CCM time window, create time sequence windows for the LSTM
    * Wrangle data, converting column with CCMs into a column of nested sequences of CCMs of predetermined length. With 5,000 records of jamming data, this produces a huge 20GB file
7.	Store LSTM-Ready Data in HDF5 for Use by Data Generators
8.	Create Data Generator that can feed chunks of the 20GB file into Keras, batch by batch
9.	Define various LSTM models

# Results

Here are the configurations I have attempted so far:

* Data: Sampled Data at Every 12 Timestamps 
ML Classifier: LSTM, 100 Epochs

![Sample Rate, Every 12 Steps, 100 Epochs](https://github.com/pluviosilla/Anomaly-Detection/blob/master/images/Step%2012%20100%20Epochs.png)

* Data: First 5,000 Records on Day Where Jamming Occurred
ML Classifier: LSTM, 100 Epochs 

![First 5,000 Records, 100 Epochs](https://github.com/pluviosilla/Anomaly-Detection/blob/master/images/First%205000%20Records%20100%20Epochs.png)

* Data: Sampled Data at Every 12 Timestamps 
ML Classifier: Stacked LSTM, 10 Epochs 

![Stacked LSTM, 10 Epochs](https://github.com/pluviosilla/Anomaly-Detection/blob/master/images/Step%2012%2C%20Stacked%20LSTM%2C%2010%20Epochs.png)

# Conclusions

Stacked LSTMs give better results with only 10 epochs of training than the single LSTM does with 100 epochs of training. The stacked LSTM transmits state across batches. This might allow it to capture more time structure.

## Concerns

I am concerned that the dataset might be imbalanced in favor of data recorded when jamming was present (i.e. Attack = True). If that is the case we need a metric that measures specificity as well as sensitivity. 

Question: if such data imbalance exists, how would that affect the ROC-AUC scores? I assume that ROC-AUC scores measure specificity implicitly. But does ROC-AUC do a good job of measuring specificity when the data is imbalanced?
 
I’ve spent so much time dealing with memory problems I haven’t been able to give as much thought to the model and the metrics as I would like.

NOTE to anyone bothering to read this: please feel free to offer criticism of my metrics.

## Future work

I sense that the devil is in the details. Any of the following might bear fruit:
* Checking the dataset for imbalance and discussing the implications of that as a team
* Trying different optimizers
* Discussing why my model does not produce consistent ROC-AUC measures.
* Looking at the data to determine whether we are choosing the right time stamps to train on and the right time stamps to test on. Discuss this as a team. 

Using CCM data with Hao’s model

One possible line of attack would be to take the CCM data that I’ve generated and feed it into Hao’s algorithm. Since Hao’s algorithm is not an LSTM and he does not need the time sequences, I can supply him with datasets that are smaller than the ones I have been using. Without the LSTM timestamps, the 5,000 record dataset would be 200 MB instead of 20GB. That’s still very large, of course. The file with data sampled every 12th time stamp would be about 17 MB.

In his first iteration, Hao used all the data in the table. With the data I have, he can see what sort of result he gets with nothing but AGC and CN0 signals that have been augmented with cross correlation data.

