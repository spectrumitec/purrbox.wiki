Placeholder

<p>The server folder structure is intended to help organize the system for easier management. The layout is as follows:</p><br />

<pre>
root folder
  &#9500; node_modules              Node modules installed during installation
  &#9500; server                    Main server folder contains UI source, classes, default files and SSL cert
  &#9474;   &#9500; class                 System classes
  &#9474;   &#9500; conf                  Configuration location for system classes (created on first server start from JWT config creation)
  &#9474;   &#9500; default_errors        Location of system default 404 and 500 error pages
  &#9474;   &#9500; default_file_types    Location of template file types (used when creating new files in Dev Management UI)
  &#9474;   &#9500; default_new_site      Location of default system template
  &#9474;   &#9500; localhost             Location of Dev Management UI
  &#9474;   &#9492; ssl_certs             SSL certificate location (see server_conf.json if creating SSL by different file names)
  &#9500; web_source                Location of all project folders
  &#9474;   &#9492; your_project          The project folder associated with the project tree
  &#9474;       &#9500; website_folder    The folder for each website defined under your project
  &#9474;       &#9492; config.json       The configuration file within your project containing all settings
  &#9500; web_templates             Location for any template created or downloaded (similar to project folder structure)
  &#9500; server_conf.json          Server configuration file
  &#9492; server_start.js           Server start script
</pre>