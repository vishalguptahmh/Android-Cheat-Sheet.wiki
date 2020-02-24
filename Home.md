

## Highlight a or many keyword in TextView
<img src="https://github.com/vishalguptahmh/Android-Cheat-Sheet/blob/master/Images/hightlightword.jpg" width="35%">.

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

## pinch zoom image in android
<img src="https://github.com/vishalguptahmh/Android-Cheat-Sheet/blob/master/Images/imagepinchzoom.gif" width="35%">.


[FileLink](https://github.com/vishalguptahmh/Android-Cheat-Sheet/blob/master/ImageZoomActivity.java)

## Helpfull Libraries

- for size https://github.com/intuit/sdp
