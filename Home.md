# Welcome to the GAD (GPS Anomaly Detection) wiki!

## Table of Contents

* [Overview](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview)
* [Models](https://github.com/pluviosilla/Anomaly-Detection/wiki/Models) 
* [Future Work](https://github.com/pluviosilla/Anomaly-Detection/wiki/Future-Work)

## Overview

### GAD Purpose

Develop tools and methodologies that can detect EMI (jamming/spoofing) on GPS/GNSS frequencies captured by sensors available with Pixel 2 phones using emerging Open Geospatial Consortium standards that are of interest to USSOCOM stakeholders.

### Methodology

* Determine patterns that indicate jamming by means of exploratory data analysis (EDA).
* Understand each parameter in the dataset thoroughly and how it relates to the other parameters.
* Prepare data properly, serializing data from diverse sources, identifying outliers and addressing the problem of imbalanced labels
* Examine the “gray areas”, i.e. subsets that show jamming activity (Attack = True) but which don’t coincide with a typical jamming profile (for example, low AGC inputs and high CN0 inputs) 

#### Special Attention to AGC & CN0 Signals

Jamming can provoke a fall in AGC & CN0 levels as the operational amplifier in the cell phone receiver that regulates signal strength attempts to compensate in the presence of a signal power surge. Thus a drop in AGC or CN0 may signify the presence of jamming. However, the AGC in any particular phone can vary for other reasons, such as obstruction by trees, buildings or other obstacles that temporarily inhibit the reception of GPS signals. This suggests that a more reliable indicator of jamming would be the group behavior of clusters of phones. Clusters of phones in proximity to one another tend to have AGC & CN0 levels that track one another fairly closely albeit with a lag or phase difference.

#### Challenges in Using AGC & CN0 as a Metric

How to measure the synchronicity of AGC levels in clusters of phones, given that:
* They may be out of phase
* AGC levels do not have fixed thresholds we can use to measure anomalies, and so we may want to count both small and large drops in AGC provided these changes occur in tandem in multiple phones


