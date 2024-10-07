## [dkpdf-button]

You can add `dkpdf-button` shortcode to any post, page or custom post type.

Use Position / Use shortcode when you’re adding the shortcode button manually either in the content of the post or in a PHP template.

![use-shortcode](https://github.com/user-attachments/assets/0b01849d-fe5f-48ba-8cd0-33782bb1643d)

To add the shortcode in a PHP template, use:

```
<?php echo do_shortcode('[dkpdf-button]'); ?>
```

## [dkpdf-columns]

`Since: 1.9.1`
Allows split the content of the PDF in columns.

### Basic Usage
```
[dkpdf-columns]
Your content goes here....
[/dkpdf-columns]
```

### Shortcode Parameters

`[dkpdf-columns columns="2" equal-columns="false" gap="10"]`

* columns: 2
* equal-columns: false
* gap: 10

### [dkpdf-columnbreak]

Use this shortcode inside `[dkpdf-columns]` to start a new column after it, in the example below we are adding `[dkpdf-columnbreak]` just after the list:

### Split content in columns

```
[dkpdf-columns]
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin convallis quam sit amet erat egestas mattis. Vestibulum eros dui, bibendum non ante non, placerat placerat nibh.
<ul>
<li>Pellentesque laoreet arcu lorem</li>
<li>At sagittis leo suscipit eu</li>
<li>Nam egestas lorem ornare</li>
<li>Class aptent taciti sociosqu</li>
<li>Ad litora torquent per conubia</li>
<li>Nostra, per inceptos himenaeos.</li>
</ul>
[dkpdf-columnbreak]
Vestibulum risus quis, efficitur libero. Morbi ac mattis odio, ut volutpat est. Nulla faucibus est vel turpis lobortis volutpat. Integer tincidunt feugiat tortor ut eleifend. Cras vitae enim elementum, sagittis lorem dignissim, pharetra nulla. Vivamus placerat dignissim metus sit amet vulputate. Vestibulum pellentesque in dolor non luctus.
[/dkpdf-columns]

[dkpdf-columns columns="3" equal-columns="true" gap="20"]
Etiam sed euismod neque. Cras tristique massa ante, a tincidunt ipsum sagittis vel. Fusce tristique facilisis neque non semper. Vivamus pharetra risus vitae velit ultricies auctor. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Aliquam condimentum felis arcu, eget mollis ipsum pharetra nec. Aliquam justo sapien, fringilla a erat et, luctus elementum nibh. Curabitur tincidunt gravida eleifend. Vivamus ornare auctor lacus, in eleifend ex gravida ac. Quisque sodales dui odio, nec venenatis neque ultrices eget. Phasellus et sodales lectus. Sed quis cursus augue. Maecenas ornare eros dolor, interdum laoreet massa tristique in.
[/dkpdf-columns]
```

## [dkpdf-pagebreak]

`Since: 1.4`
This shortcode allows adding page breaks in the content. All the content that follows this shortcode is going to go the next page.
You can use this shortcode multiple times in the content.

![pagebreak-shortcode](https://github.com/user-attachments/assets/5c0fa18f-c699-43b8-b133-121eae2b5b9e)

![pagebreak-shortcode-results](https://github.com/user-attachments/assets/b536c73f-1df9-4cd6-9932-21a8d88a3a95)

## [dkpdf-remove]
Use this shortcode to remove pieces of content in the generated PDF.

New shortcode `tag` attribute `Since: 1.9`

```
[dkpdf-remove tag="gallery"]
[gallery ids="827,811,770"]
[/dkpdf-remove]
```

## Remove shortcodes in PDF

Removes a shortcode by tag (shortcode slug name) in the generated PDF, in this example we’re removing a shortcode with slug: responsivevoice.

```
<?php
// removes specific shortcode in PDF
function dkpdf_remove_shortcodes_bytag( $content ) {
	$pdf = get_query_var( 'pdf' );
	if( $pdf ) {
		remove_shortcode( 'responsivevoice' );
		add_shortcode('responsivevoice', '__return_false');		
	}
	return $content;
}
add_filter( 'the_content', 'dkpdf_remove_shortcodes_bytag');
```

Removes all shortcodes in the generated PDF.

```
<?php 
// removes all shortcodes in PDF
function dkpdf_remove_all_shortcodes( $content ) {
	$pdf = get_query_var( 'pdf' );
	if( $pdf ) {
		return strip_shortcodes( $content );
	} else {
		return $content;
	}
}
add_filter( 'the_content', 'dkpdf_remove_all_shortcodes' );
```
