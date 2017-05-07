# Welcome to the JYPy wiki!


# Block Elements
To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

If you want to create a line break, end a line with two or more spaces, then hit Return/Enter. 

## header formats
Markdown supports two header formats. 
１．The wiki editor uses the “atx’-style headers. 
２．Simply prefix your header text with the number of #characters to specify heading depth. 
You may end your headers with any number of hashes.
#Header 1):　# Header 1　　
## Header 2(##Header 2)　　
### Header 3(###Header 3) will be progressively smaller headers. 

## blockquotes
Markdown creates blockquotes email-style by prefixing each line with the >. 
This looks best if you decide to hard-wrap text and prefix each line with a > character, but Markdown supports just putting > before your paragraph.

## blockquotes
Markdown supports both ordered and unordered lists. To create an ordered list, simply prefix each line with a number (any number will do — this is why the editor only uses one number.) To create an unordered list, you can prefix each line with *, + or -.

List items can contain multiple paragraphs, however each paragraph must be indented by at least 4 spaces or a tab.

## code blocks
Markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks. To create a code block, indent the entire block by at least 4 spaces or one tab. Markdown will strip the extra indentation you’ve added to the code block.

## Horizontal rules   
Horizontal rules are created by placing three or more hyphens, asterisks or underscores on a line by themselves. Spaces are allowed between the hyphens, asterisks or underscores.

\---  :  
---
\***  :  
***
\___  :  
___




# Span Elements

## links
Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets. For example, if you want your link to display the text “GitHub”, you write [GitHub].

To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses.  
\[GitHub](https://github.com/)  : [GitHub](https://github.com/) Relative paths are allowed in inline links.

To create a reference link, use two sets of square brackets.   
\[\[my internal link|internal-ref]]  : [[my internal link|internal-ref]] will link to the internal reference internal-ref.


## emphasis
Asterisks (*) and underscores (_) are treated as emphasis and are wrapped with an \<em> tag, which usually displays as italics in most browsers. Double asterisks (**) or double underscores (__) are treated as bold using the \<strong> tag. To create italic or bold text, simply wrap your words in single/double asterisks/underscores.  
\*\*My\*\*  :  **My**
\*My\ *     :  *My*

## code (backticks`)
To create inline spans of code, simply wrap the code in backticks.  
\`myFunction\`  : `myFunction` 

## image
Markdown image syntax looks a lot like the syntax for links; it is essentially the same syntax preceded by an exclamation point (!).  
link to an image at https://github.com/unicorn.png with the alternate text My Unicorn,   
\!\[My Unicorn](https://github.com/unicorn.png):  

![My Unicorn](https://github.com/unicorn.png).  




# Miscellaneous  

## Automatic links  
If you want to create a link that displays the actual URL, markdown allows you to quickly wrap the URL in < and >  to do so. For example, the link https://github.com/ is easily produced by writing \<https://github.com/>.

## escaping (backslash)
If you want to use a special Markdown character in your document, you can escape the character with the backslash (\). Markdown will ignore the character directly after a backslash.

