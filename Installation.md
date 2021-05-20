# C-PAC_GUI install preparation
Before making a git-pull of C-PAC_GUI, please make sure that you've installed the following service/framework (newest version) on your local machine:
* A Unix system to build C-PAC_GUI
* [Yarn](https://classic.yarnpkg.com/en/docs/install/#debian-stable)

# Clone C-PAC_GUI
Run 
```shell
git pull https://github.com/radiome-lab/C-PAC_GUI.git
git checkout feature/progress-tracking
```
to clone and checkout the dev branch. 


# Install C-PAC_GUI with `yarn`
```shell
cd C-PAC_GUI/
yarn
yarn run link
yarn run dev:browser
```
The last command will run C-PAC_GUI at `localhost:1212`. You may apply this address in a browser (chrome/edge is recommended).


