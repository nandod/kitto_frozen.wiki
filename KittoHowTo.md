# Kitto tips & tricks and how-tos#

This page links to a growing collection of small articles about Kitto techniques, how-tos, tips & tricks. If you need an article covering a particular subject, or if you think you have something to contribute, let us know by [posting in the forum](https://groups.google.com/forum/#!forum/kitto-discuss).

## Basic Questions ##

**Does Kitto work with FreePascal/Lazarus?**

_Currently Kitto supports only Delphi from XE3 to latest version. We have no own interest in supporting earlier versions or Delphi nor Lazarus/FPC, but contributions in this regard are welcome._

**Why are my Kitto applications (even the examples) not showing any GUI when launched?**

_They are probably trying to run as a service, which Kitto does when started under an administrative account. In such cases, you can force them to run in GUI mode by passing `-a` on the command line (or in Delphi's debugger parameters)._

## Models and Data Access ##
  * [How to define a "Has One" reference between models](RelationshipOneToOne)
  * [How to define a "Has Many" reference between models](RelationshipOneToMany)
  * [Can I use more than one database at a time?](MultipleDatabases)
  * [How enable/disable inserting, editing, deleting for records](HowToDisableModel)
  * [How to selectively disable editing for single field](HowToDisableFields)
  * [How to upload files to the database](HowToUploadFilesToTheDatabase)

## User Interface ##

  * [How to customize view labels and icons](HowToCustomizeLabelsAndIcons)
  * [How to customize grid row colors](HowToCustomizeGridRowColors)
  * [How to display blob fields and external files as images](HowToDisplayFieldsAsImages)
  * [Kitto demos are very desktop-like. How can you make it look and feel more webby?](DesktopLikeLookAndFeel)
  * [Can I style my applications through CSS?](CanIUseCss)
  * [How do I configure an edit window?](HowToConfigureEditWindow)
  * [How do I localize the application?](HowToLocalization)
  * [How to create a Master/Detail form](HowToMasterDetail)

## Authentication and Access Control ##

  * [How to use a custom table for user names and passwords ](CustomUserTable)

## Session ##
  * [How to set custom values for the session](CustomUserColumns)
  * [How to create a log file](Log)

## Miscellaneous features ##

  * [How to set config and metadata values from external files](HowToSetConfigValuesFromTheOutside)
  * [Can I open a view in a new tab?](OpenViewInNewTab)