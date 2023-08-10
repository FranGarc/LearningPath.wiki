# Topic: Presentation Pattern: First approach to MVVM .

We'll start approaching Clean Architecture by moving logic away from the Views (composable screens) and into the ViewModels.

We'll also start working with data access as suspend functions, since that's the way: no matter where your data comes from (remote API, local database, DataStore), accesing it it's always done asynchronously to avoid blocking the UI thread.


# Task: Refactor Logic.
Create an Interface in data called DataSource. Give it two suspend functions, one for each screen data access.

Make our MockDataSource implement said interface. Modify current functions' signature to make them suspend functions.

Each screen will have its own ViewModel. 

Each ViewModel will need to instantiate a DataSource object, which for now will be MockDataSource.

When our Screens used to call directly to MockDataSource for the data, now they'll have to get it from their respective ViewModel.

The ViewModel will get the data from the DataSource using the viewmodel coroutine scope.

At this moment, we won't move the navigation logic. 

# Tips & Advice.

val dataSource: DataSource = MockDataSource()




# Reserach terms.
* MVVM
* Coroutines
* Dispatcher
* ViewModelScope




# Additional resources.

