## Overview

On the left pane under your project is 'Sites and Settings' where you can deploy new websites configurations. There are three general options for this:
* Create Site as Empty Folder (blank)
* Create Site From Default Template
* Create Site From User Template

The empty folder option may seem like it is just as easy as creating a new folder manually but it will add the folder plus a mapping configuration in the project config file so it is recommended to use the UI option even if creating a blank empty folder to start from. Creating a folder on it's own will not show up as a site in your project. A reason for this is you may want to create a folder in your project folder for classes / modules, configurations, etc. that you do not want directly accessible from the client browser. If wat to copy over a static website content you can start with a blank folder and then copy those files into it (see website mapping settings). 

![wiki_project_new_site](https://user-images.githubusercontent.com/106497543/227072644-167282ec-df13-49ce-985e-21eaab2e8ec3.png)

## Create Website

For this example, we will use the 'Create Site From Default Template' (middle button), which is a general use static website. It contains some basic HTML, CSS, JavaScript placeholder file, images, 404 error page and general configuration.

![wiki_project_new_site_create](https://user-images.githubusercontent.com/106497543/227074515-0c03cbcd-6707-4dc7-ae9f-22d25ffe566a.png)

When the site is created, it will show up under the 'Websites' table below. Beside the new website 'www-v1' there are three buttons (underlined in red in the diagram below) allowing you to rename the site, clone it if you want to make some changes but not delete the old one, and delete if you want to remove it. You can create as many sites as you like under your project however keep in mind portability if promoting your project code to other environments of different servers. Only create the sites under the project that are intended to stay together. 

![wiki_project_site_created](https://user-images.githubusercontent.com/106497543/227075068-a69a0ba3-fa32-4514-b720-2417950fda6f.png)
