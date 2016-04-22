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

The transformer applies business rules to the records and optionally enriches the records with enrichment data. Here you can integrate, for example, rules engines like [IBM's Operational Decision Manager (ODM)](http://www-01.ibm.com/support/knowledgecenter/SSCRJU_4.1.1/com.ibm.streams.toolkits.doc/spldoc/dita/tk$com.ibm.streams.rules/tk$com.ibm.streams.rules.html).

The transformer uses the **ReaderRecordType** input schema, which is the superset of all input formats, plus some more SPL attributes, which you investigate later. The result tuples of the transformer are written to one or more output files. The CSV format is used by default.

The way, how to write the output files, can be configured with the **ite.businessLogic.transformation.outputType** parameter. You can either select the so-called table row output type, or the record stream output type, which is the default output type.

As opposed to record stream result tuples, which contain any number of SPL attributes, a tuple in a TableStream basically contains two string attributes. One holds the name of the target table in the database, the other holds a comma separated list of all attribute values to be written into the columns of the target table. Each input record from the so-called RecordStream can result in multiple tuples in the TableStream, one for each target table the transformed record needs to be written to.

In this chapter of the tutorial, you select the record stream output. As the result, the output files contain all attributes from **TypesCustom.TransformedRecord** SPL type. This setting is the default after creating a new TEDA project. Verify that **ite.businessLogic.transformation.outputType** has the value **recordStream** or is not set at all. Then the default value is used, which is also **recordStream**.

    ite.businessLogic.transformation.outputType=recordStream


## Defining a schema extension for business logic results

The transformer creates two more attributes by splitting the **CallReferenceTime** into date and time. You extend the schema of the transformer output stream with the **callStartDate** and **callStartTime** attributes that get the results of the split operation.

Typically, you specify the transformer output type by modifying the `TypesCustom.TransformedRecord` type, which is located in the **Resources/demoapp.streams.custom/TypesCustom.spl** file. The `TransformedRecord` type is by default identical to the `ReaderRecordType`. The result of this default is that the transformer does not change its output schema. To include the extra attributes you have two options:

1. Add the extra attributes already to the schema of the transformer input data. This method is best practice if there are only small schema extensions. Instead of using Functors for assignment, you can use the [Modify](http://ibmstreams.github.io/streamsx.transform/) operator from [StreamsDev](https://developer.ibm.com/streamsdev/docs/using-modify-operator-reduce-copying/), or you can use a Custom operator that modifies the input tuple and sends it to its output. The performance of your application can benefit from doing it this way, because you avoid copying tuples in the transformer logic.
2. Add these attributes to `TypesCustom.TransformedRecord`. In this case, the transformer copies each tuple because input schema and output schema differ. You typically select this option if the transformation logic produces an output that is different in major parts compared to the input.

In the tutorial, you use the first option. Insert the type definition TransformResultType for the extra attributes as static type into composite TypesCustom in **Resources/demoapp.streams.custom/TypesCustom.spl** file.

    /**
     * specifies the extra attributes that are derived from the CDR
     */
    static TransformResultType = tuple<
        rstring callStartDate,
        rstring callStartTime
    >;
    
    /**
     * Specifies the output schema of the pre context business logic
     * (demoapp.chainprocessor.transformer.custom::DataProcessor) that is
     * used if the **ite.businessLogic.transformation.outputType** parameter
     * is set to recordStream.
     */
    static TransformedRecord = tuple<
        // ------------------------------------------------
        // custom code begin
        // ------------------------------------------------
        // add /replace with your custom attributes here
        ReaderRecordType
        // required for ite.storage.type=tableFile and ite.businessLogic.transformation.outputType=recordStream only
        //tuple <rstring tablename, rstring tablerow> // Variant A
        //tuple <rstring tablename> // Variant B or C
        // ------------------------------------------------
        // custom code end
        // ------------------------------------------------
    >;

In a second step, open the SPL file **Resouces/demoapp.streams.custom/ReaderTypes.spl** and extend the SPL type `ReaderRecordType` with `TypesCustom.TransformResultType`, which contains the two additional attributes.

    type ReaderRecordType = TypesCustom.MobileSampleMsgFlat, TypesCustom.TransformResultType;

Now you are ready to implement the transformer operator logic.

## Implementing the transformer operator logic

You implement the transformation logic in the **DataProcessor** composite in namespace **demoapp.chainprocessor.transformer.custom**. You find a default implementation in the **Resources/demoapp.chainprocessor.transformer.custom/DataProcessor.spl** file. It forwards the input tuples unmodified. Your transformer logic uses one Custom operator to transform and forward the input tuple and to forward the statistics tuple unmodified.

[[img/module-04/DataProcessor.png|alt=DataProcessor]]

The transformer uses the custom functions, **extractDateTime**, **twistAndTrimDigitString**, and **TBCDtoASCII**. You implement these functions in the same SPL namespace as the **DataProcessor** composite, even in the same file.

Open the file DataProcessor.spl with the SPL editor of Streams Studio and replace the content with the following code:

[DataProcessor.spl](src/module-04/DataProcessor.spl)

The customization of the transformer is done. Remember to save all files before you build and test the application.

# Fast Facts

# Self Check
