## Overview

_rawdata-navigator_ is a web-based human-understandable interface dedicated to navigate through raw datasets. It draws downloaded segments on a map and a timeline, allowing to display information (geo-position, status, date and preview) for every pose of the segments. Segments can also be viewed as timelapse videos, where every frame is binded to its pose information.

## Dependencies

_rawdata-navigator_ has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __apache2__
* __php5__ (5.5.9, but must works since release 5.3.0)
* __php5-json__

## Installation

Go to Apache2's document root:

    $ cd /var/www/html/

Clone the repository using the command:

    $ git clone https://github.com/FoxelSA/rawdata-navigator.git

Your data mount-point must be accessible from Apache/PHP. Create a symbolic link named _data_ to your data mount-point (replace _/data/_ by anything according to your setup) in Apache2's document root:

    $ ln -s /data/ data