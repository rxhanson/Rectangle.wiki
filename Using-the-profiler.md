## Get the project running in Xcode (Skip this if you already have it running in Xcode)

1. Clone the repo
1. Make sure CocoaPods is installed and up to date on your machine (sudo gem install cocoapods).
1. Execute pod install the root directory of the project.
1. Open the generated xcworkspace file (open Rectangle.xcworkspace).
1. Make sure the app runs

## Run the Profiler
1. Select **Product | Profile** (cmd+I) in Xcode's menu.
1. Select **Time Profiler**
1. Hit the record button

When the app's CPU usage spikes and the app hangs, you can stop the profiler.
Save the trace (File | Save) and send it to me at ryan@ryanhanson.dev.