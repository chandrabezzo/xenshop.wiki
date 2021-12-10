# Getting Started
This Architecture contains several layer:
- [Const](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#const)
- [Data](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#data)
- [Domain](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#domain)
- [Presentation](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#presentation)
- [Util](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#util)

## Const
Contains all constants value that needed by the project. This layer contains internationalization (i18n), for now, this project just support in English and Indonesian value. All translation value collect in `strings` file. As you can see, there is have different strings declaration in app and module. In module, we need to add prefix module name. For example in module we need declare `productTitle`, but in app we can declare `title`. Since, module included to the app, when found same const value the compiler will confused about string declaration. We split the module and app using prefix. Another const in this layer we can store endpoint class that contains all endpoint API needed by the project.

## Data
Contains class for managerial data from network or local. There are sub layer from data layer:
- [Datasource](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#datasources)
- [Mappers](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#mappers)
- [Models](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#models)
- [Repositories](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#repositories-implementation)

### Datasources
Low level to communication direct with client for network or local storage. There will abstract and implementation class. Abstract class used for testing.

### Mappers
Contains all class to map from models under data with entity under domain.

### Models
Contains class representation for data communication from network or local. Model class can contains another platform/third party.

### Repositories Implementation
Contains implementation class of repository as bridge communication from models to entity.

## Domain
Contains class for business rules or business proccess:
- [Entities](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#entities)
- [Repositories](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#repositories)
- [Usecases](https://github.com/chandrabezzo/xenshop/wiki/Clean-Architecture#usecases)

### Entities

### Repositories

### Usecases

## Presentation

## Util