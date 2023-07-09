How to set up and use `mond package`

# Pre-requisites

Read the Rainmeter [distributing skins](https://docs.rainmeter.net/manual/distributing-skins/) guide. `mond package` essentially replaces the skin packager GUI.

Install the [mond cli](https://github.com/meters-on-demand/cli/releases/latest/).

Create a 400x60 .bmp header image (optional)

Take note of the variable file(s) of your skin (optional)

# Usage 

Run `mond package` in your skins #ROOTCONFIGPATH# or with `-Config` specifying the root config. eg. `mond package -Config Mondtholomew`. Because Rainmeter requires the `Author` field be set, `package` uses your windows username as the Author by default.

The packager will automatically read the skins MonD.inc file and use the information in it. It will also scan every .inc and .ini file to see which Plugins your skin uses. These plugins must be available in `#SKINSPATH#\@Vault` (Rainmeter automatically adds installed plugins there).

If you don't have a MonD.inc or want to override it, you can supply all or some of the information through command line parameters.

## Using MonD.inc

Place or create MonD.inc in either `#ROOTCONFIG#` or `#@#`. If you also want to set it up for publishing your skin on Meters on Demand, see the [publishing guide](https://github.com/meters-on-demand/mond-api/wiki/Adding-skins).

You do not need to add your skin to Meters on Demand to use `mond package`.

Here's an example MonD.inc file for packaging:

```ini
[MonD]
SkinName=Mondtholomew
Author=Reisir
Version=v1.3.0
HeaderImage=#@#mondtholomew.bmp
VariableFiles=Mondtholomew\@Resources\Variables.inc | Mondtholomew\@Resources\Cordinates.inc
LoadType=Layout
Load=Mondtholomew
```

### ⚠️ Notice ⚠️
You may use the variable `#@#` (eg. `Mondtholomew\@Resources\mondtholomew.bmp` => `#@#mondtholomew.bmp`) in `HeaderImage` and in `VariableFiles`. You may **NOT** use any other Rainmeter variable. `mond` is a separate tool from Rainmeter and it cannot read your skins variables. Yet.

## Using command line parameters

You can override the defaults and the configuration file with command line parameters like `-Author <name>`. For complex or repeated packaging, it's recommended to use the configuration file.

Example command supplying all of the information with parameters:

```ps1
mond package -Config Mondtholomew -Author Reisir -PackageVersion v1.3.0 -HeaderImage 'Mondtholomew\@Resources\mondtholomew.bmp' -VariableFiles 'Mondtholomew\@Resources\Variables.inc' -LoadType Layout -Load Mondtholomew
```

# All package options

| Option           | Override            | Description                                                                                                                                                                                 |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SkinName         | `-Config`           | The name of the #ROOTCONFIG# of your skin. So the name of your folder in Skins.                                                                                                             |
| Author           | `-Author`           | The author displayed in the skin installer dialog.                                                                                                                                          |
| Version          | `-PackageVersion`   | The version displayed in the skin installer dialog.                                                                                                                                         |
| LoadType         | `-LoadType`         | What to load after installation, either "Skin" or "Layout". Requires Load to be set to work.                                                                                                |
| Load             | `-Load`             | The name of the config or layout to load. Requires LoadType to be set to work.                                                                                                              |
| VariableFiles    | `-VariableFiles`    | List of pipe separated variable files, relative to #SKINSPATH# eg. `Mondtholomew\@Resources\Variables.inc`. See [distributing skins](https://docs.rainmeter.net/manual/distributing-skins/) |
| MinimumRainmeter | `-MinimumRainmeter` | The minimum version of Rainmeter required to install your skin. Defaults to "4.5.17".                                                                                                       |
| MinimumWindows   | `-MinimumWindows`   | The minimum version of Windows required to install your skin. Defaults to "5.1" which is Windows XP.                                                                                        |
| HeaderImage      | `-HeaderImage`      | The path to your header image. Either a full path or a #SKINSPATH# relative one. So `D:\Images\Header.bmp` or `Mondtholomew\@Resources\Header.bmp`                                          |
| Exclude          | `-Exclude`          | A \| or , separated list of files to not include in the package. Always ignores `.git` and `.gitignore`.                                                                                    |
|                  | `-OutPath`          | Complete or relative path to save the final output to.                                                                                                                                      |
|                  | `-OutFile`          | Filename of the .rmskin to be created, saved to OutDirectory.                                                                                                                               |
|                  | `-OutDirectory`     | Output directory where packaged .rmskins are moved. Defaults to `%USERPROFILE%\Desktop`                                                                                                     |

# Disclaimer:

By using `mond package` you agree to it bundling in the following image into your skins `@Resources` directory

[![image](https://github.com/meters-on-demand/cli/assets/93496808/7f2ee5a2-b32a-4dd7-b663-5888ddfaddc3)](https://www.newgrounds.com/art/view/whygena-draws/just-a-taste)
