# Topic: Presentation Pattern: First approach to MVVM .

We'll start approaching Clean Architecture by moving logic away from the Views (composable screens) and into the ViewModels.



# Task: Refactor Logic.
Create an Interface in data called DataSource. Make our MockDataSource implement said interface.

Each screen will have its own ViewModel. 

Each ViewModel will need to instantiate a DataSource object, which for now will be MockDataSource.

When our Screens used to call directly to MockDataSource for the data, now they'll have to get it from their respective ViewModel.

At this moment, we won't move the navigation logic. 

# Tips & Advice.

val dataSource: DataSource = MockDataSource()




# Reserach terms.
* MVVM
* 



# Additional resources.

