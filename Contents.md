Introduction
-
Every message may contain content elements (implemented as `Content.Element`) that can be used for formatting plain text. For example, the spoiler BB code tag `[spoiler]` is used for embedding text into a expander object to hide it from the initial page load. 

Implemented element types
-
### Base class
Every content element is derived from type `Content.Element` and therefore inherits 3 properties:
* Tag as `string` - The tag that is used for triggering interpretation. `B` for bold text, for example.
* Value as `string` - The text that is between the opening and ending tag.
* Childs as `List<Content.Element>` - Elements wrapped by this element

### Derived classes
* Content.Element.PlainText - Default plain text element
* Content.Element.BoldText - **Bold text**
* Content.Element.ItalicText - _Italic text_
* Content.Element.StruckThrough - Text being struck through

_to be continued_

Element wrapping
-
A content element can have multiple content elements as child elements. Multiple elements may be wrapped. For example, if I want to have bold text embedded in a spoiler, I'd use the `[B]` BB code tag within the `[spoiler]` tag as follows:

    `[spoiler] Plain[B]Bold[/B] Text [/spoiler]`

whereas the phrase _Plain_ is printed without any formatting and the _Bold_ phrase is printed as bold text. The `Content.Element.Spoiler` variable would now have exactly **2** child elements:

* `Content.Element.PlainText` matching _Plain_
* `Content.Element.BoldText` matching _Bold_

that can be accessed using the `Content.Element.Spoiler.Childs` property.

