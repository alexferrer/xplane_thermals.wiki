Watch this videos to learn how to install the Xplane2Blender plugin
https://www.youtube.com/watch?v=Wph4HJ0k8z8
* If the plugin installs on your local directory, make sure to change ownership to root or it won't be able to export.

* Create your object on blender
* export it with the xplane2blender plugin
* copy it to xplane dir (I just put it on the dinamic dir ) 
* add the export statement on the library.txt file 

>I put file at : X-Plane 11/Resources/default scenery/sim objects/  because that is where the baloon was.. i neeed to put it on the plugin directory ..

`EXPORT lib/dynamic/test_cloud.obj               dynamic/test_cloud.objEXPORT lib/dynamic/test_cloud.obj               dynamic/test_cloud.obj`

Update your code to show it .
`# image to mark thermals`
`#self.ObjectPath = "lib/dynamic/balloon.obj"   `
`self.ObjectPath = "lib/dynamic/test_cloud.obj"`
