#### Cloning the project
Execute this command in the location you would like to place the project:
  * `git clone https://github.com/LeslyGJ/quick-n-easy.git`

#### Required Sofware
To work on the iOS version Quick N' Easy project, you should install the following software:
  * [XCode version 7](https://developer.apple.com/download/more/)
    * XCode is the IDE used to develop the project
  * [cocoapods](https://cocoapods.org/)
    * Cocoapods is a dependency manager used to work with the Firebase dependencies for Swift
    * Cocoapods [guide](https://guides.cocoapods.org/using/using-cocoapods.html)

#### Setting up Cocoapods
  1. Install cocoapods command
    1. Run `sudo gem install cocoapods` from your terminal
      1. The cocoapods command is installed using Ruby with the gem command
  2. Set up project pods
    1. In the same directory as the **Podfile**, run `pod install`
    2. This may take a while depending on your internet connection, so please be patient
      1. You can add the `--verbose` option if you want to see the progress of the command
    3. The .xcworkspace file should now be generated and the project pods should be installed

#### Opening the project
The project should be opened by double-clicking the **quickneasy.xcworkspace** file. The .xcworkspace file should be located in the root directory of the project on your local computer.