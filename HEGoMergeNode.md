# Overview
This node is used to merge multiple inputs and feed them into a single input on an HDA
# Functions
* `void instantiate()` instantiates the merge node
* `void connect_inputs(Array)` takes an array of HEGoNodes(e.g. HEGoInputNodes or HEGoCurveInputNodes) and connects them to the merge node
# Example(GDscript)
```gdscript
# Ensure valid MergeNode object
if not hego_merge_node: hego_merge_node = HEGoMergeNode.new()
hego_merge_node.instantiate()
# Ensure array of InputNodes contains valid InputNode objects
if hego_input_nodes.size() > input_nodes.size():
	hego_input_nodes.resize(input_nodes.size())
for i in range(input_nodes.size()):
	if(hego_input_nodes.size()<i+1):
		hego_input_nodes.append(HEGoInputNode.new())
	hego_input_nodes[i].instantiate()
	hego_input_nodes[i].set_geo_from_mesh_instance_3d(input_nodes[i])
# Connect inputs function takes an array of InputNode objects
hego_merge_node.connect_inputs(hego_input_nodes)
# Connect MergeNode to AssetNode and set parameters
hego_asset_node.connect_input(hego_merge_node, 0)
```