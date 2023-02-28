## Java 17

GATK now requires Java 17 to both build and run, so you’ll need to install a version 17 JDK. I’d recommend using `homebrew` to install JDKs on Macs, and [jenv](https://www.jenv.be/) to manage Java versions on the command line. `jenv` is especially handy if you need to switch between projects that use different versions of Java.

GATK is tested with the [Adoptium](https://adoptium.net/) JDK known as [temurin](https://projects.eclipse.org/projects/adoptium.temurin). To install temurin with `homebrew`, do:

`brew tap homebrew/cask-versions`

`brew install --cask temurin17`

## IntelliJ:

There are several settings in IntelliJ where you may need to make changes.

### 1) Project structure:

Go to File/Project Structure. Make sure the "SDKs" section includes your version 17 JDK:

<img width="1016" alt="Screen Shot 2023-02-14 at 2 21 59 PM" src="https://user-images.githubusercontent.com/10062863/218836702-e627c950-97ef-4442-b9af-9ec9b4e7e961.png">

Then choose “Project” under “Project Settings”. You’ll need to update both “SDK”  (point to your local Java 17 JDK), and “Language Level” (choose "17 - Sealed types, always strict floating point semantics"):

<img width="797" alt="Screen Shot 2023-02-28 at 9 13 55 AM" src="https://user-images.githubusercontent.com/10062863/221879720-6b6dc31a-1a28-40d5-95e2-3f93f4a22d52.png">

### 2) Java plugin:

Go to Preferences/Build, Execution, Deployment/Compiler/Java Compiler:

<img width="961" alt="Screen Shot 2023-02-14 at 2 14 13 PM" src="https://user-images.githubusercontent.com/10062863/218834860-6e6826cf-159c-422e-9fa3-f875232bdf52.png">

Set the "project bytecode version" to 17.

### 3) Gradle plugin:

Go to Preferences/Build, Execution, Deployment/Build Tools/Gradle. Update the “Gradle JVM” to use a Java 17 JVM. If you don’t do this, you may get errors when refreshing build.gradle.

<img width="1000" alt="Screen Shot 2023-02-14 at 2 15 51 PM" src="https://user-images.githubusercontent.com/10062863/218835212-3e1f6163-a609-4da1-b4aa-5dc12cbbc105.png">

Make sure to refresh gradle in the gradle tab after making these changes.

## New Java Features

Here are a couple of articles that include a survey of some of the new features available since Java 8 (written by Phil Shapiro):
* [JDK 11 Features](https://docs.google.com/document/d/16Ekqb1N13WmgFohgfWPEvI9QAwi5LkwPsTXbIJqJh2A/edit)
* [JDK 17 Features](https://docs.google.com/document/d/1qn74BosOoxraIJfmErO5qP07O-iWhVq_thuur1Lzixc/edit)
* [Switch expressions](https://broadworkbench.atlassian.net/wiki/spaces/DSPBLOG/blog/2022/10/18/2571173901/Phil+s+Java+Notes+Switch+Expressions+Phil+Shapiro)
