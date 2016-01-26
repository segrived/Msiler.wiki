## Msiler 2.0
### Changes
* Grid splitter height was increased

## Mailer 2.0 RC
### Bugs fixed
* Fixed freeze by disabling hyperlink detection in AvalonEdit

### Changes
* Removed generic indicator (like `1) from type name part

## Msiler 2.0 Beta 3
### New features
* New option: Display function names in listing. If true, function name will be prepended to bytecode listing.
* Show parameters list after function name in method list

### Bugs fixed
* Bytecode listing is not updated between solution change/reopen
* Overloaded functions shown same listing

### Changes
* Performance: Check assembly last write date instead of MD5 hash

## Msiler 2.0 Beta 2
### New features
* Option to display offsets as decimal numbers instead of HEX
* Display simple documentation and options/github links when solution is not opened or project is not built

### Bugs fixed
* Theme does not apply immediately on options change
* Bytecode listing does not shown after unloading and rebuilding project without any changes
* Fixed some mispelled words

#### Changes
* Added "About" windows
* Updated VSIX preview
* Some refactoring and code cleanup

## Msiler 2.0 Beta 1
### New features
* Copy listing feature (```CTRL+C``` or from context menu)
* Implemented proper Visual Studio color theme detection (dark or light)
* Implemented options dialog page with some extension options

#### Syntax highlighting
* Numbers highlighting (includes HEX values)
* String highlighting (with ```ldstr``` OpCode)
* Built-in types highlighting (https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx)

#### New options

##### Gloabal options
* **Update listing only if toolbox is visible** - if enabled, bytecode listing will be updated, only if Msiler windows is visible. It can be useful, because hidden Msiler window will not perform any actions. This feature should be disabled, if you has Msiler as background tab (for example), because in this case bytecode content will not be updated. *(default: true)*

##### User interface
* **Font name**: Bytecode listing font name *(default: Consolas)*
* **Font size**: Bytecode listing font size *(default: 12)*
* **Show line numbers**: if enabled line numbers will be displayed *(default: true)*
* **Color theme**: color theme can be selected manually. This option can be useful if you use non-standard Visual Studio themes *(default: Auto)*

##### Excluded methods
Some methods now can be excluded from method list:
* **Exclude getters/setters** - generated getters/setters (methods started with ```get_``` or ```set_```) will be excluded from method list *(default: false)*
* **Exclude special (anonymous) methods** - anonymous methods (methods contains ```<``` and ```>``` characters in names) will be excluded from method list *(default: false)*
* **Exclude constructors** - contructors (```.ctor``` methods) will be excluded from method list *(default: false)*

##### Listing generation options
* **Ignore NOPs** - if true, extension will ignore all NOP instructions (```0x00``` bytes) *(default: false)*
* **Display numbers as HEX values** - if true, numbers in listing will be displayed as hex values (for example ```123``` will be displayed as ```0x7B```) *(default: false)*
* **Simplify function names** - if true, function names will be simplified (experimental)  *(default: false)*
* **Upcased instruction names** - if true, all OpCode names will be upcased (```ldarg.0``` will be displayed as ```LDARG.0```) *(default: false)*
* **Align listing** - if true, all instructions in listing will be aliged *(default: false)*

Example: *With disabled option*
```
IL_0010 brtrue.s IL_0026
IL_0012 call WTManager.ConfigManager.get_Preferences
IL_0017 callvirt WTManager.Preferences.get_EditorPath
IL_001C call System.IO.File.Exists
IL_0021 ldc.i4.0
```

*With enabled option*
```
IL_0010 brtrue.s   IL_0026
IL_0012 call       WTManager.ConfigManager.get_Preferences
IL_0017 callvirt   WTManager.Preferences.get_EditorPath
IL_001C call       System.IO.File.Exists
IL_0021 ldc.i4.0
```

### Bug fixed
* When no solution project(s) files is opened, extension throw an exception. Now, active startup project will be disassembled.

### Changes
* New extension icon
* Bottom tooltip with OpCode information was removed
* Current function name between methods list and bytecode listing was removed

## Msiler 1.1
* Visual Studio 2015 support (was tested in RC version)
* Hide nop instructions feature
* Clear processed data on solution unload
* Process asembly only if Msiler tool window is visible
* Do not reanalyse data if output assembly was not changed
* Simple function names instead of full signatures
* Other fixes and optimizations

## Msiler 1.0
First version