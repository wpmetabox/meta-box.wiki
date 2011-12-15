The following code will define 2 meta boxes:

    /**
     * Prefix of meta keys (optional)
     * Wse underscore (_) at the beginning to make keys hidden
     * You also can make prefix empty to disable it
     */
    $prefix = 'rw_';

    $meta_boxes = array( );

    // First meta box
    $meta_boxes[] = array(
        'id' => 'personal',                   // Meta box id, unique per meta box
        'title' => 'Personal Information',    // Meta box title
        'pages' => array( 'post', 'slider' ), // Post types, accept custom post types as well, default is array('post'); optional
        'context' => 'normal',                // Where the meta box appear: normal (default), advanced, side; optional
        'priority' => 'high',                 // Order of meta box: high (default), low; optional

        'fields' => array(                    // List of meta fields
            array(
                'name' => 'Full name',          // Field name
                'desc' => 'Format: First Last', // Field description, optional
                'id' => $prefix . 'fname',      // Field id, i.e. the meta key
                'type' => 'text',               // Field type: text box
                'std' => 'Anh Tran',            // Default value, optional
            ),
        )
    );

    // Second meta box
    $meta_boxes[] = array(
        'id' => 'additional',
        'title' => 'Additional Information',
        'pages' => array( 'post', 'film', 'slider' ),

        'fields' => array(
            array(
                'name' => 'Screenshots',
                'desc' => 'Screenshots of problems, warnings, etc.',
                'id' => $prefix . 'screenshot',
                'type' => 'image',                // Field type: image upload
            )
        )
    );

## Meta Box Attributes

In the beginning of the code, we defined a prefix:

    $prefix = 'rw_';

This prefix will be added before all of our custom fields. **Using prefix can prevent us from conflict with other scripts that also use custom fields.**

The next variable `$meta_boxes` will hold all information about our meta boxes and all custom fields we need.

Each meta box is an element of `$meta_boxes` array and has the following attributes:

- `id`: meta box ID, must be unique.
- `title`: meta box title.
- `pages`: array of custom post types. Default is `array('post')`. Optional.
- `context`: part of the page where the meta box should be shown (`normal`, `advanced` or (since WP 2.7) `side`). Default is `normal`.
- `priority`: priority within the context where the boxes should show (`high` or `low`). Default is `high`.

## Fields attributes

Each custom field has the following attributes:

- `name`: name of the custom field.
- `desc`: a short description explaining what it is. Optional.
- `id`: id of the field, prefixed by `$prefix`. (equal to 'name', so:) **It will be used to store in the database as the meta key**.
- `type`: field type, including `text`, `textarea`, `checkbox`, `checkbox list`, `radio`, `select`, `wysiwyg`, `file`, `image`, `date`, `time`, `color`.
- `options`: is used to declare an array of options for a some type of input (`select`, `radio`). Optional.
- `std`: default value of the custom field. Optional.
- `format`: date or time format, used only for `date` and `time` field types.
- `multiple`: allow field have multiple values (`true` or `false`). Used for `select` box only. Default is `false`. Optional.

**Note:** _not_ every field must have _all_ these attributes. Each field type has its own corresponding attributes. Please see details in the `demo/demo.php` in the download package.