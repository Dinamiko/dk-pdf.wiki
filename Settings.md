## PDF Button

![Button Settings screenshot](images/button-settings.jpg "Button Settings")
<p style="margin-top:-1em"><small><em>Button Settings</em></small></p>

### Button text
Text in the button, also can be modified in plugin dkpdf-button template, see [How to use DK PDF templates in your Theme]() for more info.

### Post types to apply
Select post types to show pdf button.

* post
* page
* attachment
* custom post types

### Action
What to do when pdf button is clicked.
* Open PDF in new Window
* Download PDF directly

### Position
Where button appears.
* Before content
* After content

### Align
Text align property of the button.
* Left
* Center
* Right

## PDF Setup

![PDF Setup Settings screenshot](images/setup-settings.jpg "PDF Setup Settings")
<p style="margin-top:-1em"><small><em>PDF Setup Settings</em></small></p>

### Page orientation
Selects the format of the PDF: Horizontal or Vertical.

### Font size
Sets PDF font size, in points (pt).

### PDF Margins
Sets PDF margins, in points (pt).

### Enable PDF protection `Since: 1.9.1`
Encrypts and sets the PDF document permissions.

### Keep columns `Since: 1.9.1`
Used in dkpdf-columns shortcode. Columns will be written successively, there will be no balancing of the length of columns.

## Header & Footer Settings

![Header & Footer Settings screenshot](images/header-footer-settings.jpg "Header & Footer Settings")
<p style="margin-top:-1em"><small><em>Header & Footer Settings</em></small></p>

### Header logo
Upload any image you like here, for example a logo.

### Header show title
Displays page title in the header.

### Header show pagination
Displays pagination in the header.

### Footer text
Displays raw text or HTML markup in the footer.

### Footer show title
Displays page title in the footer.

### Footer show pagination
Displays pagination in the footer.

## CSS Settings

![CSS Settings screenshot](images/css-settings.jpg "CSS Settings")
<p style="margin-top:-1em"><small><em>CSS Settings</em></small></p>

### PDF Custom CSS
Allow adding custom CSS to the PDF.

### Use your enqueued theme and plugin CSS
This option adds `wp_head()` to PDF `<head>`.