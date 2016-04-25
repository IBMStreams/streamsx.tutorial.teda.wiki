# Objectives


# Prerequisites

You finished at least [module 3](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-3:-Customizing-for-input-files-in-CSV-format) of the tutorial, in which you created a scalable Streams application that processes CDRs for SMS and voice calls from CSV files.

# Concepts

# Tasks

## Building and starting the ITE application

To build the ITE application, right-click on the **teda.demoapp** project in the Project Explorer, and select **Build Project** from the context menu. Then, start the Monitoring GUI. Remember that you have installed the Monitoring GUI in the `MonitoringGUI` directory directly under your home directory. Open a terminal window and run the following commands:

    cd $HOME/MonitoringGUI
    ./teda-monitor.sh

Now start the ITE application. Go to the Project Explorer.

* Expand the namespace **demoapp**.
* Right-click on **ITEMain [External builder]**.
* Select **Launch…** from the menu. The **Edit Configuration** dialog window opens.
* You can keep all submission time values. Click **Continue**.
* In the **Save Changes** dialog, click **No**.

The Application is submitted to your Streams instance.

Shortly after that, the submitted application appears in the Monitoring GUI, and its status goes to healthy after some seconds. If you select the application in the Monitoring GUI, you see that all metrics have the value 0.

[[img/module-05/MonitoringGUI.png|alt=Monitoring GUI after job submission]]

## Moving sample data files to the application's input directory to process the data

Since you did not configure directories for input and output, the default directories are used for the file interface. All these directories are subdirectories of the data directory of your SPL application. The input directory is WORKSPACE/teda.demoapp/data/in.

In chapter 3 of the tutorial, you already copied the *.bin data input files to the directory WORKSPACE/teda.demoapp/data/in/archive.

Now move them into the in directory to get them detected and processed. You must always move the files into the input directory to make the files appear atomically within the directory that is being scanned. This way, you avoid that a file is processed while it is still being copied.

Open a terminal window and run the following commands to move the files into the `input` directory of the ITE application:

    cd WORKSPACE/teda.demoapp/data/in
    mv -v archive/*.bin .

The files are processed within 5 seconds. You can press F5 in the Monitoring GUI to refresh the metrics immediately, not waiting for the next refresh cycle.

[[img/module-05/MonitoringGUI_ProcessedRecords.png|alt=Monitoring GUI after file processing]]

You can see, that the application processed two files with a total of 20000 tuples.

Refresh the **Resources** tree of the ITE project in the Project Explorer to see the newly created files.

**What happened?**

The ITE application processed the input files from the `in` directory and moved them back to `in/archive`. Note, that the `archive` directory contains also other files, which you copied before and which are ignored for now. The ITE application created also the files in the `out/load` directory. These files are the output files.

[[img/module-05/FileExplorer_Outputs.png|alt=Output files]]

## Shutting down the ITE application gracefully and cleaning up

Shutdown and clean up the ITE application as described in [Module 2: Shutting down the ITE application gracefully](https://github.com/IBMStreams/streamsx.tutorial.teda/wiki/Module-2:-Creating,-running,-and-monitoring-the-basic-mediation-application#shutting-down-the-ite-application-gracefully).

The quick summary is:

* Use the teda-shutdown-job command line tool to gracefully shutdown the ITE application. In progress files are finished before the application is cancelled.

* Remove the checkpoint, control, and out directories that are sub directories of the data directory. Either you remove them using Streams Studio or the rm command. This step is required to get rid of the file name history that is used for the file duplicate detection, and to start the next time from scratch.

* Optionally, you can close the Monitoring GUI.

# Fast Facts

# Self Check

# Next Steps

As next step, you can optionally add support for processing input files in ASN.1 format. You can also skip this step and continue with adding lookups to the application.
