# Guide to the SimVascular MITK Codebase

## Overview

## Working with the DataManager and custom Data Types

Storing and accessing data in the MITK interface is done through the DataManager. The DataManager is a globally accessible data structure, the contents of which are generally shown in the left hand column of the SimVascular GUI. When writing code for the SimVascular MITK GUI it is important to understand how to work with the DataManager object.

### What is the DataManager

The DataManager is a tree of nodes. Each node contains data and may have associated parent nodes and children nodes. The fact that the DataManager is a tree means that we cannot directly access data in SimVascular using keys and values, e.g. such as with a hash table. Instead we must specify properties of the data we are looking for and ask the DataManager to perform a tree search to find our data. For an illustration of the DataManager in SimVascular see the below image.

![Figure 1: mitk::DataManager as used in SimVascular](https://i.imgur.com/pmIoVHN.jpg)

From the image we can make a few observations. Essentially everything in the SimVascular MITK GUI is stored in a data node. The "folders" in the DataManager are nothing other than a custom folder data type, stored in the DataManager, which store the associated date type as their children, e.g. DataNodes containing svPath objects are stored as children of the DataNode containing the svPathFolder object.

Furthermore we see that all data that is stored in the DataNodes must inherit from the mitk::BaseData class. This is required because the DataNodes and DataManager expect all data to provide the same interface as mitk::BaseData objects. It additionally allows the DataManager to work with data without needing to know exactly what type that data is. 

### Acessing data from the DataManager

### Creating a custom data type

## Setting up user interaction with Interactors

## Displaying data with Renderers and Mappers

## Best practices