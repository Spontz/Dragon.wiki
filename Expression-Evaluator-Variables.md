Variables that can be used in Expression evaluator, for example:  
`string float width v1=fbo0Width;`  
`string float height v1=fbo0Height;`


**Variable list:**  
* t: Current Section runTime in seconds (float)
* tend: Current Section duration in seconds (float)
* beat: Beat power (zero to one)
* fps: Currenly displayed frames per second

* vpWidth: Viewport Width (in pixels)
* vpHeight: Viewport Height (in pixels)
* aspectRatio: Demo aspect Ratio (viewport width / height, float)
* fbo0Width ... to ... fbo24Width: fbo Width (in pixels)
* fbo0Height ... to ... fbo24Height: fbo Height (in pixels)

* cam_eye_x: demoSystem.camera->eye.x
* cam_eye_y: demoSystem.camera->eye.y
* cam_eye_z: demoSystem.camera->eye.z

* cam_target_x: demoSystem.camera->target.x
* cam_target_y: demoSystem.camera->target.y
* cam_target_z: demoSystem.camera->target.z

* cam_angle_x: demoSystem.camera->angle.x
* cam_angle_y: demoSystem.camera->angle.y
* cam_angle_z: demoSystem.camera->angle.z