# Objectives

In this module, you add a data transformation to your ITE application. Remember that the application, which you created by now, reads CSV files and writes the data into output files, without transforming the records. You discuss the requirements of the processing logic and learn how to add extra attributes for the results of the transformation. You learn how to implement a business logic that applies the same rules to each incoming record.

At the end of this module, you have a scalable Streams application that processes Call Detail Records (CDRs) for SMS and voice calls, which are stored in files with comma-separated values (CSV files). It performs some simple data transformations, and writes the results into output files.


After completing this module you should be able to:

* Customizing the data schema for business logic results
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

## Customization Points

When customizing the ITE application, it is recommended to follow the functional flow within the application structure.

The following figure and table show the points that you need to customize in the ITE application during this module or that influence the customization like the different formats and stream schemas. In the previous module, you customized the FileReader component. Other parts don't need to be customized because it is not necessary for this module.

[[img/module-04/Architecture.png|alt=The customization points]]

|    Number    |    Functional Block                             |    What needs to be customized?                                                                                                                |
|--------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
|    2         |    Transformer                                   |    Customize the transformer to implement the needed record-by-record business-logic, for example, calculations and lookups.                                                                                  |
|    2s        |    Stream, Transformer output stream             |    Generate a transformer output stream with the necessary attributes for the file sink part.    |

## Configuration

While creating an ITE or - in later modules - a Lookup Manager Application project a `config/config.cfg` configuration file is created that contains the compile-time parameters or submission-time parameter defaults for the application. Typically, you open the config.cfg file once and keep it open during the configuration and customization tasks because you change it during various tasks. Remember to save your changes before building the application.

If config.cfg is mentioned in a task description, this file is meant.

# Tasks

The configuration and customization consists of the following tasks:

1. Opening the config.cfg file
2. Configuring the type of the output data of the transformer
3. Defining a schema extension for business logic results
4. Implementing the transformer operator logic
5. Building and starting the ITE application
6. Moving sample data files to the application's input directory to process the data
7. Shutting down the ITE application gracefully and cleaning up

## Opening the config.cfg file

Expand **teda.demoapp/Resources/config** in the Project Explorer and open the **config.cfg** file. Keep this file open because you change it during various tasks.

## Configuring the type of the output data of the transformer




# Fast Facts

# Self Check
