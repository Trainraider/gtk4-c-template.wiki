# Adding Resources

- [Adding Resources](#adding-resources)
	- [Put the file in the data directory](#put-the-file-in-the-data-directory)
	- [Add it to the resource manifest](#add-it-to-the-resource-manifest)
	- [Referencing the resource in GTK4](#referencing-the-resource-in-gtk4)
		- [From Blueprint](#from-blueprint)
		- [From C](#from-c)


Let's say you need to add an image (e.g. `image.jpg`) to your GTK4 project, but you don't want to learn `gresource` from scratch. It's easy.
Check out the `add-an-image` git branch to follow along.

## Put the file in the data directory

- Place `image.jpg` into `source/data/`.

This template compiles resources from `source/data/` via `glib-compile-resources` during the build.

## Add it to the resource manifest

- Open `source/data/data.gresource.xml.pre`.

It should look something like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gresources>
	<gresource prefix="__PREFIX__">
		<file>window_main.ui</file>
	</gresource>
</gresources>
```

Add a new `<file>` entry:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gresources>
	<gresource prefix="__PREFIX__">
		<file>window_main.ui</file>
		<file>image.jpg</file>
	</gresource>
</gresources>
```

NOTE: .blp files get compiled into .ui files before getting bundled into the executable,
so you must use the .ui file extension in the manifest, not the .blp extension.

Optional: compress the file inside the binary:

```xml
<file compressed="true">image.jpg</file>
```

And that's it — the build system will take care of the rest.

## Referencing the resource in GTK4

In this template, the resource prefix comes from `APP_ID` in `config.mk`, converted into a path (the `APP_PREFIX` macro). With the defaults, the prefix becomes:

`/com/email/name/template_app`

So the full resource path is:

`/com/email/name/template_app/image.jpg`

### From Blueprint

GTK4 widgets don’t all use the same property type for “load an image”, so you’ll commonly see resources referenced in two forms:

- As a *resource URI* (for `file:`-style properties):

```blp
Picture {
	file: "resource:///com/email/name/template_app/image.jpg";
}
```

- As a *resource path* (for `resource:`-style properties):

```blp
Image {
	resource: "/com/email/name/template_app/image.jpg";
}
```

To get either option to display an image looking good, you'll need to configure them a bit. Here's a basic example:

```blp
Picture {
  file: "resource:///com/email/name/template_app/image.jpg";
  can-shrink: true;
  content-fit: scale_down;
}
Image {
  resource: "/com/email/name/template_app/image.jpg";
  pixel-size: 120;
}
```

Written like this, Picture will prefer to display the image at its natural size, shrinking it to fit only if absolutely necessary.

Image on the other hand is more oriented towards things like icons, or places where you need little images integrated into your UI.
Without the pixel-size option, it'd be very tiny, but with pixel-size enlarging it, it sort of becomes arbitrarily bigger, not
really its natural size unless pick the exactly correct pixel-size.

### From C

In C, you can build the full resource path using the `APP_PREFIX` macro defined by `config.mk`:

- `APP_PREFIX "/image.jpg"`

Then use any GTK/GIO API that accepts resource paths.
