## How to use DK PDF templates in your Theme

The template files can be found within the `/plugins/dk-pdf/templates/` directory.

### Override templates in Theme
You can customize DK PDF template files in an upgrade safe way through overrides. Simply copy the desired templates into a directory within your theme named `dkpdf`, keeping the same file structure.

Example:

```
Copy `plugins/dk-pdf/templates/dkpdf-index.php` to `themes/your-theme/dkpdf/dkpdf-index.php`
```

### Override templates in Child Theme

DK PDF allows override templates in Child Themes too.

Example:

```
Copy `plugins/dk-pdf/templates/dkpdf-index.php` to `themes/your-child-theme/dkpdf/dkpdf-index.php`
```
[More info about Child Themes](https://developer.wordpress.org/themes/advanced-topics/child-themes/) (WordPress Theme Handbook)

#@ How to add custom fonts

Since version 1.9.6, DK PDF allows you to add custom fonts to the PDF easily using `dkpdf_mpdf_font_dir` and `dkpdf_mpdf_font_data` filters.

In this example we are going to use Montserrat Google Font, so the first thing to do is [download the font from here](https://fonts.google.com/specimen/Montserrat).

![montserrat-google-font](https://github.com/user-attachments/assets/02e35921-ca94-4520-bfaf-d961bf723033)

In your WordPress installation, create a new `folder` fonts inside `wp-content` and upload `Montserrat-Regular.ttf` file:

![add-font](https://github.com/user-attachments/assets/c30717ec-4121-438b-b4f2-a54e6c9d99e4)

Next thing to do is add the filters, you can add this code to your theme `functions.php` for example:

```
<?php
/**
 *  Define the directory with the font via fontDir configuration key.
 */
add_filter( 'dkpdf_mpdf_font_dir', function ( $font_dir ) {
	// path to wp-content directory
	$wp_content_dir = trailingslashit( WP_CONTENT_DIR );
	array_push( $font_dir, $wp_content_dir . 'fonts' );
	return $font_dir;
});
/**
 * Define the font details in fontdata configuration variable
 */
add_filter( 'dkpdf_mpdf_font_data', function( $font_data ) {
	$font_data['montserrat'] = [
		'R' => 'Montserrat-Regular.ttf',
	];
	return $font_data;
});
```

Finally, create a new post and add this content:

```
Lorem <span style="font-family: Montserrat;">ipsum dolor</span> sit amet.
```

![add-custom-font-style](https://github.com/user-attachments/assets/c9c1c359-482a-4879-b60b-12fe07ac5c2f)

For the sake of simplicity, we are adding the css style inline directly in the post content, just keep in mind that you can add the styles in DK PDF Settings CSS tab.

That's all, you should now see Montserrat font displayed in the PDF like so:

![font-display-pdf](https://github.com/user-attachments/assets/6a97f809-5df1-43f1-a57a-04b94f5fc810)

Here you'll find more information about how to add fonts in mPDF which is the library that DK PDF uses to generate the PDF: [Fonts in mPDF v7+](https://mpdf.github.io/fonts-languages/fonts-in-mpdf-7-x.html)