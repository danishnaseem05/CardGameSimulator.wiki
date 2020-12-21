Following are the first time setup instructions for the React/Webpack build being used by the frontend of this application.

1. Run `sudo su` in the terminal to switch to the root account if you are not root already
2. Make sure that after you have pulled the application, you run `bundle install` to install the new dependencies.
3. The next step is to install the newest stable version of node on your machine. If node has not been installed at all on your machine, you can follow [this link](https://github.com/nodesource/distributions/blob/master/README.md#debinstall) to get it downloaded and installed. If you are already at the newest stable version, this step can be skipped. This can be done through the use of the following commands:   
```
bundle exec yarn cache clean -f
bundle exec yarn global add n 
bundle exec n stable
``` 
If you run into an issue of yarn not being installed, please contact the original poster of this tutorial (austin-strom@uiowa.edu) for further configuration options.  
4. The next step of the process, following the installation of a new node version, is to run `bundle exec yarn install` to install the required node modules.  
5. The final step will be to compile the js files to create a manifest file. This can be done using the command `bundle exec rails webpacker:compile`.  
6. Following this, the setup should be complete and the command `rails server` should execute the app correctly.

_Note: The added webpacker.yml file adds the configurations for webpack. At it's current state, the app is compiled upon application load. This ensures that there will always be the latest js data loaded. That being said, in the dev and test environment, it will take longer to start the application right off the bat. After the initial load, it will not load again while testing for that iteration. If this becomes an issue, we can change the way that loading happens. If changes are made to the webpack config, the webpack server will need to be run to modify those changes in the `manifest.json` file. If an empty manifest file error appears on run, the command ```./bin/webpack-dev-server``` will need to be run in the root of the project to create it. This is also detailed at the top of the webpacker.yml file._



