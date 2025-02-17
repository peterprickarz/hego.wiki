# Overview
This is a resource type written in GDScript. You can check the script at `addons/hego/fetch_points_config.gd` and see an example in `addons/hego/point_filters/fetch_points_default.tres`

This config is used by `HEGoAssetNode.fetch_points(config)`

# Variables
* `only_loose_points`: If enabled, only fetches points which are loose, meaning they're not part of any primitive
* `read_attribs`: Attributes on points to be read and stored in the returned dictionary - P(position) is always read
* `filter_attribs`: Names of attributes to filter by
* `filter_attrib_values`: Values corresponding to the attributes above - this is inclusive, e.g. you could only get points where hego_instance = 1
* `split_attribs`: Splits the returned dictionary by the given attributes values in the order given. As an example, if the split_attribs are hego_tile(Vector2) and hego_mesh(String), the returned dictionary could be
```gdscript
{
    (0,0):{
        "res://models/test_grass.res": {
            "P": [(.4,6,.3), (-.5,6,.2)]
        },
        "res://models/test_cactus.res": {
            "P": [(.8,4,.5), (.2,5,.1)]
        }
    },
    (0,1):{
        "res://models/test_grass.res": {
            "P": [(.4,6,1.3), (.5,6,1.2)]
        },
        "res://models/test_cactus.res": {
            "P": [(.8,4,1.5), (.2,5,1.1)]
        }
    }
}
```
which could then be used to spawn multiple MultiMeshInstance3D nodes for each tile and each model to achieve decent performance partitioning for a large world