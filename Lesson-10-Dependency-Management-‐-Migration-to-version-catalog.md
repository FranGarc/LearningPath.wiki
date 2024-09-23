# Topic: Dependency Management - Version Catalog.

Gradle version catalogs enable you to add and maintain dependencies and plugins in a scalable way. You can create a central _version catalog_ that can be referenced by all the individual build files in a type-safe way.

# Task: Migrate your build to version catalogs.

We'll need to wrap the different responses in a way we can convey either the success or the failure with the approppriate information in each case.

Also, for the GUI portion, we'll need the stateflow to be able to inform not only of the retrieved data but also of the different states that may be happening (like Loading, Success, or Failure) and show the relevant information to the user.

## Requisites

### Create a version catalog file

Start by creating a version catalog file. In your root project's gradle folder, create a file called libs.versions.toml. Gradle looks for the catalog in the libs.versions.toml file by default, so we recommend using this default name

In your libs.versions.toml file, add these sections:

```
[versions]
// variables that hold the versions of dependencies and plugins

[libraries]
// your dependencies

[plugins]
// your plugins
```

### Migration Steps

* Add new entry to the catalog.
* Sync the Android project.
* Replace the string declaration with the catalog accessor.

Repeat these steps until all your plugins and dependencies declarations have been replaced by the catalog accessors. 



# Tips & Advice.

* It will take longer, but you may want to re-sync and run the project after each dependency has been replaced to doublecheck everything remains the same.





# Research terms.

# Additional resources.
* [Google guide to migrate to catalogs](https://developer.android.com/build/migrate-to-catalogs/)
