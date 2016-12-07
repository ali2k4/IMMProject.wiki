<strong>Displaying object code snippet:</strong>
```
awe.projections.add({ 
              id: 'menu_items',
              geometry: {shape: 'plane', height: 240, width: 240},
              position: {x: 0, y: 0, z: 0},
              rotation: {x: 90, z: 45},
              material: {
                type: 'lambert',
                color: 0x9999FF
              }
            }, {poi_id: 'marker'});
```

<strong>Adding video texture code snippet:</strong>
```
texture: {path: 'assets/yourvideo.webm'},
```
there are no videos in the repo (mau5v.webm) please download your own mp4/webm file

<strong>Types of devices applicable:</strong>
```
awe.events.add([{
              id: 'ar_tracking_marker',
              device_types: {
                pc: 1,
                android: 1
              },
```

<strong>register() unregister() are watching for marker:</strong>
```
register: function(handler) {
                window.addEventListener('ar_tracking_marker', handler, false);
              },
              unregister: function(handler) {
                window.removeEventListener('ar_tracking_marker', handler, false);
              },
```
<strong>Run code once marker ‘64’ is discovered:</strong>
```
handler: function(event) {
                if (event.detail) {
                  if (event.detail['64']) {
	//code that displays pane
}
//else not open if not marker not seen
```

<strong>awe.js to update scene:</strong>
```
awe.scene_needs_rendering = 1
```

<strong>When object ‘pane’ is clicked:<strong>
```
window.addEventListener('object_clicked', function(e) {
//switch statement
}
```

<strong>Switch statement used to introduce open and close menu intervals and placement of object:<strong>

```
switch (e.detail.projection_id) {
                case 'menu_items':
                  if (!fadein_appear) {
                    awe.projections.update({
                      data: {
                        animation: {
                          duration: 1
                        },
                        position: {x: -60, y: 35}
                      },
                      where: {id: 'ar_button_one'}
                    });
                        
                  } else {
                    awe.projections.update({
                      data: {
                        animation: {
                          duration: 1
                        },
                        position: {y: -31}
                      },
                      where: {id: 'ar_button_one'}
                    });

```