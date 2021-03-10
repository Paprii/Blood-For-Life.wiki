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

## Doc Comment Checking Tool

DocCheck is a Javadoc doclet, or "plug-in", and so requires that the Javadoc tool be installed (as part of the Java 2 Standard Edition SDK).

## Descriptions
### First Sentence

The first sentence of each doc comment should be a summary sentence, containing a concise but complete description of the API item. This means the first sentence of each member, class, interface or package description. The Javadoc tool copies this first sentence to the appropriate member, class/interface or package summary. This makes it important to write crisp and informative initial sentences that can stand on their own.

This sentence ends at the first period that is followed by a blank, tab, or line terminator, or at the first tag (as defined below). For example, this first sentence ends at "Prof.":

/**<br>
* This is a simulation of Prof. Knuth's MIX computer.<br>
*/<br>
/**<br>
* This is a simulation of Prof. Knuth's MIX computer.<br>
*/<br>
However, you can work around this by typing an HTML meta-character such as "&" or "<" immediately after the period, such as:<br>

/**<br>
* This is a simulation of Prof.&nbsp;Knuth's MIX computer.<br>
*/<br>

/**<br>
* This is a simulation of Prof.&nbsp;Knuth's MIX computer.<br>
*/<br>

or<br>

/**<br>
* This is a simulation of Prof.<!-- --> Knuth's MIX computer.<br>
*/<br>

/**<br>
* This is a simulation of Prof.<!-- --> Knuth's MIX computer.<br>
*/<br>
In particular, write summary sentences that distinguish overloaded methods from each other. For example:<br>

/** <br>
* Class constructor.<br>
*/<br>
foo() {<br>
...<br>

/**<br>
* Class constructor specifying number of objects to create.<br>
*/<br>
foo(int n) {<br>
...<br>
/** <br>
* Class constructor.<br>
*/<br>
foo() {<br>
...<br>

/**<br>
* Class constructor specifying number of objects to create.<br>
*/<br>
foo(int n) {<br>
...<br>

## Avoid 
- The description below says nothing beyond what you know from reading the method name. The words "set", "tool", "tip", and "text" are simply repeated in a sentence.<br>

/**<br>
* Sets the tool tip text.<br>
*<br>
* @param text  the text of the tool tip<br>
*/<br>
public void setToolTipText(String text) {<br>
/**<br>
* Sets the tool tip text.<br>
*<br>
* @param text  the text of the tool tip<br>
*/<br>
public void setToolTipText(String text) {<br>
Preferred - This description more completely defines what a tool tip is, in the larger context of registering and being displayed in response to the cursor.<br>

/**<br>
* Registers the text to display in a tool tip.   The text <br>
* displays when the cursor lingers over the component.<br>
*<br>
* @param text  the string to display.  If the text is null, <br>
*              the tool tip is turned off for this component.<br>
*/<br>
public void setToolTipText(String text) {<br>
/**<br>
* Registers the text to display in a tool tip.   The text <br>
* displays when the cursor lingers over the component.<br>
*<br>
* @param text  the string to display.  If the text is null, <br>
*              the tool tip is turned off for this component.<br>
*/<br>
public void setToolTipText(String text) {<br>