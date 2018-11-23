Welcome to the xqdoc wiki!

# History
Since the summer of 2002, Darin McBeath has been developing applications in XQuery. As these XQuery applications became more complex, it became obvious that a seamless tool was needed to assist with documenting his ever growing and complex XQuery library modules and main modules. Furthermore, as more developers within the Elsevier organization began to experiment with XQuery, he was receiving recurring requests for example XQuery code and supporting explanation. Lastly, as he began to assist developers with their XQuery applications, he quickly realized the importance of a cross referencing tool for XQuery library and main modules to expedite his understanding of an XQuery application.

To fill these needs, he developed xqDoc.

In 2018, Loren Cahlander took over the maintenance of xqDoc and brought it up to date with the changes to the XQuery language and the parser technology (Upgrading from Antlr 2 to Antlr 4).

# Mission
The goal of xqDoc is to provide a simple vendor neutral solution for documenting XQuery library and main modules, as well as tools to generate a user friendly presentation of this documentation and cross referencing information. This is being accomplished through 4 specific components:

1. xqDoc proposes a new commenting convention that extends the currently defined XQuery comment style. This convention is modelled after Java's Javadoc commenting style, and provides a simple, uniform way to document XQuery source code.
2. xqDoc defines a standard xqDoc XML schema. This schema provides a neutral format for storing information for user-defined XQuery modules as well as 3rd party proprietary functions that may be implemented in other programming languages.
3. xqDoc provides a vendor neutral Java based conversion package that parses an XQuery library or main module and generates an xqDoc XML document modelled after the xqDoc XML schema. Support for specific XML database platforms and XQuery processors is provided by writing vendor specific drivers to store the generated xqDoc XML into the vendor's database or filesystem.
4. xqDoc provides a vendor neutral presentation component, consisting of XQuery main modules and a library module, that can process the xqDoc XML document(s) stored in a XML database or filesystem and generate an extensively hyperlinked XHTML navigation interface.
 