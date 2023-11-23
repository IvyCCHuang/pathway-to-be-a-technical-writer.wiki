# Table of Contents
1. [](#)

```markdown

```

***

*Notes*: 
- The icon `❎` means the symbol followed is feasible, but ***NOT*** recommended to use it. 
- The icon `❌` means the function is not supported in Markdown. 


# Headers `# `✅ `=======` `-------`❎

Input: 
```markdown

# Header 1

## Header 2

### Header 3

#### Header 4

Header 1❎
======

Header 2❎
------

```

Output: 

# Header 1

## Header 2

### Header 3

#### Header 4

Header 1❎
======

Header 2❎
------


***
# Text Styles

## 1. Bold `**`✅ `__`❎

```markdown
**I will become a technical writing engineer.**
```
**I will become a technical writing engineer.**  

## 2. Italic `*`✅ `_`❎

```markdown

I will become a *technical writing engineer*. 

I will become a _technical writing engineer_. ❎

```
I will become a *technical writing engineer*. 

I will become a _technical writing engineer_. ❎

## 3. Underlined `<u> </u>`

```markdown

<u>I will become a technical writing engineer.</u>  

```

<u>I will become a technical writing engineer.</u>  

## 4. Strikethrough `~`

```markdown

~I will not become a technical writing engineer.~  

```

~I will not become a technical writing engineer.~  

## 5. Colors/Fonts/Size ❌

Changing text colors/fonts/size is not supported in Markdown. Refer to HTML or CSS. 

## 6. Emojis `:`
- [Emojipedia](https://emojipedia.org/)
- [Complete list of GitHub markdown emoji markup](https://gist.github.com/rxaviers/7360908)

```markdown
I will go to have a haircut :haircut: <!-- After typing `:`, GitHub Markdown will automatically show emojis. -->
```
I will go to have a haircut 💇   
I will go to have a haircut :haircut:

***

# Unseen Notes `<!-- -->`

```markdown
<!-- I have typed this sentence, but you cannot see it without this code block! -->
```
<!-- I have typed this sentence, but you cannot see it! -->

_Notes: On this page, I will use `<!-- -->` to mark some reminders or tips within code blocks._
***

# Lists

## 1. Bullted/Unordered List `* ` `- ` `+ `

```markdown
* Topic 1
* Topic 2
  * Topic 2.1<!--: Adding 2 spaces or 4 spaces for indentation is fine. -->
    * Topic 2.1.1<!--: A maximum of 3 hierarchies is recommended; otherwise, the list will look messy. -->
      * ~Topic 2.1.1.1~<!--: The 4th hierarchy is not recommended.-->
  * Topic 2.2
- Topic 3
+ Topic 4
```
* Topic 1
* Topic 2
  * Topic 2.1<!--: Adding 2 spaces or 4 spaces for indentation is fine. -->
    * Topic 2.1.1<!--: A maximum of 3 hierarchies is recommended; otherwise, the list will look messy. -->
      * ~Topic 2.1.1.1~<!--: The 4th hierarchy is not recommended.-->
  * Topic 2.2
- Topic 3
+ Topic 4

***
## 2. Numbered/Ordered List `1. ` `2. `...

```markdown
1. Step 1
2. Step 2
    1. Step 2.1<!--: Adding 4 spaces is necessary for indentation. -->
        1. Step 2.1.1<!--: The number will automatically change to "i/ii/iii..." at the 2nd hierarchy, and to "a/b/c..." at the 3rd. -->
            1. ~Step 2.1.1.1~<!--: The number will remain "a/b/c" since the 3rd hierarchy. -->
            2. ~Step 2.1.1.2~
                1. ~Step 2.1.1.2.1~
                2. ~Step 2.1.1.2.2~
        2. Step 2.1.2
    2. Step 2.2
3. Step 3
```
1. Step 1
2. Step 2
    1. Step 2.1<!--: Adding 4 spaces is necessary for indentation. -->
        1. Step 2.1.1<!--: The number will automatically change to "i/ii/iii..." at the 2nd hierarchy, and to "a/b/c..." at the 3rd. -->
            1. ~Step 2.1.1.1~<!--: The number will remain "a/b/c" since the 3rd hierarchy. -->
            2. ~Step 2.1.1.2~
                1. ~Step 2.1.1.2.1~
                2. ~Step 2.1.1.2.2~
        2. Step 2.1.2
    2. Step 2.2
3. Step 3

***
## 3. Checklist `- [ ] ` `- [x] `

```markdown
- [ ] Unchecked
- [x] Checked
```
- [ ] Unchecked
- [x] Checked

***

# Blockquote `> `

```markdown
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

***

# Code & Code Block `` ` ``

Input: 
```markdown
  `code`
  `` ` ``
```
Output: 
`code`
`` ` ``

***

Input: 
~~~markdown
```markdown
Code Block 1
```
~~~

Output: 
```markdown
Code Block 1
```
***

Input: 
```markdown
~~~markdown
Code Block 2 
~~~
```

Output: It means typing `` ` `` three times produces the same effect as typing `~` thrice.
~~~markdown
Code Block 2
~~~

***

# Keyboard: `<kbd> </kbd>`

```markdown
Copy: <kbd>Ctrl</kbd> + <kbd>C</kbd>  
Paste: <kbd>Ctrl</kbd> + <kbd>V</kbd>  
Select All: <kbd>Ctrl</kbd> + <kbd>A</kbd>
```

Copy: <kbd>Ctrl</kbd> + <kbd>C</kbd>  
Paste: <kbd>Ctrl</kbd> + <kbd>V</kbd>  
Select All: <kbd>Ctrl</kbd> + <kbd>A</kbd>

***

# Collapsible Sections `<details>` `<summary> </summary>` `</details>`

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

```markdown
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

```markdown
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

***
# Table `|` `| --- |`

```markdown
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

***
# Links

## Inline Links `[ ]()`

```markdown
Let's search it on [Google](www.google.com).
```
Let's search it on [Google](www.google.com).

## Reference Links `[ ][ ]`

```markdown
Let's go back to [Google][first-link]

[first-link]: www.google.com
```
Let's go back to [Google][first-link]

[first-link]: www.google.com

***
# Images

## Inline Images `![ ]()`

```markdown
![Doctor Who](https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp)
```
![Doctor Who](https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp)

## Reference Images `![ ][ ]`

```markdown
![Doctor Who][latest-doc]
<!-- This blank line is necessary. -->
[latest-doc]: https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp
```
![Doctor Who][latest-doc]

[latest-doc]: https://ychef.files.bbci.co.uk/1600x900/p0g86b5k.webp

***

# Videos

# Reference

- 毕小朋.了不起的Markdown[M].北京：电子工业出版社，2019.
    - My Murmuring: The reason I use this book is because it is the only book about Markdown at our local library. And it turns out that it is really recommendable for novices, like me.