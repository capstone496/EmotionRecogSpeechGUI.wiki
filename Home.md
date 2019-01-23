Welcome to the EmotionRecogSpeechGUI wiki!

TL;DR: If you run into mystical gradle build errors, updating Android Studio alone would solve them most of the times.

Some rants about Android Studio:

From update to update, Android Studio usually slips in some bugs regarding JDK version, the setting of environment variables, etc etc. And most of the times plug-ins are not backward compatible. When you try to gradle build right off the bat, all sorts of mystical errors could pop up. Below is a wonderful example: 
```
Catherines-MBP:EmotionRecogSpeechGUI catherinehuang$ gradle tasks

FAILURE: Build failed with an exception.

* Where:
Build file '/Users/catherinehuang/Desktop/CS/ece496/EmotionRecogSpeechGUI/app/build.gradle' line: 1

* What went wrong:
A problem occurred evaluating project ':app'.
> Uninitialized object exists on backward branch 70
  Exception Details:
    Location:
      com/android/build/gradle/internal/scope/BuildArtifactsHolder.newArtifact(Lcom/android/build/api/artifact/BuildableArtifact;)Lcom/android/build/gradle/internal/scope/BuildArtifactsHolder$BuildableArtifactData; @119: goto
    Reason:
      Error exists in the bytecode
    Bytecode:
      0x0000000: bb02 0559 2bb9 0208 0100 c000 b82b b902
      0x0000010: 0c01 0001 b902 1202 0059 1302 14b8 0051
      0x0000020: c001 734d 3a0d 3a0c 3a0b 2c4e bb01 a659
      0x0000030: 2c10 0ab8 0177 b701 a7c0 00b8 3a04 2db9
      0x0000040: 018e 0100 3a05 1905 b901 9401 0099 002d
      0x0000050: 1905 b901 9801 003a 0619 0419 06c0 00f1
      0x0000060: 3a07 3a0e 1907 b902 1501 003a 0f19 0e19
      0x0000070: 0fb9 01ad 0200 57a7 ffcf 1904 c001 af3a
      0x0000080: 0e19 0b19 0c19 0d19 0eb7 0218 b0       
    Stackmap Table:
      full_frame(@70,{Object[#2],Object[#83],Object[#371],Object[#371],Object[#184],Object[#400],Top,Top,Top,Top,Top,Uninitialized[#0],Uninitialized[#0],Object[#184]},{})
      same_frame(@122)
```

Don't even try to understand the mechanism of this error. But how do we solve it? UPDATE THE BLEEPING ANDROID STUDIO TO THE NEWEST VERSION AND 99.9% OF TIMES THESE KINDS OF ERROR WILL DISAPPEAR. 10 minutes of effort saves the world. 