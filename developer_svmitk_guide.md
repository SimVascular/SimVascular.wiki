# Guide to the SimVascular MITK Codebase

## Overview

## Working with the DataManager and custom Data Types

Storing and accessing data in the MITK interface is done through the DataManager. The DataManager is a globally accessible data structure, the contents of which are generally shown in the left hand column of the SimVascular GUI. When writing code for the SimVascular MITK GUI it is important to understand how to work with the DataManager object.

### What is the DataManager

The DataManager is a tree of nodes. Each node contains data and may have associated parent nodes and children nodes. The fact that the DataManager is a tree means that we cannot directly access data in SimVascular using keys and values, e.g. such as with a hash table. Instead we must specify properties of the data we are looking for and ask the DataManager to perform a tree search to find our data. For an illustration of the DataManager in SimVascular see the below image.

![Figure 1: mitk::DataManager as used in SimVascular](https://i.imgur.com/pmIoVHN.jpg)

## Setting up user interaction with Interactors

## Displaying data with Renderers and Mappers

## Best practices