## IDE - Visual Studio Code
We started with the VSCode build of [headmelted](https://github.com/headmelted/codebuilds) so thanks for that great support! Now, Microsoft has added [official support](https://devblogs.microsoft.com/cppblog/visual-studio-code-c-extension-arm-and-arm64-support/) for VSCode running on ARM64 so we will switch to that and fully recommend the IDE for dev purposes. Just follow the instructions on [this](https://packagecloud.io/swift-arm/vscode/packages/ubuntu/bionic/code_1.54.1-1614897497_arm64.deb) webpage to install VS Code!

### Extensions
We suggest using the following extensions for ROS package development and debugging (in no particular order):
* C / C++
* CMake Tools
* ROS
* Prettier - Code Formatter
* Python
* view-readme

### Tips using VSCode
* ```Ctrl```+```Shift```+```V``` for opening the ReadMe Preview


### Tips using the Terminal
* ```Ctrl```+```C``` for closing/exiting running processes
* ```Tab```+```Tab``` doing it twice in a short time shows possible inputs

## Python3 Extensions
### Static Code Analysis
* [mypy](http://mypy-lang.org/) ```pip3 install mypy```

Run ```mypy path/to/file.py``` to see what hints you are missing and list violations of PEP484

* [pylint](https://pypi.org/project/pylint/) ```pip3 install pylint```

Run ```pylint path/to/file.py``` or ```black path/to/package``` to get a list of PEP8 violations to see what can be improved

* [black](https://github.com/psf/black) ```pip3 install git+git://github.com/psf/black```

Run ```black path/to/package``` to auto-refactor the code to common style guidelines

To be Continued...