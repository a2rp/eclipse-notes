# Chapter 096 — Edit XML, JSON, Properties, and Configuration Files

Eclipse can edit many text formats through built-in or installed editors. XML editors may validate tags and schemas; JSON editors may highlight syntax and format documents; `.properties` editors help manage key/value configuration. These tools vary by package and plug-ins. Even when only a plain text editor is available, valid syntax and correct encoding still matter.

Configuration files should be readable and should not contain secrets committed to version control. Validate structured data before using it. A parser error often points to a missing quote, comma, closing tag, or incorrect encoding.

## Worked examples

**Example 1 — JSON object:** `{"name":"Mina","active":true}` has a string and Boolean property.

**Example 2 — Properties:** `app.name=Sample` stores a simple key/value pair; escape special characters when required by the format.

**Example 3 — XML:** `<item id="1">Book</item>` needs matching opening and closing tags.

## Exercises with answers

1. Can JSON use single quotes around property names? **Answer:** Standard JSON requires double quotes.
2. What should you do with a syntax error in a config file? **Answer:** Read the parser location and check delimiters, quotes, commas, tags, and encoding.

## Coding challenge — Create a settings file

Write JSON for an application with name `Notes` and `debug` set to false.

**Solution:** `{"name":"Notes","debug":false}`. Save it as `settings.json` and validate it with the available editor/parser. Do not store credentials in this file if it is committed.

A syntax-coloring editor may not validate business meaning; a valid file can still contain an unsupported setting.

## References

- [Eclipse XML editor](https://help.eclipse.org/latest/topic/org.eclipse.wst.xml.ui.doc.user/concepts/cxml_editor.html)
