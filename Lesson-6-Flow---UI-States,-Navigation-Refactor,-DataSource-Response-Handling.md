# Topic: UI States, Navigation Refactor, and DataSource Response Handling.

sealed class Result<out T : Any> {
    data class Success<out T : Any>(val data: T) : Result<T>()
    data class Error(val exception: Exception) : Result<Nothing>()
}

Rename uiState for some better name (dataState?)
Move Navigation stuff to ViewModel and communicate with uiState. Needs UiState (loading, error)

Compose State Events https://proandroiddev.com/how-to-handle-viewmodel-one-time-events-in-jetpack-compose-a01af0678b76


# Task: Refactor Logic.



# Tips & Advice.

You may want to change one MockDataSource function at a time so you can test everything goes ok without having to tackle the next step's errors.

Also, changing the MockDataSource functions to suspend will disrupt your previews, remove them for the moment being.

It's good practices to have a pair of public/private variables for each state. The private one will be the mutable state: only the viewModel can change its value. The public one is merely a non mutable copy so that nothing in the screen code can change its value.

MutableStateFlows need to be initialized inmediately with some value. This is not a problem for lists, but it can be for single objects (like PokemonDetail). For the moment, we'll use an _ugly hack_ by giving the PokemonDetail dataclass default values we can use to prevent its screen from rendering until the actual data has arrived.



# Reserach terms.
* MVVM
* ViewModel
* Coroutines
* CoroutineScope
* Dispatchers
* ViewModelScope
* Flow
* StateFlow
* collectAsState




# Additional resources.

