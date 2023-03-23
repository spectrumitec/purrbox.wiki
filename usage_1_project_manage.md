**placeholder - not completed**

## Overview

Creating a new project will set up an empty folder with a project configuration file used by the web server as a starting point. There are no node package.json files created from 'npm init' or node modules installed at this level. At a very basic level it is treated as if you plan on building a static website. If planning to build an application you will most likely want to install your node modules and initialize from the base folder from the command line before continuing to create any websites via the Dev management UI. 

Also, before beginning, you may want to plan out how you intend to move project source between environments. If you create a project with multiple websites under your project like a web front end, application middle tier, they are not easily separated when moving source from a dev environment to a prod environment. It may require that you create multiple projects with a single website in each one so that you can promote your code from a single dev server to multiple production tiers. Having multiple websites under a single project might be something specific to a front end where you have a static site and some other front end sites under a sub domain name. Especially if sharing the same servers or container.

**NOTE:** Currently, a workaround for moving sites to a different project quickly is using the template function to export to template and deploy site from user template in a new project.

## Project Control Buttons

On the left pane at the top are four buttons:


## Create Project