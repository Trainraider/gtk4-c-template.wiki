# Adding Source Files

If you add a new source file, you'll have to let the Make build system know about it.

- [Adding Source Files](#adding-source-files)
  - [Adding .c files](#adding-c-files)
    - [Adding a .c file with no prerequisite headers](#adding-a-c-file-with-no-prerequisite-headers)
    - [Adding a .c file that relies on headers within the project](#adding-a-c-file-that-relies-on-headers-within-the-project)
  - [Adding a Blueprint (.blp) file](#adding-a-blueprint-blp-file)
    - [Introduction](#introduction)
    - [Setting up new files and make](#setting-up-new-files-and-make)
    - [Create a template](#create-a-template)
    - [Instantiate the template](#instantiate-the-template)
    - [Writing the template's class (aka GObject sorcery)](#writing-the-templates-class-aka-gobject-sorcery)
    - [Using the template class](#using-the-template-class)


## Adding .c files

### Adding a .c file with no prerequisite headers
There is a generic target for building any .c files that don't rely on project headers, so they are simpler to add.
* In `makefile` find this line: 
```
OBJ = $(BLD)/main.o $(BLD)/version.o $(BLD)/data.o
```
* Add an object file corresponding to your c file, e.g. 
```
OBJ = $(BLD)/main.o $(BLD)/version.o $(BLD)/data.o $(BLD)/new.o

```

### Adding a .c file that relies on headers within the project
Additional steps are needed if the C file includes any headers within your project that might change later. However, you don't need to do anything more just from including things like library headers that are outside your project.  

You'll first need to follow the section above first and then add a new makefile target that lists your
header file as a prerequisite.  

* Find the section labeled with the comment `#Specific rules`
* Add a new line that targets an object file and lists the .c and .h files as prerequisites. e.g.

```
$(BLD)/new.o : $(SRC)/new.c $(SRC)/new.h
```
* Now at the end of that new line, add `| mkdirs`, this ensures that you never try to build files into the build directory if it doesn't exist yet.
```
$(BLD)/new.o : $(SRC)/new.c $(SRC)/new.h | mkdirs
```

If main.c or other .c files would include new.h, you should also update their rules to list new.h as a prerequisite for their corresponding object files.

## Adding a Blueprint (.blp) file

### Introduction

This example will demonstrate creating a widget template in Blueprint, and then instantiating and using it as a compound widget in our code
so that the UI can be organized into multiple files. Follow along by checking out the `add-a-blp` branch and looking through
the files. I won't cover every detail of the new code which isn't about using templates in general. We'll create a new 
widget called SettingsPage, under the namespace TemplateApp, aka: `TemplateAppSettingsPage`. (Who knew we'd be writing Java in C? Gobject is quite mysterious in its ways...)

Using multiple Blueprint files and making them work together using its templating system turns out to introduce a great deal of complexity,
requiring you to interact with the arcane GObject class inheritance macros for the code that corresponds to a reusable Blueprint component.

For anything vaguely simple, or even medium sized, it might be easiest to use a single big monolith of a .blp to define the UI.

In order to work through how this process is done I've referenced the following documentation and guides:

https://gnome.pages.gitlab.gnome.org/blueprint-compiler/reference/templates.html

https://docs.gtk.org/gtk4/class.Widget.html#building-composite-widgets-from-template-xml

https://docs.gtk.org/gobject/tutorial.html

That last link, the GObject tutorial, is the least specific to this but also probably the most correct and authoritative on GObject inheritance
best practices and conventions. Unfortunately I've found other resources about using templates to not exactly follow best practices described
there and to be a bit incomplete, so my information here will differ slightly. The main discrepancy is that it is generally recommended to create
"final" types (can't be subclassed) vs "derivable" types (can be subclassed). It is almost certainly the case that when you create a template in
Blueprint you don't mean to be making an abstract base class widget, but rather a widget to directly instantiate and use, so it should be a
"final" type. Other guides demonstrate using a "derivable" type however.

### Setting up new files and make

Create the following files:

In `source/blueprints`:
* settings_page.blp

In `source`:
* settings_page.c
* settings_page.h

In `source/data/data.gresource.xml.pre`:
update the file list to embed `settings_page.ui`, not `.blp`. It gets compiled to `.ui`

```
<?xml version="1.0" encoding="UTF-8"?>
<gresources>
  <gresource prefix="__PREFIX__">
    <file>window_main.ui</file>
    <file>settings_page.ui</file>
  </gresource>
</gresources>
```

I'll be using some widgets from libadwaita-1 in my settings page, so it has to be added to the dependencies section in `config.mk`:

```mk
INCS = `$(PKG_CONFIG) --cflags gtk4 libadwaita-1`

LIBS = `$(PKG_CONFIG) --libs gtk4 libadwaita-1`
```

Next in makefile we need to add the build targets associated with these files. That means add the .o file corresponding to
the new .c file, and the .ui file corresponding to the new .blp file:

```mk
OBJ = $(BLD)/main.o $(BLD)/version.o $(BLD)/data.o $(BLD)/settings_page.o
UI  = $(BLD)/window_main.ui $(BLD)/settings_page.ui
```

Further down, we need to specify that some .o files depend on the new `settings_page.h` header file. Namely, `main.o` and
`settings_page.o` depend on this header because their corresponding .c files need to include it.

### Create a template

In settings_page.blp:

```blp
using Gtk 4.0;
using Adw 1;

template $TemplateAppSettingsPage : Gtk.Widget {
  // Template contents
}
```

That's simply the basic syntax to create a template. Here, Gtk.Widget is the GObject class we want to subclass/
inherit from when we create our widget class. I've been tempted to inherit other classes such as `Gtk.Overlay`,
but this is a "final" type in the GObject system, and can't be subclassed. Check documentation and look for "final"
used in the declaration there as it is here for `Gtk.Overlay`

https://docs.gtk.org/gtk4/class.Overlay.html

    final class Gtk.Overlay : Gtk.Widget

I'd recommend to just subclass Gtk.Widget in general, and use the widget you'd like to be like as the first child of
your template.

### Instantiate the template

In window_main.blp, place this anywhere you'd like the template to appear in the UI:

```blp
$TemplateAppSettingsPage settings_page_template {};
```

Here, `settings_page_template` isn't absolutely necessary in general, but it's an ID for me to
reference my widget later from my code.

### Writing the template's class (aka GObject sorcery)

You may read the GObject tutorial from the introduction to understand this but it's perfectly
reasonable to just copy the incantations.

settings_page.h:
```c
#ifndef SETTINGS_PAGE_H
#define SETTINGS_PAGE_H

#include <gtk/gtk.h>

G_BEGIN_DECLS

#define TEMPLATE_APP_TYPE_SETTINGS_PAGE template_app_settings_page_get_type()
G_DECLARE_FINAL_TYPE(TemplateAppSettingsPage, template_app_settings_page, TEMPLATE_APP, SETTINGS_PAGE, GtkWidget)

TemplateAppSettingsPage* template_app_settings_page_new(void);

// This function is just for me to get a back button reference out of my settings page
// You don't need to copy it for your custom widget.
GtkWidget* template_app_settings_page_get_back_button(TemplateAppSettingsPage* self);

G_END_DECLS

#endif // SETTINGS_PAGE_H
```

This declares the new widget class. Convention is very important here. TemplateApp is my module
name, and SettingsPage is my class name. These macros require these given in different ways like
CamelCase, ALL_CAPS, and snake_case to build complex machinery and instantiate the class for you.
Be very careful writing it correctly.

In settings_page.c, this is the main struct for this class:
```c
struct _TemplateAppSettingsPage {
        GtkWidget  parent_instance;
        GtkWidget* back_button;
};
```

The exact convention to define this is different in other guides which had declared a derivable 
type. This way here is correct for a final type. It should be an underscore followed by the full 
class name. This struct is private, being only exposed in the .c file, and doesn't need any extra
consideration to be private as in other guides.

You may write simple getters to expose the contents in this struct as needed, or any other
functionality. But when you write your "methods" or functions working with this class struct,
you may omit the underscore from the type name.

Now here's the rest of the magical incantations from settings_page.c:
```c
#include "settings_page.h"
#include <gtk/gtk.h>

/*
other code...
*/

G_DEFINE_TYPE(TemplateAppSettingsPage, template_app_settings_page, GTK_TYPE_WIDGET)

static void template_app_settings_page_dispose(GObject* object);

static void template_app_settings_page_class_init(TemplateAppSettingsPageClass* klass)
{
        G_OBJECT_CLASS(klass)->dispose = template_app_settings_page_dispose;
        gtk_widget_class_set_template_from_resource(GTK_WIDGET_CLASS(klass), APP_PREFIX "/settings_page.ui");

        /*************************** LOOK HERE ***************************/
        // This line is specific to my class, and is how the back button field in my class
        // struct gets populated with the widget pointer.
        gtk_widget_class_bind_template_child(GTK_WIDGET_CLASS(klass), TemplateAppSettingsPage, back_button);

        gtk_widget_class_set_layout_manager_type(GTK_WIDGET_CLASS(klass), GTK_TYPE_BIN_LAYOUT);
}

static void template_app_settings_page_init(TemplateAppSettingsPage* self)
{
        gtk_widget_init_template(GTK_WIDGET(self));
}

static void template_app_settings_page_dispose(GObject* object)
{
        TemplateAppSettingsPage* self  = TEMPLATE_APP_SETTINGS_PAGE(object);
        GtkWidget*               child = gtk_widget_get_first_child(GTK_WIDGET(self));
        if (child) {
                gtk_widget_unparent(child);
        }
        gtk_widget_dispose_template(GTK_WIDGET(self), TEMPLATE_APP_TYPE_SETTINGS_PAGE);

        G_OBJECT_CLASS(template_app_settings_page_parent_class)->dispose(object);
}
```

This part can be directly copied for your template widget, just change the names to match yours. It
ensures proper initialization and cleanup of the widget within the GObject system.

### Using the template class

First of all remember to include it:

`main.c`
```c
#include "settings_page.h"
```

Recall earlier in window_main.blp I labeled the instantion of the template `settings_page_template`. Now we'll get it by name as any other widget.

```c
GtkWidget* template = GTK_WIDGET(gtk_builder_get_object(builder, "settings_page_template"));
```

You can't directly get its children widgets straight from the builder like this though.
Instead you need `gtk_widget_get_template_child`, or if you create your own function
to access a child you can use that.

```c
// Two ways to get the back_button:
 //GtkWidget* back_button = GTK_WIDGET(gtk_widget_get_template_child(template, TEMPLATE_APP_TYPE_SETTINGS_PAGE, "back_button"));
 GtkWidget* back_button = template_app_settings_page_get_back_button(TEMPLATE_APP_SETTINGS_PAGE(template));
```
