# Guide to the SimVascular MITK Codebase

## Overview

## Working with the DataStorage and custom Data Types

Storing and accessing data in the MITK interface is done through the DataStorage. The DataStorage is a globally accessible data structure, the contents of which are generally shown in the left hand column of the SimVascular GUI. When writing code for the SimVascular MITK GUI it is important to understand how to work with the DataStorage object.
In addition to this wiki you can view more about the DataStorage [here](http://mitk.org/images/6/6e/Documentation%24MITK-DataManagement-bvm09.pdf) and [here](http://docs.mitk.org/2016.03/DataManagementPage.html)

### What is the DataStorage

The DataStorage is a tree of nodes. Each node contains data and may have associated parent nodes and children nodes. The fact that the DataStorage is a tree means that we cannot directly access data in SimVascular using keys and values, e.g. such as with a hash table. Instead we must specify properties of the data we are looking for and ask the DataStorage to perform a tree search to find our data. For an illustration of the DataStorage in SimVascular see the below image.

![Figure 1: mitk::DataStorage as used in SimVascular](https://i.imgur.com/pmIoVHN.jpg)

From the image we can make a few observations. Essentially everything in the SimVascular MITK GUI is stored in a data node. The "folders" in the DataStorage are nothing other than a custom folder data type, stored in the DataStorage, which store the associated date type as their children, e.g. DataNodes containing svPath objects are stored as children of the DataNode containing the svPathFolder object.

Furthermore we see that all data that is stored in the DataNodes must inherit from the mitk::BaseData class. This is required because the DataNodes and DataStorage expect all data to provide the same interface as mitk::BaseData objects. It additionally allows the DataStorage to work with data without needing to know exactly what type that data is. 

### Accessing data from the DataStorage

There are three steps required to access data in the DataStorage:
1. The class that needs access to the DataStorage must inherit from QmitkFunctionality class, or must be passed a pointer to the DataStorage object from another object instance that has access to it, e.g. via a setDataStorage method.
2. Query the the DataStorage object for the DataNode that contains the relevant data
3. Extract the data from the retrieved DataNode using casting

#### Retrieving the DataStorage object
Classes that inherit from QmitkFunctionality will inherit a protected member function `static mitk::DataStorage::Pointer getDataStorage()`

#### Querying the DataStorage for a DataNode

The main units of storage in the DataStorage are DataNodes. DataNodes are objects that can store instances of mitk::BaseData objects. DataNodes additionally have a number of properties, such as a name, data type they store etc. We can retrieve DataNodes via the DataStorage by specifying the properties we are looking for.

For example, if we know that there is a DataNode with a particular name, we can search for it by name:
```C++
mitk::DataNode * node = GetDataStorage()->GetNamedNode(name);
```
The DataStorage will then query the tree of DataNodes until it finds one with the specified name.

We may also make more complicated queries using predicates. For example if we want to query all nodes that contain a particular data type, we create a mitk::NodePredicateDataType object and pass this to the DataStorage:
```C++
  mitk::NodePredicateDataType::Pointer TypeCondition = mitk::NodePredicateDataType::New("dataType");

  mitk::DataStorage::SetOfObjects::ConstPointer rs=GetDataStorage()->GetSubset(TypeCondition);

  for (int i = 0; i < rs->size(); i++){
    mitk::DataNode::Pointer Node=rs->GetElement(i);
    //do stuff with DataNodes
  }
```

#### Getting data out of a DataNode

### Creating a custom data type

## Setting up user interaction with Interactors

## Displaying data with Renderers and Mappers

Under the hood MITK uses VTK renderers to visualize data. What this means is that if we want the objects we create to be visible in the MITK render windows, we need to a way to create renderable VTK actors from them. MITK provides a mechanism to do this through the concept of *Mappers*.

A Mapper is a class, that contains a pointer to a data node and has methods to create VTK actors based on the object contained in the data node. Similarly the corresponding data node will be given a pointer to its mapper. The MITK render loop has access to all data nodes. At each frame MTIK loops over all the data nodes, gets their mapper and from the mapper gets the VTK actors it needs to pass to the MITK renderer to render the data. You can read more in-depth documentation about the MITK Mapper concept [here](http://docs.mitk.org/2016.03/QVTKRendering.html).

### Mapper Class Structure
To work with mappers we first need to create a custom mapper class. This class has to inherit from **mitk::VtkMapper**, MITK's vtk mapper class. It then needs to implement the following methods
```C++
class myCustomMapper : public mitk::VtkMapper
{
  public:
    class LocalStorage : public mitk::Mapper::BaseLocalStorage
    {
    public:

        vtkSmartPointer<vtkAssembly> m_PropAssembly;

        LocalStorage()
        {
            m_PropAssembly = vtkSmartPointer<vtkAssembly>::New();
        }

        ~LocalStorage()
        {
        }
    };

    virtual vtkProp *GetVtkProp(mitk::BaseRenderer *renderer) override;

    mitk::LocalStorageHandler<LocalStorage> m_LSH;


  protected:
    virtual void GenerateDateForRenderer(mitk::BaseRenderer* renderer) override;
    virtual void ResetMapper(mitk::BaseRenderer* renderer) override;
    //other methods you created
};
```
* **GenerateDataForRenderer** should generate the vtk actors from the data node data and add it to the local storage prop assembly.
* **GetVtkProp** should return the actual vtkProp that needs to be rendered.

*typical organization: data class, node class, mapper class

## Best practices