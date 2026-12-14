# Trash Panda
![alt text](https://github.com/robweber/trash-panda/raw/main/install/monitor_dashboard.png "Dashboard Screen")
[![PEP8](https://img.shields.io/badge/code%20style-pep8-orange.svg)](https://www.python.org/dev/peps/pep-0008/)
[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg)](https://github.com/RichardLitt/standard-readme)

This is a _very_ basic monitoring and documentation solution meant for simple home use. It will monitor the status of IP systems and services in a simple dashboard. Some basic service and device type definitions are supplied; however more can be added by altering the YAML configuration files.

## Table of Contents

- [Install](#install)
- [Usage](#usage)
- [Dashboard](#dashboard)
  - [Issues](#issues)
  - [Tags](#tags)
  - [Performance Data](#performance-data)
- [Config File](#config-file)
  - [Global Configuration](#global-configuration)
  - [Secrets File](#secrets-file)
  - [Notifications](#notifications)
  - [Website Options](#website-options)
- [Services](#services)
- [Host Types](#host-types)
- [Host Definitions](#host-definitions)
  - [Optional Attributes](#optional-attributes)
- [Service Tags](#service-tags)
- [Host Documentation](#host-documentation)
  - [Direct Documentation Links](#direct-documentation-links)
- [Vault](#vault)
  - [Using Vault](#using-vault)
  - [Vault Host Matching](#vault-host-matching)
- [Templating](#templating)
  - [Host](#host)
  - [Service](#service)
  - [Script Paths](#script-paths)
  - [Custom Functions](#custom-functions)
- [API](#api)
- [Watchdog](#watchdog)
- [Credits](#credits)
- [License](#license)

## Install

Install the repository according to the instructions in the [Install](install/Install.md) guide. Once this is done you can proceed to the Usage section.

## Usage

Before the program can be used services, device types, and hosts need to be configured in the `monitor.yaml` file created during the install. Detailed instructions for how to do this are below. Running the program must be done with `sudo` as root privileges are needed to bind to a socket. Once running the dashboard page will be available at `http://server_ip:5000/`. _Note the port may be different if you change it using the arguments below._

```
sudo .venv/bin/python3 trash-panda.py
```

You can also specify the `-c` flag to read in a config file instead of passing in arguments from the command line.

```
sudo .venv/bin/python3 trash-panda.py -c /path/to/config.conf
```

A full list of arguments can be found by using the `-h` flag.

```
.venv/bin/python3 trash-panda.py -h

usage: trash-panda.py [-h] [-c CONFIG] [-f FILE] [-p PORT] [-d DATABASE] [-D]

Trash Panda

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Path to custom config file
  -f FILE, --file FILE  Path to the config file for the host data,
                        conf/monitor.yaml by default
  -p PORT, --port PORT  Port number to run the web server on, 5000 by default
  -d DATABASE, --database DATABASE
                        IP or hostname of Redis database, 127.0.0.1 by default
  -D, --debug           If the program should run in debug mode

```

## Dashboard

Once running the dashboard page can be loaded. The Overview page will display all currently configured hosts and their overall status. If the host is down, or any configured service unavailable, the overall status will change. Pages displaying status information are refreshed every __15 seconds__. Data will change depending on the update interval set when the program is loaded.

Clicking on a host name will show you more information about that device. Individual services will be listed along with any output to indicate their current status. Clicking a service name will show you all services of that type across all hosts. From the host status page a check of all services can be also forced, or notifications temporarily silenced. If configured, a management page for the host can also be launched from here. For additional flexibility more host information can be displayed in the [documentation](#host-documentation) tab via custom Markdown files.

### Issues

In the Dashboards menu you can find a link to the Issues dashboard. This page shows all services that currently are in either a warning or critical state.

### Host and Service Tags

Tags can be configured for both hosts and services to group related entities. Host Tags will show all tags assigned to hosts while service tags show all tags assigned to services. Tags will also be shown on the Host Status page for each device. [Tags](#tags) must be defined prior to being used.

### Performance Data

Any [service](#services) that returns performance data will have it logged with a timestamp for each data point. Performance data is parsed according to the [Nagios specification](https://nagios-plugins.org/doc/guidelines.html#AEN200) for performance data. Services that have data available will show a chart icon beneath the service. Clicking the chart will load the performance data graphs.

On the Performance Data page line charts are rendered for any performance metrics available for that service. These can be shown in different time increments, by default the last 60 minutes are shown. Areas of the chart can be selected to zoom in on specific time periods. When available, warning and critical values are also drawn on the chart.

## Config File

The monitor file is where the configuration is set for services, device type, and host definitions which are loaded when the program starts. This config is done using YAML. The sections below are all needed but can be separated into their own files for ease of readability. Look at the example file `install/monitor_example.yaml` for a full example. Errors in syntax will be flagged on startup.

* config - items that control the overall configuration of the monitor service
* services - an array of service definitions that can be included in device types or individual hosts
* types - definitions for specific device types and required configuration variables needed.
* hosts - a list of the actual hosts to be monitored on the network. Each one must inherit a device type but can add their own service checks.
* tags - definitions for any [service tags](#service-tags)

Example file where these are imported from separate files:
```
config: !include conf/config.yaml
secrets: !include conf/secrets.yaml
services: !include conf/services.yaml
types: !include conf/types.yaml
hosts: !include conf/hosts.yaml
```

### Global Configuration

Global configuration options are set under the `config` key in the YAML configuration file. Some have defaults set and can be omitted if not needed.

```
config:
  default_interval: 3
  service_check_attempts: 3
  check_on_startup: True
  docs_dir: docs
  jinja_constants:
    CUSTOM_PATH: /path/
  notify:
    type: log
  vault:
    enabled: false
    path: conf/passwords.kdbx
  web:
    editor:
      read_only: False
    landing_page_text: "Custom text to display on the landing page"
    top_nav:
      style:
        type: button
        color: gray
      links:
        - name: Test Link
          url: /dashboard/docs/test-link
          new_tab: False
```

* default_interval - the default host check interval, in minutes. This will default to 3 unless changed. [Individual hosts](#host-types) can set their own interval if needed. At runtime this value is randomly adjusted +/- 60 seconds to help spread load.
* service_check_attempts: how many times a service should be checked before confirming a warning or critical state. [Individual hosts](#host-types). Default is 3, set this to 1 to automatically confirm state changes.
* check_on_startup - if hosts should all be checked immediately after startup. Defaults to True. If this is set to False, host checks will start on their normal interval from the program start time.
* docs_dir - directory containing host documentation files, defaults to `docs`.
* jinja_constants - a list of key:value pairs that will be passed to the [Jinja templating engine](#templating). These can be things like commonly used system paths or referenced names used in defining host or service values.
* notifier - defines a notification channel, see more below
* vault - enables or disables the [KeePass vault integration](#vault)
* web - customizations for the [web interface](#website-options), all of these are optional

### Notifications

By default the system will not send any notifications, but there is support for some built-in notification methods. These can be defined in the `config` section of the YAML file by creating a `notifications` option. One, or more, notification types can be specified. By default notifications will be sent to `all` configured types, however a `primary` type can be specified that will be used by default unless another is specified at the host or service level. A special `none` type can also be used to specify no notifications. This is useful at the host or service level.

Notifications are triggered on host status (up/down) changes or service status changes each time a check is run. Services must be in a CONFIRMED state before a notification is sent. Services are in an UNCONFIRMED state when either a warning or critical state has not reached the `service_check_attempts` threshold described above. It is possible to temporarily silence notifications using the web interface or [API](#api).

Additional notification types can be defined by extending the `MonitorNotification` class. Built-in notification types are listed below. Authentication information can be stored within the [secrets file][#secrets-file].

__Email Notifier__ - sends notifications to an email address. Requires a valid SMTP server to route the mail through. Can be something like Gmail if valid permissions are given to send mail through the account.
```
config:
  notifications:
    primary: email
    types:
      - type: email
        args:
          server: email.server.com
          port: 25  # could be different, check your outgoing mail server settings
          secure: True  # if False, make sure your server allows non-authenticated connections
          username: user  # if secure=True
          password: "{{ secrets.password }}"  # if secure=True
          sender: sender@email.server.com
          recipient: recipient@address.com
```

__Log Notifier__ - writes notification messages directly to the log. Optionally the `path` argument can be used to specify a custom log path for notification messages.
```
config:
  notifications:
    primary: all
    types:
      - type: log
        args:
          path: /path/to/custom.log
          propagate: True  # controls if notifications also written to root logger
```

__Pushover Notifier__ - sends messages through the [Pushover Notification Service](https://pushover.net/). A valid application key and user key are needed for your account and can be generated using [their instructions](https://pushover.net/api).
```
config:
  notifications:
    primary: none
    types:
      - type: pushover
        args:
          api_key: "{{ secrets.pushover_api_key }}"
          user_key: "{{ secrets.pushover_user_key }}"
```

__Webhook Notifier__ - sends a POST request to a given URL containing data from either the host or service affected.

```
config:
  notifications:
    primary: none
    types:
      - type: webhook
        args:
          url: https://url/path
```

When the webhook is trigered a POST request containing a JSON payload will be sent. For host notifications there will be a `host` key and for service notifications a `service` key.

```
{
  "type": "host"
  "host": {
    ... host data ...
  }
}
```

### Secrets File

There may be portions of the configuration for hosts or services that require the use of passwords, API keys, or other sensitive information. Segmenting this information into a separate `secrets.yaml` file can lock down these items in a more secure way. As shown in the example above the secrets file can be loaded using the same syntax as another other additional YAML file:

```
secrets: !include conf/secrets.yaml
```

The format of the secrets file is a simple key/value pair that specifies a name and then the password or other information you wish to reference. This file should have permissions set so that it read/written exclusively by the `root` user using:

```
chown root:root secrets.yaml
chmod 400 secrets.yaml
```

Referencing items in the secrets file is done via Jinja templates. You can reference secrets in the following areas:

* Notification parameters
* [Host][#host-definitions] `config` tag
* Host Service arguments

Examples of referencing a secret are available in the example files. In general they are used by adding `{{ secrets.key_value }}`.

### Website Options

Using the optional `web` key you can control some aspects of the web interface.

__Editor Options__

Using the `editor` key you can control if the editor page allows for config files to be editable or simply read only.

```
editor:
  read_only: False  # files are editable by default
```

__Landing Page Text__

The default text on the landing page can also be modified to give different information or instructions relevant to the system.

```
landing_page_text: "Custom text to display on the landing page"
```

__Top Nav Style__

The top navigation style can be modified using the `style` key. Two style types are supported:

* __button__ - the default style, a rounded button.
* __link__ - just a plain text link

Additionally the __button__ style can also include a __color__ option. Accepted values are:

* black
* blue
* gray
* green
* light_blue
* orange
* pink
* purple
* red
* yellow

```
web:
  top_nav:
    style:
      type: button
      color: gray  # only works with button type
```

__Top Nav Links__

You can add additional links to the top navigation menu by using `links` key. All custom links will be grouped together in a dropdown tab title "Links". This title can be changed via the `links_title` option.

Each link must include a name and URL. By default links will open in a new browser tab but this can be changed by setting `new_tab: False`. A common use case is linking directly to a custom page created with the [markdown documentation](#direct-documentation-links) feature.

```
web:
  top_nav:
    links_title: My Links  # optional, "Links" by default
    links:
      - name: Test Link
        url: /dashboard/docs/test-link
        new_tab: False  # this is an optional attribute
```

## Services

Services are defined in the __services__ section of the `monitor.yaml` file, or included as a separate file. Each service listed needs to include a name, path to the service check command, and a list of arguments that will be sent at runtime to perform the check. [Jinja templates](https://jinja.palletsprojects.com/en/3.0.x/templates/) can be used to expand variables from the host config. An example config to check a web service would be:

```
http:
  command: "{{ path(NAGIOS_PATH, 'check_http') }}"
  args:
    - "-H"
    - "{{ host.virtual_host }}"
    - "-p"
    - "{{ default(service.port, 80) }}"
    - "-u"
    - "{{ default(service.path, '/') }}"
```

Breaking this down the __command__ statement points to the path of the Nagios `check_http` command. The __args__ section defines arguments to be passed to this executable.

Within the arguments several custom variable placeholders and methods are used. These are available for all service definitions and are listed in the [Templating section](#templating). You can see that the host address is used; which is expanded at runtime. A default of port 80 is given but can be changed if the user sets the `service.port` variable on the host. Similarly the web path of `/` is given as a default but could be changed to something liked `/login` if the `services.path` variable is set.

### Modifying Service Output

By default service output text is filtered based on [Nagios performance data syntax](https://nagios-plugins.org/doc/guidelines.html#AEN200) so that performance data is not shown in the web interface. When using the [API](#api) the original output is stored in the `raw_text` attribute.

It is possible to define a custom `output_filter` for a service that parses the output text in a different way. This is useful if service check output has odd characters, or returns JSON responses. It is worth noting that modifying the output text does not affect the return code status in any way, it's just a way to produce more readable output. Templates can be used but only the following variables are available:

* `value` - The original service output. If Trash Panda detects that a string is JSON it will be automatically parsed prior to rendering the template.
* `return_code` - The service `return_code` as an integer 0-3.  
* Global variables set via `jinja_constants` in the [global config](#global-configuration).

## Host Types

Host types are a way to setup specific types of devices, such as a server or network switch. Each type can include service checks that you'd expect every device of this type to have. An example may be a Web Server device type that includes a status check on port 80 by default.

Device types can also define configuration variables that must be included in host configs so that service checks execute properly. Using the above example of an http command an example host type definition could be:

```
web_server:
  name: Web Server
  icon: server
  interval: 10
  notifier: log
  service_check_attempts: 2
  tags:
    - server
    - hardware
  ping_command:
    type: custom_ping
  config:
    virtual_host:
      required: True
  services:
    - type: http
      name: "Check Website"
```

The above defines a device type of __web_server__ that can be implemented by a host. The host must have the variable __virtual_host__ present, as it's used in the http service config; and also will automatically have the service check __http__ assigned to it.

Also of note are some optional variables.

* __interval__ - By default the global interval will be used, but individual device types, or individual hosts, can set their own.
* __config__ - a list of configuration options the Host must set
* __notifier__ - Again, by default the global notification type will be used but hosts types can set their own. This will apply to the host and all services under it.
* __service_check_attempts__ -  Override the global service check value with a custom value for this host
* __ping_command__ - Override the built in ICMP Ping check with a custom check defined in the [services](#services) list.
* __tags__ - a list of tags that apply to this host type. See the (tags documentation)[#tags]

## Host Definitions

Finally, the Service and Device Type definitions are put together into an actual host definition. This represents the actual device you wish to monitor on the network. Continuing with the web server example our host could look something like:

```
type: web_server
name: "My Web Server"
info: "A local webserver hosting a few sites"  # the info tag is optional
address: 192.168.0.2
management_page: "http://myserver:5000/admin"
config:
  virtual_host: "myserver"
services:
  - type: http
    name: "Admin Page"
    output_filter: "{{ value.trim() }}"
    args:
      port: 5000
      path: "/admin"
```

The above host will inherit the services from the __web_server__ type above but it also adds an additional http check on port 5000 for a different site. Both of these will be checked at run time. Any variables available within the Host Type can be overridden by an individual host as well (icon, check interval, etc).

### Optional Host Attributes

The following attributes are useful, but not necessary, for any host definition:
* __id__ - defaults to a slugified version of the name (`my-web-server` in example), but can be set specifically using the id value
* __icon__ - a custom icon from [Material Design Icons](https://materialdesignicons.com/)
* __info__ - any additional information on this device you want displayed on the Dashboard page.
* __management_page__ - the full URL to web management for this device, if it exists
* __config__ - additional configuration values for this host that can be used as part of service checks
* __interval__ - the check interval, if different than the global value
* __service_check_attempts__ - how many service checks to confirm warning/critical states. Only needed if different than the global value.
* __ping_command__ - by default an ICMP ping command is sent to all hosts to verify they are online. This can be changed via a custom `ping_command` service to detect if the host is alive utilizing a different method.

## Tags

Tags are a grouping feature that can be applied to hosts or services. They allow you to easily create separate dashboards for grouped devices or services that match the tag. A example use case for this is a Disk Space service that may be applied to multiple hosts. By applying a tag to each service you can see the status of all the Disk Space services for each host in one place instead of looking at them individually. Another use for this could be tagging all host devices that are key Infrastructure so you can quickly see them all in one Dashboard. Both services and hosts can have multiple tags.

Before applying tags they must be setup within the main configuration with the `tags` key. By default all tags are black. Valid colors are the same as the [Top Nav Style colors](#website-options).

```
tags:
  hardware:
    name: Physical Hardware
  server:
    name: Server
    color: yellow
  website:
    name: Website
    tag: light_blue
```

Adding a tag can be done when creating either the [Host Type](#host-types) or [Host definition](#host-definitions). Host level tags are inherited and additive. Tags added at the Host Type level are added to any found in the specific host. The first host tag is the _primary tag_ for the host.

At first glance it may seem that there are two ways to organize hosts, types and tags. There are subtle differences to each. A [Host Type](#host-types) is an inheritance mechanism for quickly templating and creating Host definitions. A type is best thought of as a parent template that pushes configuration options down to similar child devices. These options are things like icons, groups, and services. A [Host Tag](#tags) is a logical grouping of hosts or services for any purpose. They could share similar host types, be a part of the same physical area, or separate physical vs virtual devices. Host groups are also viewable in dashboards or via the API.

## Host Documentation

On every host status page there is a tab for the configured services, and host documentation. The documentation tab is an optional feature that can pull host information from a Markdown file for that host. By default the location of these files is in the `docs` directory, but this can be changed in the [config file](#global-configuration).

To work properly the documentation file should have the same ID as the host and end in `.md`. For a host named __My Web Server__ the file would be the slugified version of the host __my-web-server.md__. This is the same as the host id returned by the [API](#api) or found in the browser path when viewing the host status.

### Service Hyperlinks

Within a host's documentation file you can use markdown headers to automatically link service status information with it's corresponding documentation. For example, if a Service exists with the name __Web Service__, creating a documentation header `## Web Service` will automatically generate a bookmark link on the Host Status page to quick link directly to that spot in the documentation. The example documentation file in the `docs/` directory illustrates this.

### Direct Documentation Links

An endpoint `/dashboard/docs/<filename>` exists to load and render any Markdown file from the docs directory. These can be linked together to create a rudimentary wiki page or other type of custom documentation for display via Markdown parsing. Coupled with [custom nav links](#website-options) these can be accessed on any page. The link for a file `information.md` within the docs directory would be `/dashboard/docs/information`. As with host documentation filenames are assumed to be in a slugified format.

## Vault

While you certainly could, it is not a good idea to store authentication information within the [host documentation](#host-documentation) system. Trash Panda can read files generated by the [KeePassXC](https://keepassxc.org/) local password management system. This functionality is disabled by default but can be enabled in the [global config](#global-configuration).

This integration is not meant to expose all KeepPass information but will show username/password information. Entries should continue to be managed within the KeePass GUI or other KeePass management clients.

### Using Vault

Once enabled, a Vault tab will appear on each host status page. You can unlock your KeePass Vault file through this tab, or through the configuration menu. When unlocked the Vault page will show all entries in your KeePass vault. Individual host pages will show matching entries for that host using [tag matching](#vault-host-matching). The vault will remain unlocked for a period of one hour or until you lock it through the configuration menu.

### Vault Host Matching

Host status pages attempt to find matching host and service level entries within the Vault. These are matched using the following criteria:

Host entries are discovered through entry tagging. If you have a host named __My Web Server__, tag any entries in your Vault with a tag called __My Web Server__ to indicate that they should be matched with this host. The tag is irrelevant of any KeePass grouping you may have entries filed under. Trash Panda will show all entries matching the host tag under the Vault tab when viewing the host status page.

If an entry is matched with a Host through tagging, it can further be matched with a Service as well. If the entry name matches the service name a special unlock icon will be displayed in the services list. This is just a shortcut to quickly copy the password for the service without having to switch to the Vault tab.

## Templating

When expanding templates for service check variables there are a few global variables and custom functions available. Global variables can be added to by setting values in the `jinja_constants` section of the [global config](#global-configuration). Check the [example config file](https://github.com/robweber/trash-panda/blob/main/install/monitor_example.yaml) to see how these can be used within host and service configurations.

### Host

The `host` variable is a dictionary containing any configuration listed for the host under the `config` section. Additionally `host.address` will always contain the host address.

### Service

The `service` variable is a dictionary containing any configuration listed for the service specifically as defined in the host definition.

### Script Paths

The OS path to both the Nagios default scripts and the `check_scripts` directory of the trash-panda repo are available as shortcuts for command paths. A default is set but you can override these by using the same name as `jinja_constants` values in the [global config](#global-configuration).

* NAGIOS_PATH - default is `/usr/lib/nagios/plugins/`
* SCRIPTS_PATH - path to [trash-panda-scripts](https://github.com/robweber/trash-panda-scripts) directory, default is `../trash-panda-scripts`

### Custom Functions

The following custom functions are available in addition to any standard [Jinja templating functions](https://jinja.palletsprojects.com/en/3.0.x/templates/#list-of-global-functions).

* `path()` - this is a shortcut for the Python os.path.join() method to easily join paths together.
* `default()` - allows for setting a default in cases where the user may or may not set a variable. If the user variable doesn't exist the default is used.

## API

For integration with other systems the API can be used. Documentation for the API can be accessed at `http://SERVER_IP:PORT/api/docs`. To decode the status return codes use the following:

* 0 - OK, everything normal
* 1 - Warning, potential problem
* 2 - Critical, definitely a problem
* 3 - Unknown, issue running host or service check

The status codes are determined by the settings for the device and the output of the various check utilities. Note that for service check related data, Performance Data information (`perf_data`) is available if the check command returns it. This is parsed according to the [Nagios performance data](https://nagios-plugins.org/doc/guidelines.html#AEN200) standard. If there isn't any performance data the key will not exist for that service.

## Watchdog

Trash Panda will check if defined hosts and services are running, but what keeps track of Trash Panda? The `watchdog.py` script can be used to externally check the Trash Panda web service via the [health api](#api) endpoint. This script should be setup to run via a cron job and can read in the main YAML config file to trigger monitoring notifications. If the health service is either not running, or it reports that the monitoring system checker is not running, a notification will be sent using the configured notifier from the YAML file. When the service returns to normal operation a recovery notification is also sent.

```
.venv/bin/python3 watchdog.py -c conf/monitor.yaml
```

Once a notification is sent a flag file is created in the Trash Panda repo directory named `.service_down`. This file prevents further notifications and will be deleted when the Trash Panda service recovers.

## Credits

The following projects used within this project and contributed most of the heavy lifting in getting it completed.

* [Bootstrap](https://getbootstrap.com/) - web frontend toolkit
* [Cerebrus](https://docs.python-cerberus.org/en/stable/) - used for YAML data validation
* [Chart.js](https://www.chartjs.org/) - Performance data charts
* [FastAPI](https://fastapi.tiangolo.com/) - API backend and documentation
* [Flask](https://flask.palletsprojects.com/en/2.1.x/#) - a micro web framework for Python
* [Jinja](https://palletsprojects.com/p/jinja/) - templating engine
* [JQuery](https://jquery.com/) - Javascript library
* [Material Design Icons](https://materialdesignicons.com/) - open source web icons
* [pykeepass](https://github.com/libkeepass/pykeepass) - KeePassXC Python library
* [Twemoji](https://github.com/twitter/twemoji) - Twitter Open Source Emojis (Trash Panda Logo)

## License

[GPLv3](https://github.com/robweber/trash-panda/blob/main/LICENSE)
