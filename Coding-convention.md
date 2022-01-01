# Coding Conventions

***

## 1.Naming Conventions:
### 1.1 Class and Interface:
Class and interface names are generally noun or noun phrases and begin with a capital 
Letter. Words are written together and the first letter of each word is Capitalized or 
PascalCasing. No word Seperator, like underscore(_) is used.

Example:
Public class ThisIsClassName{<br/>
//Code goes here<br/>
	}<br/>
interface AqueousHabitat { <br/> 
	//Code goes here<br/>
 }<br/>
### 1.2 Method:
Java method names are written in camelCase. A function call yields a value, so a function name 
is generally a noun phrase that describes the value. Words are written together and the first 
letter of each word is capitalized. No word Seperator, like underscore(_) is used.<br/>
Example:<br/>
static void myMethodName() {<br/>
   	// code to be executed<br/>
  }<br/>
The name of a boolean method is written by a verb phrase starting with "is".<br/>
Example:

public boolean isEquilateralTriangle(int b, int c, int d){<br/>
 //code goes here<br/>
 }<br/>

### 1.3 Variables:
Java variable names are written in camelCasing. Variable names generally start with a 
lowercase letter. Words are written together and the first letter of each word is capitalized. No 
word Seperator, like underscore(_) is used.<br/>
Example:<br/>
int thisIsVariable;<br/>
&nbsp; &nbsp; &nbsp; &nbsp;_Local variables:_ A local variable is a variable that is declared in a method body. Its 
declaration should be placed as close to its first use as possible. The scope of a local variable is 
usually short so names of local variables may be short<br/>
&nbsp; &nbsp; &nbsp; &nbsp;_Fields and Static variables:_ The declarations of field and class variables may be far from
their uses - perhaps hundreds of lines away so the names of field and class variables should be 
longer and as mnemonic as possible.<br/>
### 1.4 Constants:
Constant names in the source code will be in all capital and words will be separated by
Underscore(_).<br/>
Example:<br/><br/>
double GRAVITATIONAL_ACCELERATION = 9.8;
### 1.5 Parameter of Methods:<br/>
As The specification of a method will name all parameters and give their meanings so the
parameter names may be short – even one letter long but all will be in lowercase.<br/>
Example:<br/>
public boolean isEquilateralTriangle(int b, int c, int d) {<br/>
 //code goes here<br/>
 }<br/>


### 1.5 Package names:
Package names are all lowercase and consist of nouns.<br/>
Example:<br/>
package anotherpackage;<br/>
### 1.5 Static Field names:
Static field names should start with s .<br/>
Example:<br/>
private static int sVar.<br/>

## 2.Format Conventions:<br/>
### 2.1 Indentation and Braces:<br/>
Substatements of a statement or declaration should be indented. For example, the declarations 
in a class, the body of a method, and the if-part and then-part of a conditional statement 
should be indented. We will use indentation of 4 spaces. We prefer putting an opening curly 
brace "{" at the end of a line, and not on a line by itself, as shown below. The closing brace "}" 
appears on its own line, indented as shown below-<br/>
if(x<y)    {<br/>
x=y;<br/>
y=0;<br/>
}<br/>
else	{<br/>
x=0;<br/>
}<br/>
### 2.2 Using Braces in flow control:<br/>
For if-else statements, for-loops, and while-loops we will always use braces even there is one 
statement to work with.Example:<br/>
if(flag)    validate();   This is a valid code snippet<br/>
 but instead of writing like this we will use <br/>
if(flag)    {<br/>
validate();<br/>
}
### 2.3 Space between keyword and parenthesis:<br/>
There will be a space between a keyword and a paranthesis, to differentiate control statement from method calls.<br/>
Example:<br/>
if (username == null) {<br/>
//code goes here<br/>
 }<br/>
## 3.XML Conventions:<br/>
### 3.1 Layout Files:<br/>
* Layout files should match the name of the Android components that they are intended.<br/>
Example:<br/>
layout file for LoginActivity.class should be named as activity_login.xml.<br/>
* Put the android:id as the first attribute in the XML.<br/>
### 3.2 Layout Resource ID:<br/>
Layout resource id should use this naming convention where possible: <layout name>_<object type>_<object name><br/>
Example:<br/>
profile_imageview_avatar.<br/>
### 3.3 Drawable Files:<br/>
Drawable files should be named as <prefix>_<description>, prefixes used for icons, buttons, and action Bar are ic_, btn_, ab_ respectively.<br/>
Example:<br/>
btn_sign_up.xml, dialog_warning.xml, menu_primary.xml.<br/>
### 3.4 Naming convention for component in xml files:<br/>
All components for X activity must start with the activity name all component should have prefix or short name like btn for Button.<br/>
Example:<br/>
Name for login activity component should be like -

activity_login_btn_login<br/>
activity_login_et_username<br/>
activity_login_et_password<br/>

### Short name for Major Components:<br/>
Button - btn<br/>
EditText - et<br/>
TextView - tv<br/>
ProgressBar - pb<br/>
Checkbox - chk<br/>
RadioButton - rb<br/>
ToggleButton - tb<br/>
Spinner - spn<br/>
Menu - mnu<br/>
ListView - lv<br/>
GalleryView - gv<br/>
LinearLayout -ll<br/>
RelativeLayout - rl<br/>
### 3.5 Naming convention for Object:<br/>
* Prefix with the type of object. For example a TextView which contains a name would be tvName. An EditView with a password would be etPass.<br/>
* If it's not an object type just name it by it's function. For example, if it's a string that holds the ID, name it as **id**, not **stringId**. The IDE will tell you when it's a string or a float or a long.<br/>
* Keep it legible. Use something like **Pass** instead of **Password**.














