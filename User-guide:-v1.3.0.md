## Usage

Using your browser, go to the following address:

    http://localhost/rawdata-navigator/

If the data mount-point is not _/data/_ on your setup, specify it using the _mountpoint_ argument:

    http://localhost/rawdata-navigator/?mountpoint=/your/data/mount-point/

## Datasets

On the top of the screen, the selector allows you to choose a raw dataset. They are ordered by decreasing date (allocation timestamp) independently of the camera to which it belongs, but the camera MAC address is displayed below the allocation timestamp. If available, a small and human-readable description is also displayed.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_datasets.png?raw=true" width="512" height="259" /></p>

## Segments

Segments are parts automatically detected of a dataset based on the acquisition logs. To improve readability of crossed and superposed segments they are represented by differentiated colors. Segments can be selected and displayed individualy or grouped. By default none are selected meaning every segment of the dataset shown must be displayed.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_segments.png?raw=true" width="512" height="300" /></p>

To select a single segment you can either click on the track of the segment, represented by the line connecting markers (poses), or click on the corresponding timeline block.

## Timeline

Segments are represented as blocks on the timeline showing acquisition starts to acquisition ends.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_timeline.png?raw=true" width="512" height="85" /></p>

When the mouse is over a segment a small tooltip is shown with a few information about the segment, like the total number of poses, the number of valid/ trashed and corrupted poses, GPS availability, splitting status, previews availability and type.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_timeline_tooltip.png?raw=true" width="512" height="71" /></p>

Left-click on a timeline block to select a specific segment and hide the others from the map. You can also (de)select multiple segments by holding the _SHIFT_ or _CTRL_ key (depending on your browser) while left-clicking on timeline blocks. Selected blocks are shown in yellow. To quickly deselect all segments (then have all segments back on the map), simply click on the timeline background.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_timeline_selection.png?raw=true" width="512" height="85" /></p>

Right-clicking a timeline block opens the information panel (see below) on the first valid pose of the segment video. If there is no video available, the information panel simply opens on the first pose of the segment.

## Clusters

Clusters are a performance-oriented way to display multiple close markers (poses) on the map. They are represented by a number in a circle, indicating how many markers are gathered around this point.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_clusters.png?raw=true" width="512" height="300" /></p>

Clicking on a cluster zooms the map and distribute it in independant markers or smaller clusters. If some markers shares the same geoposition, the cluster will zoom on it then explode each marker allowing the user to easily select them.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_spiderify.png?raw=true" width="512" height="300" /></p>

## Markers

Markers represents each pose of a segment, as an icon in a circle. Checked icons means the pose is valid as all sensors images are available, bug icons means the pose is invalid because some sensors images are corrupted, warning icons means the pose is invalid because some sensors images are not available, while gears icons means the associated MOV file has not been splitted.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_markers.png?raw=true" width="512" height="350" /></p>

## Information Panel

Clicking on a marker displays information related to its pose like geo-position, orientation, status, date, preview and a map overview of the segment it belongs to. The preview can be coloured or grayscaled if the segment was processed without debaying. The preview itself is part of a timelapse video of the whole segment (valid poses only). Clicking on the preview plays the video - in an infinite loop - as the pose information and map position will be updated accordingly to the current videoframe.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_infopanel.png?raw=true" width="512" height="543" /></p>

Jumping from a pose to another of the same segment is possible from above the preview using the left and right arrows on top of the information panel which basically moves you one pose before of after the current one. You can also jump to any pose you want by entering its pose number in the text input then pressing the _ENTER_ key.

Opened segment information panel is reflected in the timeline with bold borders.

## Layers

Map layers (base maps) can be selected on the upper right corner of the screen.

<p align="center"><img src="https://github.com/FoxelSA/rawdata-navigator/blob/master/doc/wiki/v1.3.0/img/interface_layers.png?raw=true" width="512" height="250" /></p>