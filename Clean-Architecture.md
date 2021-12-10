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

## Domain

## Presentation

## Util