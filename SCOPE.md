# Scope

4D-listbox-builder is a 4D component used during development and deployment to
create and manage listboxes in the host project.

Listboxes can serve many purposes. This component deliberately supports only the
five kinds below.

## Supported listbox kinds

### NAV
Horizontal listbox: 1 row by n columns. Not enterable, selectable. Displays a list
of items and responds to a click on one. Carries identifying formatting, possibly
with background objects.

### SIDEBAR
Vertical listbox: n rows by 1 column. Not enterable, selectable. Presents a list of
choices and responds to a click. Carries identifying formatting, possibly with
background objects.

### LIST
Vertical listbox: n rows by 1 column. Like SIDEBAR but with less formatting. May be
hidden on the form and shown (popped) when needed.

### SELECTION
Data grid based on an entity selection. Each row is an entity; columns are
dataclass attributes. Enterable or not. Selection mode ranges from none to
multiple.

### COLLECTION
Same as SELECTION, but based on a collection instead of an entity selection.

## Column chooser (SELECTION and COLLECTION)

SELECTION and COLLECTION listboxes need a form and UI that lets the user choose
which columns are displayed. They may also capture column widths and column
order.

## User preferences

The component does not store user preferences. Preferences travel in a `ui_prefs`
object passed between the host and the component as a parameter; the host decides
where and how to persist it.
