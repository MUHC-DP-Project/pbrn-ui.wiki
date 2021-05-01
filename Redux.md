# Redux
This subsection explain how to use [React-Redux](https://react-redux.js.org/).
Redux is a tool used to manage the state across the whole application which should be used when there is multiple dependencies across components.

## Folder structure
1. The folder is located in src/store.
2. It contains 2 subFolders:
* actions: contains the logic/operations to execute
* reducers: contains the intial state & display the calls

A good programming practice would be to create an action type in the src/store/actions/actionType.js and export the methods implemented in the src/store/actions/index.js

Once a reducer is created, it should be added in the src/index.js inside the rootReducer






