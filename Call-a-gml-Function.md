
If you ever tried to do "reflection-like" things in gml, you will likely have faced its limitations. One of these is the fact, that you _can not call_ a built-in gml function using its name. GameMaker simply offers no functionality for that.

As long as we don't have a way to directly get the function pointer to a built-in, we are forced to use some translation dictionary, from the name to the function.

So, if you want to call functions like `array_push` or `asset_get_index` in your scriptor script, we need to help gml a little bit here.

## ScriptorGml
This script, located directly in the `gml-scriptor` folder of your project, is exactly that: A translation dictionary.

Currently, there is a set of gml-functions included in this class, which are likely to be used by scripts. However, this list is far from complete! If you need to add another built-in function to be used, simply add it in this class, the syntax is straightforward and does not need explanation:

Make sure, that your text-representation contains the `gml_` prefix, otherwise scriptor will not find the function!

Here is the content of `ScriptoGml` at the time of writing this documentation:
```js
/*
    Creates an array with all supported native gml functions in scriptor.
	To use a new function, simply add its name to the list.
	PLEASE KEEP THIS LIST SORTED ALPHABETICALLY!
	It's easier to find specific entries then.
	
	You MUST specify a "gml_" prefix in the string version, otherwise
	scriptor can not find the function.
	In your script code, you call it by its original name
	(i.e. you call "array_push(...)" and NOT "gml_array_push(...)"!
*/

function ScriptorGmlExecutor() {
	return {
		"gml_array_pop"			: array_pop,
		"gml_array_push"		: array_push,
		"gml_array_shift"		: array_shift,
		"gml_array_get"			: array_get,
		"gml_array_set"			: array_set,
		"gml_array_first"		: array_first,
		"gml_array_last"		: array_last,
		"gml_array_length"		: array_length,
		"gml_asset_get_index"		: asset_get_index,
		"gml_ceil"			: ceil,
		"gml_choose"			: choose,
		"gml_clamp"			: clamp,
		"gml_cos"			: cos,
		"gml_dcos"			: dcos,
		"gml_degtorad"			: degtorad,
		"gml_dsin"			: dsin,
		"gml_dtan"			: dtan,
		"gml_floor"			: floor,
		"gml_instance_destroy"		: instance_destroy,
		"gml_int64"			: int64,
		"gml_irandom_range"		: irandom_range,
		"gml_min"			: min,
		"gml_max"			: max,
		"gml_object_get_name"		: object_get_name,
		"gml_point_distance"		: point_distance,
		"gml_point_direction"		: point_direction,
		"gml_point_in_circle"		: point_in_circle,
		"gml_point_in_triangle"		: point_in_triangle,
		"gml_point_in_rectangle"	: point_in_rectangle,
		"gml_radtodeg"			: radtodeg,
		"gml_random_range"		: random_range,
		"gml_real"			: real,
		"gml_script_exists"		: script_exists,
		"gml_show_debug_message"	: show_debug_message
		"gml_sin"			: sin,
		"gml_string"			: string,
		"gml_string_split"		: string_split,
		"gml_string_split_ext"		: string_split_ext,
		"gml_string_concat"		: string_concat,
		"gml_string_upper"		: string_upper,
		"gml_string_lower"		: string_lower,
		"gml_string_trim"		: string_trim,
		"gml_string_trim_end"		: string_trim_end,
		"gml_string_trim_start"		: string_trim_start,
		"gml_struct_get"		: struct_get,
		"gml_struct_set"		: struct_set,
		"gml_struct_exists"		: struct_exists,
		"gml_struct_remove"		: struct_remove,
		"gml_struct_get_names"		: struct_get_names,
		"gml_tan"			: tan,
	};
}

```
