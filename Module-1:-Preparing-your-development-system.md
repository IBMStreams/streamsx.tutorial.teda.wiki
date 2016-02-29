# Objectives

Before starting to develop a mediation application, your development system has to be configured, so the Telecommunications Event Data Analytics (TEDA) features are accessible.

The TEDA application framework comes with a Monitoring GUI. The Monitoring GUI is a Java program that uses the Streams REST API to retrieve information from Streams jobs, like the health status and metrics. The Java program summarizes the important information for TEDA-based applications and displays them in a GUI.

After completing this module you should be able to:

* Adapt environment settings to be able to use TEDA command line tools
* Install the TEDA plug-in in Streams Studio
* Install, run, and configure the Monitoring GUI

# Prerequisites

1. You installed IBM Streams version 4.1.1.
2. You set the Streams shell environment by sourcing `${STREAMS_INSTALL}/bin/streamsprofile.sh` in your `${HOME}/.bashrc`.
3. You configured a Streams domain and a Streams instance. The domain can be a basic domain with embedded ZooKeeper with a single-host instance.
4. You installed Streams Studio.

# Concepts

# Tasks

The following tasks are performed:

1. Adapting the shell environment to be able to access TEDA command line tools and to speed up the build process.
2. Installing the TEDA plug-in in Streams Studio to get access to TEDA wizards and cheat sheets.
3. Installing the Monitoring GUI
4. Starting and configuring the Monitoring GUI

## Adapting the shell environment

The TEDA toolkit provides command line tools that are handy during the development process. To include these command line tools into your search path and to speed up the build process, insert the following lines into the `${HOME}/.bashrc` of your Streams user. The lines must be inserted after the `${STREAMS_INSTALL}/bin/streamsprofile.sh`.

    # TEDA specific settings
    export PATH=${STREAMS_INSTALL}/toolkits/com.ibm.streams.teda/bin:${PATH}
    export SPLC_FLAGS=-j4

Note:
The variable SPLC_FLAGS is optional. Its value is used as command line option for the Streams compiler. The `-j4` value instructs the C++ compiler to compile in parallel with four threads to speed up the build process. Don’t use a number that is higher than the number of processor cores.

## Installing the TEDA plug-in in Streams Studio

The TEDA plug-in provides wizards to create SPL projects that are based on the TEDA application framework, and cheat sheets.

1. To install the TEDA plug-in, start your Streams Studio and go to **Help > Install New Software** and click **Add…** in the _Available Software_ dialog window. The _Add Repository_ dialog opens.
2. Enter a name for the software location and click **Local…**. A file dialog opens.
3. Navigate to your Streams installation directory (`$STREAMS_INSTALL`) and select `$STREAMS_INSTALL/etc/eclipse`. Click **OK** in the file dialog window and in the _Add Repository_ dialog window. The software from the new local repository is displayed.

  ![Available Software dialog]( https://github.com/IBMStreams/streamsx.tutorial.teda/blob/master/img/module-01/AvailableSoftwareDialog_AddSoftwareRepository.png)

  ![Available Software dialog]( https://github.com/IBMStreams/streamsx.tutorial.teda/blob/master/img/module-01/AvailableSoftwareDialog.png)

4. Expand the Streams Studio _Optional Features_ tree, select **IBM InfoSphere Streams Telecommunications Event Data Analytics**, and click **Next >**.
5. On the _Install Details_ page, click **Next >**.
6. On the _Review license_ page, accept the license and click **Finish**.
7. Confirm the security warning with **OK**.

  ![Security Warning dialog]( https://github.com/IBMStreams/streamsx.tutorial.teda/blob/master/img/module-01/SecurityWarning.png)

8. Confirm Streams Studio restart with **Yes**. Streams Studio is restarting.

  ![Software Updates dialog]( https://github.com/IBMStreams/streamsx.tutorial.teda/blob/master/img/module-01/SoftwareUpdates.png)

9. Verify that you find the following new menu items in your Streams Studio:
  * **Help > Cheat Sheets... > InfoSphere Streams Telecommunications Event Data Analytics > Customizing the ASN1Parse operator**
  * **File > New > Project... > InfoSphere Streams Telecommunications Event Data Analytics > ITE Application Project**
  * **File > New > Project... > InfoSphere Streams Telecommunications Event Data Analytics > Lookup Manager Application Project**

You find the procedure also in the IBM Knowledge Center under [Reference > Toolkits > SPL standard and specialized toolkits > com.ibm.streams.teda > Configuring > Configuring Telecommunications Event Data Analytics for InfoSphere Streams Studio](http://www-01.ibm.com/support/knowledgecenter/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.teda/tk$com.ibm.streams.teda$6.html).

# Fast Facts


# Self Check


