For chain_creation_version2 

Only the GUI part is finished, the other functions are under construction.

This tool will allow artists to easily create interlocked chain links in Maya through a user-friendly GUI.
Users can select from predefined chain shapes or add new custom shapes. The tool will provide options
to adjust the scale, link count, and offset of the chain elements. 

Predefined chain shapes are stored in the project's asset folder.
New shapes can be added directly through one click. This click will delete history, center pivot, move to origin, freeze transformation, and export fbx.



get_asset_folder(): Creates/retrieves the assets folder for storing chain shapes.

load_default_chain_shapes(): Loads all .fbx files in assets into Maya for use as chain links.

add_new_base_shape(): Exports the selected Maya object as an FBX file to assets.

populate_shape_menu(): Updates the shape dropdown in the GUI with available shapes.

create_chain_tool_gui(): Initializes the GUI with dropdowns, sliders, and buttons for chain customization.


Please refer to the docstrings and comments. Stay tuned for the actual functions please!

