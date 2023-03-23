**placeholder - not completed**

## Overview

Creating a new project will set up an empty folder with a project configuration file used by the web server as a starting point. There are no node package.json files created from 'npm init' or node modules installed at this level. At a very basic level it is treated as if you plan on building a static website. If planning to build an application you will most likely want to install your node modules and initialize from the base folder from the command line before continuing to create any websites via the Dev management UI. 

Also, before beginning, you may want to plan out how you intend to move project source between environments. If you create a project with multiple websites under your project like a web front end, application middle tier, they are not easily separated when moving source from a dev environment to a prod environment. It may require that you create multiple projects with a single website in each one so that you can promote your code from a single dev server to multiple production tiers. Having multiple websites under a single project might be something specific to a front end where you have a static site and some other front end sites under a sub domain name. Especially if sharing the same servers or container.

**NOTE:** Currently, a workaround for moving sites to a different project quickly is using the template function to export to template and deploy site from user template in a new project.

## Project Control Buttons

On the left pane at the top are four buttons:
1. New Project       Simply select to create a new project
2. New Template      Select an existing project that you would like to export as a template for use in new projects
3. Refresh Projects  Simply queries the web source folder and refreshes the UI project list
4. Delete Project    Select a project and choose delete button to remove

**NOTE:** Templates are potentially viable for uses where you want to create a fully functional static website, application or base code that would be used for developing new application. The templates get exported to a 'web_templates' directory in the server root path which can be pushed to GitHub repository. See templates management for more details.

## Create Project
To start, once logged into the UI, select the 'New Project' button.

![wiki_new_project_crop](https://user-images.githubusercontent.com/106497543/227069981-87677fb0-890f-4d34-a3fe-650ca68b1e5a.png)

Enter in the project name but use alphanumeric names. You can use underscores or dashes. Enter description and click 'Create'

![wiki_new_project_create_crop](https://user-images.githubusercontent.com/106497543/227070592-959938cf-9543-4b0d-a4c3-fce271f7019d.png)

Once created, you project will show up in the left tree

![wiki_new_project_added](https://user-images.githubusercontent.com/106497543/227070478-2dddb74a-2bad-47b6-99c4-83e27a57014e.png)

## Project Settings

Once your project is created, you can select it in the side navigation and will expand to allow you to manage aspects of your project's configuration. The main project selection has the following settings:
* Project settings allowing you to modify a description
* Enable / Disable is used for turning off DNS mapping to your project on the server
* Website preview is a vhost path under the Dev management UI path for testing your sites under development, site copies, etc.
* DNS FQDN mappings will display all FQDN mappings related to any environment. When clicking on them, it will resolve to your network DNS settings and resolve to whichever servers you have them setup to resolve to. Your server might be configured as a 'dev' environment so keep in mind when clicking these links you will open whatever is setup for DNS FQDN or if you have overridden your workstation to use a host file instead of DNS.

![wiki_new_project_settings](https://user-images.githubusercontent.com/106497543/227070684-8460bbd3-829e-402e-a26e-693512ee74a5.png)

