# Overall layout

Here's a first draft to start a discussion.

Comments are welcome.

## Design goals

Here is a first proposal for the new webui overall layout. It focuses on the organisation of information, navigation and placement of main ui elements. The following figures are extracted from Omnigraffle. The [original file](https://www.dropbox.com/sh/rdpuc2f0wmj1r18/AAC78tM5t9Y5evesekp6Ljhga?raw=1) includes a number of layers, isolating for example menus and notes, to simulate interactions with the app.

The choice of using a black and white theme is to avoid distraction of colouring, such that we can focus on the
ergonomics rather than look and feel.

Further, no attempt is made to prescribe the content of the main area.  This is left as a further exercise.

The main driver for this design incudes:
1. Providing a simple, yet systematic, user experience, where the information and navigation mechanisms are consistent,
standard and therefore intuitive
2. Works on all devices and screen sizes
3. Heavily leverages the CIMI filter capabilities to provide convenient information (e.g. active deployments, my modules)

## Experimental elements

More experimental aspects are also proposed, which require discussion and investigation.  These include:
1. Using the main header as a breadcrumb
2. Floating previous/Next icons allow a natural way of cycling through the navigation history, instead of relying on the browser history, which is not natural for an SPA.
3. Filter in the header (on the right), which expands left in the header when clicked (or on hover). This filter being filled to matching menu quick links could be a nice way for users to naturally learn how to use filters.  This only applies to root resources (as opposed to leaf)

With the following exceptions, the proposed design can be implemented using standard re-com components:
1. Accordeon for the menu, but Erik Normand has a nice recipe
2. Collapse of the menu for tablette and phone, but since the menu is identical in all display, the implementation is straightforward and can be implemented with minimum Clojurescript.

The menu system is very similar in behaviour as the [Material Design](https://material.io/guidelines/) website by Google.

## Different screens / displays

We have a few screens or displays for which we need the ui to look great in. 

### Desktop (including laptop and large screen)

The following image introduces the main elements of the app:

![laptop-with-notes](https://www.dropbox.com/s/nlre1cp18487c5k/Laptop-with-notes.png?raw=1)

This image shows the same as above, but without the notes:

![Laptop](https://www.dropbox.com/s/glve9vsaf0w6ldp/Laptop.png?raw=1)

### Tablette

The following image shows the app layout for a tablette:

![Tablette](https://www.dropbox.com/s/1tc2k7ai8w1xo13/Tablette.png?raw=1)

And this one with the menu shown, appearing from the left with a transition (~0.5 sec):

![Tablette with menu](https://www.dropbox.com/s/oub4hejt4nrv1ey/Tablette-with-menu.png?raw=1)

### Phone

The following image shows the app layout for a phone:

![Phone](https://www.dropbox.com/s/n2hyy9e6sa575t7/iPhone.png?raw=1)

And this one with the menu shown, appearing from the left with a transition (~0.5 sec):

![Phone with menu](https://www.dropbox.com/s/1mwxnm2ted3zh5y/iPhone-with-menu.png?raw=1)