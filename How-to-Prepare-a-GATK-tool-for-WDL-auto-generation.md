# **DRAFT - WIP**

The `gatkWDLGen` and `gatkWDLGenValidation` gradle tasks generate WDL and input JSON files for any tool that is annotated with both `@RuntimeProperties` and `@CommandLineProgramProperties`. For each such tool, two variants of WDL and input JSON are generated:
* A default WDL and input JSON, named _toolname_.wdl and _toolnameInput.json_, with parameters for required args only.
* A second pair of files named _toolnameAllArgs_.wdl and _toolnameAllAgsInput.json_ with parameters for all tool args.

To prepare a tool for WDL autogen, the following guidelines should be followed:

## Tool Arguments:
* All tool input and output `@Arguments` that are files should have the type `GATKPath`, or some class derived from `GATKPath` (i.e., `FeatureInput`). File arguments should *not* be type `String` or `java.nio.File` (although `java.nio.File` will work). This is good practice anyway since in addition to conferring support for WDL autogen, arguments that use `GATKPath` support non-local file systems, such as GCS, Hadoop, etc.).
* All tool input and output `@Arguments` that are files should be annotated with an `@WorkflowResource` annotation. This has attributes that specify if the file is an input or output resource, which is important for ensuring correct file localization handling.
* The values of all `@RuntimeProperties` attributes must be WDL-compatible (see the `@RuntimeProperties` javadoc).

## Companion Resources:

For tool arguments that have companion files such as a bam index, reference dictionary, or reference index, that do not appear as an explicit tool argument, the `@WorkflowResource` annotation allows for the specification of “companion resources”. Companion resources are files that are not (usually) explicitly passed to the tool as tool arguments, but which must be present at runtime for the workflow to succeed. Specifying companion resources results in the generated workflow and task, and inputs JSON file, having placeholder arguments for these companions. For example:

`@WorkflowResource(input=true, output=false, companionResources = {"referenceDictionary", "referenceIndex"})`
`@Argument(fullName = StandardArgumentDefinitions.REFERENCE_LONG_NAME, shortName = StandardArgumentDefinitions.REFERENCE_SHORT_NAME, doc = "Reference sequence", optional = true)`
`private GATKPath referenceInputPath;`

The WDL that results from this argument will have an associated companion index file argument that shares the originating argument’s type:

   ...
    File? reference
    File? referenceDictionary
    File? referenceIndex

## WDL AutoGen Failures:

The WDL generator contains code to translate any known Java argument type into a WDL compatible type (i.e, `List<FeatureInput<VariantContext>>` must be translated into `Array[File]` in WDL). If a new tool is added, or an argument is added to an existing tool that is not handled by WDL autogen, the following error can occur, and means that the WDL generator must be updated with code to handle the transformation of the new Java argument type:

`"Don't know how to convert Java type %s in %s to a corresponding WDL type. The WDL generator type converter code must be updated to support this Java type."`

This is most likely to be encountered as a travis PR failure, since most developers will not be running the WDL generator locally before submitting. For that reason, it is a good idea to run the `gatkWDLGenValidation` task before submitting whenever adding or modifying or adding a new tool with `@RuntimeProperties` or `@WorkflowResource` annotations.

## Notes:
WDL autogen does not handle arguments that use tags (VQSR for one).