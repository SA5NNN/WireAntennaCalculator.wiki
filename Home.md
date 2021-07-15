Welcome to the WireAntennaCalculator wiki!

# Contributing
You are welcome to contribute to the project. Best is to discus first so code is not written without the ability to be acccepted.
You can also contribute by adding tests, reporting bugs or suggesting useful features.

## Source code organization
The WireAntennaCalculator is written in C# and WPF targetting .NET 4.8. It is currently using PRISM with Dryloc as a MVVM framework.

The main development is towards one single published version handled in the git repository https://github.com/SA5NNN/WireAntennaCalculator.git. The branch "main" is used as the default main track.

The solution currently consists of two projects, WireAntennaUI and WireAntennaSetup. The WireAntennaUI contains the application code and WireAntennaSetup is a MSIX packaging project use to generate an installer package that can be distributed to the end users.

The repository branch "WireAntennaSetup" contains the MSIX files needed for installing and updating the MSIX package. It is the bases for the projects github-pages: https://sa5nnn.github.io/WireAntennaCalculator/,  from where the public can install the application.

## Building
Visual Studio 2019 (latest updates) is used to develop the code and to build the release packages. You may have to install extra components to VS if e.g. the MSIX project type is not recognized.
The code is targeting plattform x64 in Debug and Release builds. Usually Debug is used for development and all releases are compiled as Release builds.

The MSIX requires a code signing certificate or it will not be able to generate a setup. You may already have one you can use, or you will have to create a self-signed and use that. You need to search the web for instructions on how to best do that.

## Your contribution
The best way to contibute is to communicate what you want to do, and have an agreement first. Then contribute code by pull requests from your locak fork and for bug reports and feature requests use the issue handling system in the project.
If you are unable to use git or are more interested in contributing to the Wiki, then you may provide content directly, perferably using the issue handling system so we can keep track for your donation.

## License rights and copyrights
Any contribution you make is a donation to the project and needs to follow the projects license agreement.

## Coding standard
What you see in the current files is the coding standard. We're using K&R style in an attempt to be able to see as much code as possible while working. This also means we we avoid unnessecary blank lines, adding them only where needed for readability.

We comment the code in a specific way:
* If it was hard to write, it must be easy to read (explain far fetched algorithms or code constructs).
* Comments describe WHY a change was made, not how. Git provides meta data and diffs of what you did automatically. It as no idea of why...
* Comments are as important as the code, spend time on it and think about the next programmer, can they understand your comments?
