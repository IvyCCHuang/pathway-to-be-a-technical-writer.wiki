# Table of Contents

***

# Headers: use `# ` before texts
<details>
  <summary>Click to see the effect: </summary>

  # Header 1
  ## Header 2
  ### Header 3
  #### Header 4

</details>

```
# Header 1
## Header 2
### Header 3
#### Header 4
```

# Bold/Italic/Underlined/Strikethrough Text: use `**` `_` `<u> </u>` `~`

```
**bold**  
_italic_  
<u>underline</u>  
~strikethrough~  
<u>**_~bold, italic, and underlined~_**</u>  
```
**bold**  
_italic_  
<u>underline</u>  
~strikethrough~  
<u>**_~bold, italic, and underlined~_**</u>  

# Unseen Notes: use `<!-- -->`

```
<!-- I have typed this sentence, but you cannot see it without this code block! -->
```
<!-- I have typed this sentence, but you cannot see it! -->

# Lists

## 1. Unordered List: use `* ` or `- ` before texts

```
* Topic 1
* Topic 2
  * Topic 2.1
    * Topic 2.1.1
      * ~Topic 2.1.1.1~
  * Topic 2.2
- Topic 3
- Topic 4
```
* Topic 1
* Topic 2
  * Topic 2.1
    * Topic 2.1.1: A maximum of 3 hierarchies is recommended; otherwise, the list will look messy. 
      * ~Topic 2.1.1.1~: The 4th hierarchy is not recommended. 
  * Topic 2.2
* Topic 3

## 2. Numbered List: use `1. `, `2. `...

```
1. Step 1
2. Step 2  <!--Notes: There are 2 spaces at the end, and then click "Enter" to the next line.-->  
  2.1. Step 2.1  
  2.2. Step 2.2
3. Step 3
```
1. Step 1
2. Step 2  
  2.1. Step 2.1  
  2.2. Step 2.2
3. Step 3

## 3. Checklist: `- [ ] ` `- [x] `

```
- [ ] Unchecked
- [x] Checked
```
- [ ] Unchecked
- [x] Checked

# Quote: use `> ` before texts

```
> Stay hungry, stay foolish. —Steve Jobs

> Stay Hungry  <!-- Notes: To quote several lines into one paragraph, add 2 spaces at the end of each sentence. -->
> Stay Foolish
```
> Stay hungry, Stay foolish. —Steve Jobs

> Stay Hungry  
> Stay Foolish


# Code & Code Block

<code>
  `code`
  `` ` ``
  Code Block 1
  ```
</code>

`code`
```
Code Block 1
```
~~~
Code Block 2
~~~

# Keyboard Text: `<kbd> </kbd>`

```
Copy: <kbd>Ctrl</kbd> + <kbd>C</kbd>  
Paste: <kbd>Ctrl</kbd> + <kbd>V</kbd>  
Select All: <kbd>Ctrl</kbd> + <kbd>A</kbd>
```
Copy: <kbd>Ctrl</kbd> + <kbd>C</kbd>  
Paste: <kbd>Ctrl</kbd> + <kbd>V</kbd>  
Select All: <kbd>Ctrl</kbd> + <kbd>A</kbd>

# Toggle List: use `<details>` `<summary> </summary>` `</details>`


<details>
  <summary>Checklist</summary>

  - [ ] Unchecked
  - [x] Checked

</details>

_Notes: Always remember to add a line after `</summary>` and a line before `</details>`. Or Markdown will fail to render in the collapsible section._

# Table of Contents
# Table
# Links
# Pictures
# Videos
# Text Styles