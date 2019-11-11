Assign a material index to each face of the active object:
<pre>import bpy

for i in range(len(bpy.context.active_object.data.polygons)):
    bpy.context.active_object.data.polygons[i].material_index = i
</pre>