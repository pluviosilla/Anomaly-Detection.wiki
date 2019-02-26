Welcome to the GAD (GPS Anomaly Detection) wiki!

# Table of Conents

* [Models](https://github.com/pluviosilla/Anomaly-Detection/wiki/Models) 
* [Future Work](https://github.com/pluviosilla/Anomaly-Detection/wiki/Future-Work)

## Overview

### GAD Purpose

Develop tools and methodologies that help the warfighter identify zones where GPS signals have not been compromised by jamming activity. 

**Methodology**:

* Determine patterns that indicate jamming by means of exploratory data analysis (EDA).
* Understand each parameter in the dataset thoroughly and how it relates to the other parameters.
* Identify outliers 
* Examine the “gray areas”, i.e. subsets that show jamming activity (Attack = True) but which don’t coincide with a typical jamming profile (for example, low AGC inputs and high CN0 inputs) 

### Special Attention to AGC & CN0 Signals

Jamming can provoke a fall in AGC & CN0 levels as the operational amplifier that regulates signal strength attempts to compensate in the presence of signal power surge. Thus a drop in AGC or CN0 may signify the presence of jamming. However, the AGC in any particular phone can vary for other reasons, such as obstacles that temporarily obstruct the reception of GPS signals. This suggests that a more reliable indicator of jamming would be the group behavior of clusters of phones. Clusters of phones in proximity to one another tend to have AGC & CN0 levels that track one another fairly closely albeit with a lag or phase difference.

Challenges in Using AGC & CN0 as a Metric
How to measure the synchronicity of AGC levels in clusters of phones, given that:
•	They may be out of phase
•	AGC levels do not have fixed thresholds we can use to measure anomalies, and so we may want to count both small and large drops in AGC provided these changes occur in multiple phones
Model exploration:
Our team is tackling this problem with two different approaches to see which works best:
1.	Random Forest ML that makes predictions based on all available inputs except AGC & CN0
2.	A signal analysis approach that feeds cross correlation data into an LSTM
I was assigned (2).
Anomaly Detection Using an LSTM Front-Loaded with Cross Correlation Data from AGC & CN0 Signals
•	I sorted the data into 106 separate phone signals and serialized it using a "local time stamp" gathered by SOFWERX engineers
•	At every time slice, I calculate the cross correlation matrix (CCM) for all signals on some predetermined window of time slices
•	I flatten the CCM and append it to the signal data at the end of each window
•	I then mold the data to make it into a suitable input for an LSTM, establishing some predetermined input time sequence. Thus in this model, there are two separate time windows: (1) the cross-correlation performed on a previous window of time slices (initially 20) and (2) the LSTM input time sequence if time slices (initially 10).
•	I then feed the data into an LSTM 
