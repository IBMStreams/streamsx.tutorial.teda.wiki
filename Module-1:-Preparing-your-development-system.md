# Objectives

Before starting to develop a mediation application, your development system has to be configured, so the Telecommunications Event Data Analytics (TEDA) features are accessible.

The TEDA application framework comes with a Monitoring GUI. The Monitoring GUI is a Java program that uses the Streams REST API to retrieve information from Streams jobs, like the health status and metrics. The Java program summarizes the important information for TEDA-based applications and displays them in a GUI.

After completing this module you should be able to:

* Adapt environment settings to be able to use TEDA command line tools
* Install the Streams Studio plug-in for the TEDA application framework
* Install, run, and configure the Monitoring GUI

# Prerequisites

1. You installed IBM Streams version 4.1.1.
2. You set the shell environment by sourcing `${STREAMS_INSTALL}/bin/streamsprofile.sh` into your `${HOME}/.bashrc`.
3. You configured a Streams domain and a Streams instance. The domain can be a basic domain with embedded ZooKeeper with a single-host instance.
4. You installed Streams Studio.

# Concepts


# Tasks

## Adapting the shell environment

The TEDA toolkit provides command line tools that are handy during the development process. To include these command line tools into your search path and to speed up the build process, insert the following lines into the `${HOME}/.bashrc` of your Streams user. The lines must be inserted after the `${STREAMS_INSTALL}/bin/streamsprofile.sh`.

> \# TEDA specific settings
>
> export PATH=${STREAMS_INSTALL}/toolkits/com.ibm.streams.teda/bin:${PATH}
>
> export SPLC_FLAGS=-j4

Note:
The variable SPLC_FLAGS is optional. Its value is used as command line option for the Streams compiler. The `-j4` value instructs the C++ compiler to compile in parallel with four threads to speed up the build process. Don’t use a number that is higher than the number of processor cores.

# Fast Facts


# Self Check


