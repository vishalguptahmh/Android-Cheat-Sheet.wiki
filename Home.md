Welcome to the Android-Cheat-Sheet wiki!
***

## Highlight a or many keyword in TextView

![HightLight Keyword in TextView](https://github.com/vishalguptahmh/Android-Cheat-Sheet/blob/master/Images/hightlightword.jpg width="480" height="800")

[FileLink](https://github.com/vishalguptahmh/Android-Cheat-Sheet/blob/master/HighLightWordInTextView.java)

>**HOW TO USE**
```java
String[] hightlightwords={"following"};
  Spanned modifiedString = HighLightWord.getInstance()
                 .boldText()//to bold text
                 .setColor("#292929")//setcolor
                 .highLight("started following you")//highlight string
                 .toValues(hightlightwords)//keyword to hightlight 
                 .build();//to build string
  textView.setText(modifiedString);

```