You will need to have an up to date version of ruby installed.
On Windows - You will need to install [MinGW](http://sourceforge.net/projects/mingwbuilds/).
This is necessary because it ensures an easy way to compile and test across the various platforms (Windows, MacOS, and Linux) You can check the current build status on the [build server](http://build.fubu-project.org/project.html?projectId=project63).

You will also need the bundler gem
`gem install bundler --no-rdoc --no-ri`

Then from the root directory
`bundle install`

To compile and run the unit tests
`rake`

To compile, run the unit tests and produce the nuget package
`rake ci`

For a list of other useful tasks
`rake -T`