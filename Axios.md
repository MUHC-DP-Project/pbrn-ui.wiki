# Axios
This subsection explain how to make an axios request to the database.
The file is located in the src/axios-pbrn.js. In this file there are 2 variables which are used to connect with the backend:

1. projectAxios connects to the project DB
2. userAxios connects to the user DB

Note that the links are currently hardcoded but they should be placed in an .env file in the future.
Also when the program is ran locally (i.e. localhost:3000), you will have to change those URI's to be able to connect to the DBs:

1. The baseURL for projectAxios is 'http://localhost:8080'
2. The baseURL for userAxios is 'http://localhost:8081'


To make a request to the DB from a component, you can use:
1. the react Hook [useEffect](https://reactjs.org/docs/hooks-effect.html)
2. Redux (an example can be seen in src/store/actions/auth.js)


