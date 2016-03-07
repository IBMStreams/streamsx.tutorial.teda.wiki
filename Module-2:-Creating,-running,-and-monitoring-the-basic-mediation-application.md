# Objectives

The Telecommunications Event Data Analytics (TEDA) application framework provides Streams Studio wizards to create Streams mediation applications as SPL projects. You configure these applications with configuration parameters that are stored in a simple text file, and customize them by adding your business logic or near real-time analytics to already prepared SPL composite operators.

The tasks that the Streams Studio wizards perform can also run on the command line using the **teda-create-project** script, which is described in the IBM Knowledge Center: [Reference > Toolkits > SPL standard and specialized toolkits > com.ibm.streams.teda > Developing applications > Creating applications > Creating applications with the command line](http://www.ibm.com/support/knowledgecenter/api/content/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.teda/tk$com.ibm.streams.teda$32.html). The tutorial focuses on the Streams Studio.

After completing this module you should be able to:

* Create a TEDA-based Streams application using the Streams Studio's ITE Application Project wizard
* Build the TEDA-based SPL project
* Run the TEDA-based SPL project
* Move data files that the running TEDA-based Streams job processes, to the appropriate input directory
* Monitor the running TEDA-based Streams job using the Monitoring GUI
* Shut down the running TEDA-based Streams job gracefully

# Prerequisites

You completed [module 1](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-1:-Preparing-your-development-system), which guided you through the installation of the TEDA plug-in for Streams Studio and the setup and configuration of the Monitoring GUI.

If you imported the sample application that comes as SPL Sample with the com.ibm.streams.teda toolkit, in module 1, you must create a new workspace for Streams Studio to avoid that the new project conflicts with the imported sample application.

# Concepts

TEDA-based SPL projects come with sample implementations and data files, so you can immediately compile and run your application.

The TEDA application framework has two built-in application types.

1. The ITE application (ITE stands for Ingest, Transform, and Enrich) is responsible for processing input files, including parsing, validating, transforming, enriching, and correlating records.

2. The Lookup Manager application is responsible for loading and updating the enrichment data in memory and distributing it across hosts.

A mediation solution can contain one or more ITE applications, and optionally one Lookup Manager application if enrichment from external data sources like Customer Relation Management (CRM) systems is required. You can read more about the architecture in the IBM Knowledge Center under [Reference > Toolkits > SPL standard and specialized toolkits > com.ibm.streams.teda > Application framework > Architecture](http://www.ibm.com/support/knowledgecenter/api/content/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.teda/tk$com.ibm.streams.teda$10.html).

This module focuses on the ITE application.

# Tasks

The following tasks are performed:

1. Creating an ITE application project
2. Building the ITE application project
3. Running and monitoring the ITE application
4. Moving sample data files to the application's input directory to process the data
5. Shutting down the ITE application gracefully

## Creating an ITE application project

## Building the ITE application project

## Running and monitoring the ITE application

## Moving sample data files to the application's input directory to process the data

## Shutting down the ITE application gracefully

Although you can cancel TEDA application jobs like any other IBM Streams job with the `streamtool canceljob` command, it is recommended that you use the `teda-shutdown-job` command line tool to gracefully shut down the application jobs.

Using `teda-shutdown-job` ensures that files, which are already in progress, are completely processed and queued commands end before the job is cancelled. Thus, the application has a consistent state and can be restarted faster, not needing time-consuming recovery actions.

You can find more information about stopping TEDA jobs in the IBM Knowledge Center: [Reference > Toolkits > SPL standard and specialized toolkits > com.ibm.streams.teda > Operating applications > Stopping the Lookup Manager and ITE applications](http://www.ibm.com/support/knowledgecenter/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.teda/tk$com.ibm.streams.teda$137.html)

If you completed module 1, this command is within your search path. Assuming that your job-ID is 0, you would enter

    teda-shutdown-job 0

Remove the created directories from the data directory of the application to get a clean starting point for your next steps:

    cd WORKSPACE/teda.demoapp/data
    rm -r checkpoint control in out

You can also close the Monitoring GUI.

# Fast Facts

# Self Check
