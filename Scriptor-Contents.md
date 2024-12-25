Once you have included the `gml-scriptor.yymps` file in your project or created a new project using the `gml-raptor-pro` template, you will find a folder named `gml-scriptor` within the `_gml_raptor_packages_` directory in the asset browser:

![image](https://github.com/user-attachments/assets/fe23e3ea-bcb6-46d1-b969-0dc4f4f22133)

All files are prefixed with either `Scriptor` (for classes) or `scriptor_` (for global functions) to minimize the risk of name-clashes with your project.\
There are only 2 Files, you will be interacting with directly:
* `Scriptor` (the main class)
* `ScriptorGml` in case, you need to extend the available `gml` functions (see [[Call a gml Function]])

As scriptor is a `raptor-pro` component, you also receive two modules:
* The `raptor` module and
* The `logger` module

Both modules offer some functionality of raptor to be available in your scripts.\
You can create and add as many modules as you like. More on that in [[Create Your Own Modules]].

