# Table of Contents

***

# Headers: `# `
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

# Bold/Italic/Underlined/Strikethrough Text: `**` `_` `<u> </u>` `~`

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

# Unseen Notes: `<!-- -->`

```
<!-- I have typed this sentence, but you cannot see it without this code block! -->
```
<!-- I have typed this sentence, but you cannot see it! -->

# Lists

## 1. Bullted/Unordered List: `* ` `- ` `+ `

```
* Topic 1
* Topic 2
  * Topic 2.1
    * Topic 2.1.1
      * ~Topic 2.1.1.1~
  * Topic 2.2
- Topic 3
+ Topic 4
```
* Topic 1
* Topic 2
  * Topic 2.1
    * Topic 2.1.1: A maximum of 3 hierarchies is recommended; otherwise, the list will look messy. 
      * ~Topic 2.1.1.1~: The 4th hierarchy is not recommended. 
  * Topic 2.2
- Topic 3
+ Topic 4

## 2. Numbered List: `1. `, `2. `...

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

# Quote: `> `

```
> Stay hungry, stay foolish. —Steve Jobs

> Stay Hungry  <!-- Notes: To quote several lines into one paragraph, add 2 spaces at the end of each sentence. -->
> Stay Foolish<!-- Notes: Or add 1 `>` in the next line. -->
>
> —Steve Jobs
```
> Stay hungry, Stay foolish. —Steve Jobs

> Stay Hungry  
> Stay Foolish
>
> —Steve Jobs


# Code & Code Block

Input: 
```
  `code`
```
Output: 
`code`
***

Input: 
~~~
```
Code Block 1
```
~~~
Output: 
```
Code Block 1
```
***

Input: 
```
~~~
Code Block 2 
~~~
```
Output: It means typing"`" three times produces the same effect as typing "~" thrice.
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
  <summary>Daily Checklist</summary>

  - [x] **Get up**
  - [x] _Breakfast_
  - [x] ~Go to work~
  - [ ] <u>Lunch</u>
  - Meeting
  + Go home
  * Dinner
    * Must Do
      1. Clean house
      2. Shower
    * Entertainment
      1. Exercise  
        a. Swimming  
        b. Pilates
      2. Play chess
  - Go to bed

</details>

```
<details>
  <summary>Daily Checklist</summary>

  - [x] **Get up**
  - [x] _Breakfast_
  - [x] ~Go to work~
  - [ ] <u>Lunch</u>
  - Meeting
  + Go home
  * Dinner
    * Must Do
      1. Clean house
      2. Shower
    * Entertainment
      1. Exercise  
        a. Swimming  
        b. Pilates
      2. Play chess
  - Go to bed

</details>
```

_Notes: Always remember to add an blank line after `</summary>` and another one before `</details>`. Otherwise, Markdown will fail to render in the collapsible section:_

<details>
  <summary>Daily Checklist (FAIL TO RENDER)</summary>
  - [x] **Get up**
  - [x] _Breakfast_
  - [x] ~Go to work~
  - [ ] <u>Lunch</u>
  - Meeting
  + Go home
  * Dinner
    * Must Do
      1. Clean house
      2. Shower
    * Entertainment
      1. Exercise  
        a. Swimming  
        b. Pilates
      2. Play chess
  - Go to bed
</details>

```
<details>
  <summary>Daily Checklist (FAIL TO RENDER)</summary>
<!-- Warning: No blank line! -->
  - [x] **Get up**
  - [x] _Breakfast_
  - [x] ~Go to work~
  - [ ] <u>Lunch</u>
  - Meeting
  + Go home
  * Dinner
    * Must Do
      1. Clean house
      2. Shower
    * Entertainment
      1. Exercise  
        a. Swimming  
        b. Pilates
      2. Play chess
  - Go to bed
<!-- Warning: No blank line! -->
</details>
```

# Table of Contents

# Table

```
| Name | Age | Nationality | 
| --- | --- | --- | 
| Susan | 22 | USA | 
| Tony | 21 | UK | 
| Alex | 25 | USA | 
```
| Name | Age | Nationality | 
| --- | --- | --- | 
| Susan | 22 | USA | 
| Tony | 21 | UK | 
| Alex | 25 | USA | 


# Links

## Inline Links

```
Let's search it on [Google](www.google.com).
```
Let's search it on [Google](www.google.com).

## Reference Links

```
Let's go back to [Google][first-link]

[first-link]: www.google.com
```
Let's go back to [Google][first-link]

[first-link]: www.google.com


# Images
## Inline Images

```
![Doctor Who](https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp)
```
![Doctor Who](https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp)

## Reference Images

```
![Doctor Who](latest-doc)

[latest-doc]:https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp
```
![Doctor Who](latest-doc)

[latest-doc]:https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp

## More Modifications

# Videos
# Text Styles