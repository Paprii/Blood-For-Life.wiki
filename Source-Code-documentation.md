# javadoc

### The JDK tool that generates API documentation from documentation comments.

## Source Files
The Javadoc tool can generate output originating from four different types of "source" files:

Source code files for Java classes (.java) - these contain class, interface, field, constructor and method comments.<br>
Package comment files - these contain package comments<br>
Overview comment files - these contain comments about the set of packages<br>
Miscellaneous unprocessed files - these include images, sample source code, class files, applets, HTML files, and whatever else you might want to reference from the previous files.<br>

## Writing Doc Comments
### Format of a Doc Comment
A doc comment is written in HTML and must precede a class, field, constructor or method declaration. It is made up of two parts -- a description followed by block tags. In this example, the block tags are @param, @return, and @see.<br>

/**
* Returns an Image object that can then be painted on the screen. 
* The url argument must specify an absolute <a href="#{@link}">{@link URL}</a>. The name
* argument is a specifier that is relative to the url argument. 
* <p>
* This method always returns immediately, whether or not the 
* image exists. When this applet attempts to draw the image on
* the screen, the data will be loaded. The graphics primitives 
* that draw the image will incrementally paint on the screen. 
*
* @param  url  an absolute URL giving the base location of the image
* @param  name the location of the image, relative to the url argument
* @return      the image at the specified URL
* @see         Image
*/<br>
public Image getImage(URL url, String name) {<br>
try {<br>
return getImage(new URL(url, name));<br>
} catch (MalformedURLException e) {<br>
return null;<br>
}<br>
}<br>