# Overview
This class represents a Houdini asset node(HDA), you can use it to instantiate your own HDA, connect inputs, set parameters and retrieve outputs
# Functions
* `void set_op_name(name)` sets the operator to use - e.g. "Sop/hego_curvetests" - make sure this is in your Houdini path(e.g. Documents/HoudiniXX.X/otls) This is also exposed as a property directly, meaning `hego_asset_node.op_name = ASSET_NAME` also works.
* `void get_op_name()` gets the operator name
* `void instantiate()` instantiates the HDA in Houdini - **make sure you set the operator before**
* `void set_transform(transform)` sets the transform of the node in Houdini - usually, you want to set this to global_transform of the node "owning" the HDA
* `void connect_input(other_node, input_index)` connects another instantiated HEGoNode to this node. As an example, if you want to feed a spline, you'd connect a HEGoCurveInputNode.
* `void set_parm(parm_name, value)` sets a parameter on the HDA. It tries to figure out the type based on the variable you feed it, and will produce an error if it doesn't match the type in Houdini
* `void fetch_points(fetch_point_config)` fetches points(usually for instancing) in a recursive dictionary format according to the [config](https://github.com/peterprickarz/hego/wiki/HEGoFetchPointsConfig) provided
* `void fetch_surfaces(fetch_surface_config)` fetches surfaces(meshes) in a recursive dictionary format according to the [config](https://github.com/peterprickarz/hego/wiki/HEGoFetchSurfacesConfig) provided

# Example(GDScript)
This is the fence generator contained in the demo project in the repo
```gdscript
@tool
extends MeshInstance3D # node can directly contain a mesh to be rendered
class_name HDACurveTest # makes this node placeable directly

const ASSET_NAME : String = "Sop/hego_curvetests" # defines which operator to use

@export var recook: bool = false: # hacky recook button, Godot doesn't yet have buttons
	set(value):
		cook() 
@export var input_node: Node = null # expose node input reference

var hego_asset_node: HEGoAssetNode # create the asset node var
var hego_curve_input_node: HEGoCurveInputNode # create a curve input node var

func cook():
	# Ensure valid AssetNode object
	if not hego_asset_node: hego_asset_node = HEGoAssetNode.new()
	# instantiate asset node in Houdini and set transform
	hego_asset_node.op_name = ASSET_NAME
	hego_asset_node.instantiate()
	hego_asset_node.set_transform(global_transform)

	# Ensure valid curve node object
	if not hego_curve_input_node: hego_curve_input_node = HEGoCurveInputNode.new()
	# instantiate curve input node in houdini, send curve over and connect as input
	hego_curve_input_node.instantiate()
	hego_curve_input_node.set_curve_from_path_3d(input_node, 2)
	hego_asset_node.connect_input(hego_curve_input_node, 0)
	
	# use config to fetch output mesh
	var res = load("res://addons/hego/surface_filters/fetch_surfaces_default.tres")
	# retrieve dictionary output, containing the mesh in godots surface_array format
	var dict = hego_asset_node.fetch_surfaces(res)
	# add surface to new array mesh and assign to this node
	var arr_mesh = ArrayMesh.new()
	arr_mesh.add_surface_from_arrays(Mesh.PRIMITIVE_TRIANGLES, dict["surface_array"])
	self.mesh = arr_mesh
```