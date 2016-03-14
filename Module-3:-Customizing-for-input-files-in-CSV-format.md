# Objectives

In [module 2](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-2:-Creating,-running,-and-monitoring-the-basic-mediation-application), you created an SPL project in Streams Studio using the Telecommunications Event Data Analytics (TEDA) wizard. The SPL project is a simple mediation application (ITE application) with sample code that is able to process the provided sample data.

In this module, you customize the ITE application. You discuss the format of the input data and the requirements according to the internal data schemes. Then, you create and customize a file reader for processing comma-separated values (CSV files).

At the end of this chapter, you have a scalable Streams application that processes Call Detail Records (CDRs) for text messages (SMS) and voice calls, which are stored in CSV files. The application writes the data into output files in CSV format as is, which means without applying any transformation.

After completing this module you should be able to:

* Describe the requirements for the tutorial application
* Describe the purpose of the file ingestion and the file reader
* Disable the sample code and enable the customizable code parts of the ITE application
* Configure the file ingestion
* Configure the file reader
* Customize the data schema
* Implement a CSV file reader

# Prerequisites

You completed [module 2](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-2:-Creating,-running,-and-monitoring-the-basic-mediation-application), which guided you through the creation of a TEDA-based sample mediation application.

# Concepts

## Requirements for the tutorial application

A mobile network consists of hundreds of network elements that generate call detail records (CDRs) or event data for each phone call, text message, internet activity, or even a simple walk from one location to another. The number of records per day varies between millions and billions. In many cases, the network elements are from different vendors. For this tutorial we assume that Mobile Switching Centers (MSCs) from different vendors store their CDRs in files. The files are stored in a landing zone that is accessible by the ITE application using standard file I/O.

As a telecommunications provider you want to analyze these records to run campaigns, improve user experience, improve your mobile network or call center, or to detect fraud. You need a system that unifies your source data, runs near real-time analytics, and scales with your increasing network traffic.

The ITE application shall process the CDR input files that are provided - for this module - in CSV format. Each row is an independent data set, the so-called record or call detail record (CDR). Each CSV file can contain two types of records, voice and SMS CDRs. The ITE application produces one output file for each input file. The output file uses the CSV format, too, having the superset of all input columns.

**The filename schema**

The CSV input files have the `CDR_RGN<MSC_ID>_<YYYYMMDDhhmmss>.csv` naming schema with MSC_ID being a unique identification code for the MSC and YYYYMMDDhhmmss being a timestamp, for example, the file's creation time. The MSC that generates CSV CDRs, uses MSC_ID 1.

**The CSV input files**

The first column of the CSV file contains the record type. Depending on the type, the following columns describe a voice CDR or an SMS CDR. Voice CDRs have 20 attributes, and SMS CDRs only 15, whereas the SMS attributes are a subset of the voice attributes. The following table shows the columns of the records.

| Column | Voice CDR           | SMS CDR             |
|--------|---------------------|---------------------|
| 1      | RecordType = 1      | RecordType = 2      |
| 2      | RecordNumber        | RecordNumber        |
| 3      | CallReference       | CallReference       |
| 4      | CallingImsi         | CallingImsi         |
| 5      | CallingImei         | CallingImei         |
| 6      | CallingNumber       | CallingNumber       |
| 7      | CalledImsi          | CalledNumberTon     |
| 8      | CalledImei          | CalledNumberNpi     |
| 9      | CalledNumberTon     | CalledNumber        |
| 10     | CalledNumberNpi     | CallingSubsFirstCi  |
| 11     | CalledNumber        | CauseForTermination |
| 12     | CallingSubsFirstLac | CallType            |
| 13     | CallingSubsFirstCi  | CallingNumberTon    |
| 14     | CauseForTermination | CallingNumberNpi    |
| 15     | CallType            | CallReferenceTime   |
| 16     | SamMczDuration      |                     |
| 17     | CallingNumberTon    |                     |
| 18     | CallingNumberNpi    |                     |
| 19     | CallReferenceTime   |                     |
| 20     | CallingSubsFirstMcc |                     |
(thanks to [Markdown Tables generator](http://www.tablesgenerator.com/markdown_tables))

**The CSV output files**

The output files must contain the superset of all attributes of the input files. Those attributes, which are not present in SMS CDRs, remain blank in the output files.

**Other requirements**

The business logic processes the files by applying the following logic:

* Remove duplicate files, which means: avoid processing files with same name again. The time, after which a file name is removed from the list of unique file names, is 15 days.
* Parse the files
* Create a common stream schema for SMS and voice CDRs

## Customization Points

When customizing the ITE application, it is recommended to follow the functional flow within the application structure.

The following figure and table show the points that you need to customize in the ITE application during this module or that influence the customization like the different formats and stream schemes. Other parts don't need to be customized because it is not necessary for this module.

[[img/module-03/Architecture.png|alt=The customization points]]

|    Number    |    Functional Block                             |    What needs to be customized?                                                                                                                |
|--------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
|    1         |    FileReader                                   |    A custom file reader is necessary   to read the CSV files.                                                                                  |
|    1s        |    Stream, common FileReader output   stream    |    Define the common output stream   for all potential FileReaders, depending on the needed fields for the business   logic and the output.    |

## Configuration

While creating an ITE or - in later modules - a Lookup Manager Application project a `config/config.cfg` configuration file is created that contains the compile-time parameters or submission-time parameter defaults for the application. Typically, you open the config.cfg file once and keep it open during the configuration and customization tasks because you change it during various tasks. Remember to save your changes before building the application.

If config.cfg is mentioned in a task description, this file is meant.

The configuration file already contains settings that are specific to the choices made during the project creation. It contains also settings that are commented out because they are optional or have defaults. As an application developer, you must decide whether they are needed in the project or not. Lastly, it contains settings that are mandatory and need to be changed to fit to the project needs. For getting familiar with all configuration parameters, read the parameter reference in the IBM Knowledge Center under [Reference > Toolkits > SPL standard and specialized toolkits >com.ibm.streams.teda > Parameter reference](http://www.ibm.com/support/knowledgecenter/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.teda/tk$com.ibm.streams.teda$167.html).

Typically, you add parameter assignments below their descriptions.

# Tasks

The configuration and customization consists of the following tasks:

1. Opening the config.cfg file
2. Disabling the sample code and enabling the customizable code parts of the ITE application
3. Configuring the file ingestion
4. Configuring the file reader
5. Customizing the data schema
6. Implementing a CSV file reader

## Opening the config.cfg file

Expand **teda.demoapp/Resources/config** in the Project Explorer and open the **config.cfg** file. Keep this file open because you change it during various tasks.

[[img/module-03/ConfigurationFile.png|alt=The configuration file in the Project Explorer]]

## Disabling the sample code and enabling the customizable code parts of the ITE application

The application framework wizard creates the project with fully functional sample code. Disable the sample code to start the customization process and to activate the customizable code parts. These customizable code parts are either empty, doing nothing, or typically contain a simple tuple forwarding. You edit the customizable code parts during the customization process by adding your algorithms and logic. Find the `ite.embeddedSampleCode` parameter in your config.cfg and insert following line after the parameter description.

    ite.embeddedSampleCode=off

## Configuring the file ingestion
## Configuring the file reader
## Customizing the data schema
## Implementing a CSV file reader

# Fast Facts

# Self Check

# Next Steps
