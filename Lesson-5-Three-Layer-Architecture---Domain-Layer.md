# Topic: Three layer architecture: Domain Layer.

Three-layer architecture is a well-established software application architecture that organizes applications into three logical computing layers: the presentation layer, or user interface (app in Android terms); the domain layer, where data is processed following business logics; and the data layer, where the data associated with the application is stored and managed.

The chief benefit of three-layer architecture is that because each tier runs on its own infrastructure, each tier can be developed simultaneously by a separate development team, and can be updated or scaled as needed without impacting the other tiers.

Presentation is the layer with which the user directly interacts. This layer is a user interface, the mechanism for getting input from the user. It may contain controllers and view models, as well as views that make up the user interface

Business logic layer contains a set of components that are responsible for processing the data received from the UI layer. It implements all the necessary application logic, all the calculations. It interacts with the database and/or API and passes the result of processing to the UI layer

Data access layer. It stores the data models. It also hosts specific classes for working with different data access technologies, like databases or remote APIs.


UseCases: Also called Interactors, they implement dataflow logic. We use them to prevent so-called "God objects" (activities or viewmodels in our case) that deal with both presentation logic and dataflow logic. It also allows for a dataflow logic that can be reused across multiple ViewModels. 


# Task: Implement Three Layer Architecture.

For a first approach, we'll simulate this architecture with different packages:

```
/ui/
    ... Activities, ViewModels, composables, etc.
    /data/
    ... Datasources, Data Access Objects (DAO), Repositories, etc. (at the moment: MockDataSource)
    /domain/
    ... UseCases, Data Transfer Objects (DTO), Mappers, etc.

 ```

Our current /data/model package is actually doing both functions, as DAO (the object with all the information our Datasource brings) and DTO (the object that transfer the data we need to the UI).

You need to create a domain package, with a dto package where to store the classes that will transfer data to our UI.

Also a usecase package inside domain to store our UseCases.


## Requisites

* Create a /domain package.
* Create a /domain/model package.
* Create the Data Transfer Objects (for this moment, copy the ones in /data/model and add "Dto" to the end of their name: i.e. PokemonDto).
* Rename the classes in /data/model to end in "Dao": i.e. PokemonDao.
* Create a DataSourceAdapter Interface inside the domain package. Give it the _getPokemonList()_ and _getPokemonDetails(pokemonName)_ methods. Return types must be Dto, this is, domain objects.
* Give the DTO main classes (PokemonDto and PokemonDetailDto) mapper extension functions so you can instantiate a DTO object from a DAO object. Check [Tips & Advice](#tips--advice) for a signature sample 
* Have our MockDataSource implement the Interface you just created. You'll need to change the return type to the Domain ones. Use the mappers for that.

* Create a /domain/usecase packages.
* Create two usecases, GetPokemonList and GetPokemonDetails inside that package. Each will call the _getPokemonList_ and _getPokemonDetails_ from the adapter interface.
* Have each ViewModel call to the corresponding UseCase instead of calling directly to the MockDataSource.

When everything is done and running, check the following:
- No classes in /ui package have a dependency (import) from /data
- No classes in /domain package have a dependency from /ui
- No classes in /data have a dependency from /ui

# Tips & Advice.

Mapper signature example
 ```
fun PokemonDao.toPokemonDto(): PokemonDto
 ```
Use case structure:
 ```
 class FooUseCase {
    
    operator fun invoke() { // invoke can have parameters when necessary
        // your code here
    }
}
 ```
Use case example of usage:
  ```
fun example(fooUseCase: FooUseCase) {
    val result = fooUseCase()
}
 ```


# Research terms.
* Domain
* Data Access Object / DAO
* Data Transfer Object / DTO
* Mapper function
* UseCase
* invoke operator




# Additional resources.

