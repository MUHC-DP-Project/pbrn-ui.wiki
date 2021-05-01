# Folder Structure

This sub-section explains the folder structure of the pbrn-ui repository.
All the content of the pbrn-ui is located inside the **src** folder.
From there are 4 important forlders to know about:
* components
* containers
* hoc
* store

## Components
The components folder contains all the stateless/partial-state React component. This means the React component receive state from a parent object. For example we can find in src/components/UI/Calendar the Calendar React component which will be called in a form.

## Containers 
The containers folder is the parent of the stateless/partial-state component objects. This means that a container is usually a page(Home,Manage,Profile,etc.) which will ReactJs object from the src/components.

## HOC
HOC stand for higher order component. In this folder it contains the Layout object which is the menu bar. HOC are used to wrap other components. Also inside the HOC folder, there is NavItems.js file which is an array of json object. Each element would be displayed in the menu bar. Thus, each element should have a content(name that will be displayed), a path, and an Icon object.   

## Store 
The store folder contains the folder for React-Redux.
  