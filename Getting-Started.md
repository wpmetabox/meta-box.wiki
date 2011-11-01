## How To Install Meta Box Script

The Meta Box Script is a WordPress plugin (since version 4.0). Installing it is easy as installing a typical plugin:

- [Download](https://github.com/rilwis/meta-box/zipball/master) the script
- Unpack the download file
- Upload the unpacked folder to `wp-content/plugins` folder
- **Activate** it in **Plugins** page

## Try the Meta Box Script demo

The downloaded package includes a `demo` folder, which contains a `demo.php` file. To run the demo with your theme:

- Copy `demo/demo.php` file to your theme folder
- Open `functions.php` file of your theme and add the following code at the top of the file:

    include 'demo.php';

- Go to **Add New Post** page and see the result

You might want to adjust the meta box definition (to be continue...)