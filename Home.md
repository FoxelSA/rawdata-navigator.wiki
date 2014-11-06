## Overview

_rawdata-navigator_ is a web-based human-understandable interface dedicated to navigate through raw datasets. It draws downloaded segments on a map and a timeline, allowing to display information (geo-position, status, date and preview) for every pose of the segments. Segments can also be viewed as timelapse videos, where every frame is binded to its pose information.

## Development

_rawdata-navigator_ is currently under development, the latest version is the latest available commit of the _master_ branch.

## Dependencies

_rawdata-navigator_ has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __apache2__
* __php5__ (5.5.9, but must works since release 5.3.0)__
* __php5-json__

## Installation

Go to Apache2's document root:

    $ cd /var/www/html/

Clone the repository using the command:

    $ git clone https://github.com/FoxelSA/rawdata-navigator.git

Create a symbolic link to your data mount-point (replace _/data/_ by anything according to your setup) in Apache2's document root:

    $ ln -s /data/ data

## Usage

Using your browser (either Firefox or Chromium/ Google Chrome), go to the following address:

    http://localhost/rawdata-navigator/

If the data mount-point is not _/data/_ on your setup, your can specify it using the _storage_ argument:

    http://localhost/rawdata-navigator/?storage=/your/data/mount-point/