## CameraManager need to be Loaded BEFORE your package and imported in your script with
```
local CameraManager = ImportPackage("CameraManager")
```

## Functions

### CreateCamera(x, y, z[, rx, ry, rz])
* x, y, z : Camera Location
* rx, ry, rz : Camera Rotation
#### Returns the camera id, false on error

### CreateScreen(x, y, z[, rx, ry, rz, sx, sy, sz, camera_id])
* x, y, z : Screen Location
* rx, ry, rz : Screen Rotation
* sx, sy, sz : Screen Scale
* camera_id : camera that will be linked to the screen
#### Returns the screen id, false on error

### SetScreenCamera(screen_id, cam_id)
* screen_id : the id of the screen
* cam_id : the id of the camera (put 0 to unlink)
#### Returns true on success, false on error

### SetCameraLocation(cam_id, x, y, z)
* cam_id : the id of the camera
* x, y, z : Camera Location
#### Returns true on success, false on error

### SetCameraRotation(cam_id, rx, ry, rz)
* cam_id : the id of the camera
* rx, ry, rz : Camera Rotation
#### Returns true on success, false on error

### SetScreenLocation(screen_id, x, y, z)
* screen_id : the id of the screen
* x, y, z : Screen Location
#### Returns true on success, false on error

### SetScreenRotation(screen_id, rx, ry, rz)
* screen_id : the id of the screen
* rx, ry, rz : Screen Rotation
#### Returns true on success, false on error

### SetScreenScale(screen_id, sx, sy, sz)
* screen_id : the id of the screen
* sx, sy, sz : Screen Scale
#### Returns true on success, false on error

### DestroyCamera(cam_id)
* cam_id : the id of the camera
#### Returns true on success, false on error

### DestroyScreen(screen_id)
* screen_id : the id of the screen
#### Returns true on success, false on error

### SetCameraWidth(cam_id, width)
* cam_id : the id of the camera
* width : camera width
#### Returns true on success, false on error

### SetCameraHeight(cam_id, height)
* cam_id : the id of the camera
* height : camera height
#### Returns true on success, false on error

### GetAllScreens()
#### Returns a table with all screens

### GetAllCameras()
#### Returns a table with all cameras

### GetScreenLocation(screen_id)
* screen_id : the id of the screen
#### Returns x, y, z location, false on error

### GetScreenRotation(screen_id)
* screen_id : the id of the screen
#### Returns rx, ry, rz rotation, false on error

### GetScreenScale(screen_id)
* screen_id : the id of the screen
#### Returns sx, sy, sz scale, false on error

### GetCameraLocation(cam_id)
* cam_id : the id of the camera
#### Returns x, y, z location, false on error

### GetCameraRotation(cam_id)
* cam_id : the id of the camera
#### Returns rx, ry, rz rotation, false on error

### SetCameraAttached(cam_id, attach_type, attach_id, x, y, z[, rx, ry, rz])
* cam_id : the id of the camera
* attach_type : [Attach types](https://dev.playonset.com/wiki/AttachType)
* attachid : The identifier of the other entity you want to attach to.
* x, y, z : relative location
* rx, ry, rz : relative rotation
#### Returns true on success, false on error

### SetCameraDetached(cam_id)
* cam_id : the id of the camera
#### Returns true on success, false on error

### IsCameraAttached(cam_id)
* cam_id : the id of the camera
#### Returns true if the camera is attached, false when the camera is not attached and nil on error

### SetScreenAttached(screen_id, attach_type, attach_id, x, y, z[, rx, ry, rz])
* screen_id : the id of the screen
* attach_type : [Attach types](https://dev.playonset.com/wiki/AttachType)
* attachid : The identifier of the other entity you want to attach to.
* x, y, z : relative location
* rx, ry, rz : relative rotation
#### Returns true on success, false on error

### SetScreenDetached(screen_id)
* screen_id : the id of the screen
#### Returns true on success, false on error

### IsScreenAttached(screen_id)
* screen_id : the id of the screen
#### Returns true if the screen is attached, false when the screen is not attached and nil on error