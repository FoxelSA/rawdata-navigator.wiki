## Datasets

On the upper left corner, the selector allows you to choose a raw dataset. They are splitted by camera MAC addresses and ordered by date. If available, a small and human-readable description is also displayed.

## Segments

Segments can be selected and displayed individualy or grouped. By default none is selected meaning every segment of the dataset shown must be displayed.

To select a single segment you can either click on the track of the segment, represented by the line connecting markers (poses), or click on the corresponding timeline block.

Using the timeline, you can also (de)select multiple segments by holding the _SHIFT_ or _CTRL_ key (depending on your browser) while clicking on timeline blocks. To quickly deselect all segments, simply click on the timeline background.

## Clusters

Clusters are a performance-oriented way to display multiple close markers (poses) on the map. They are represented by a number in a circle, indicating how many markers are gathered around this point.

Clicking on a cluster zooms the map and distribute it in independant markers or smaller clusters. If some markers shares the same geoposition, the cluster will zoom on it then explode each marker allowing the user to easily select them.

## Markers

Markers represents each pose of a segment, as an icon in a circle. Check icons means the pose is valid as all sensors images are available, warning icons means the pose is invalid because some sensors images are corrupted, while cross icons means the pose is invalid because some sensors images are not available.

Clicking on a marker displays information related to its pose like geo-position, status, date and preview. The preview can be coloured or grayscaled if the segment was processed without debaying. The preview itself is part of a timelapse video of the whole segment (valid poses only). Clicking on the preview plays the video - in an infinite loop - as the pose information and map position will be updated accordingly to the current videoframe.

Jumping from a pose to another of the same segment is possible from above the preview using the _PREV_ and _NEXT_ buttons which basically moves you one pose before of after the current one. You can also use the _JUMP TO_ text input by indicating the pose number you want to jump on then pressing the _ENTER_ key.

## Layers

Map layers (base maps) can be selected on the upper right corner of the screen.