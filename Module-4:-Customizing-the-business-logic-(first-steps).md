# Objectives

In this module, you add a data transformation to your ITE application. Remember that the application, which you created by now, reads CSV files and writes the data into output files, without transforming the records. You discuss the requirements of the processing logic and learn how to add extra attributes for the results of the transformation. You learn how to implement a business logic that applies the same rules to each incoming record.

At the end of this module, you have a scalable Streams application that processes Call Detail Records (CDRs) for SMS and voice calls, which are stored in files with comma-separated values (CSV files). It performs some simple data transformations, and writes the results into output files.


After completing this module you should be able to:

* Definine a schema extension for business logic results
* Customize the transformer to implement the needed record-by-record business-logic


# Prerequisites

You completed [module 3](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-3:-Customizing-for-input-files-in-CSV-format), which guided you through the customizing for input files in CSV format of a TEDA-based sample mediation application.

# Concepts

## Requirements for the Business Logic

The business logic processes the files by applying the following logic:

* Split the CallReferenceTime value having the ssmmhhDDMMYYCC format, into date and time with the formats CCYY-MM-DD and hh:mm:ss and store the parts in the callStartDate and callStartTime SPL attributes.
* Remove trailing ‘F’ characters from CalledNumber and CallingNumber. 'F’ is used as a filler digit in [Telephony Binary Coded Decimals (TBCD)](https://en.wikipedia.org/wiki/Binary-coded_decimal) formatted address strings to get an even number of digits.
* Convert the CallingImsi and CalledImsi attributes from TBCD format to a readable format.


**The CSV output files**

The output files contain the following attributes:
* The modified input attributes
* The callStartDate and callStartTime attributes, which are derived from the CallReferenceTime input attributes

Those attributes, which are not present in the input, remain blank in the output files.


# Tasks

# Fast Facts

# Self Check
