```java
 public static boolean scramble(String str1, String str2) {
      if (str1 == null || str2 == null) return false;
      
      char[] str1Chrs = str1.toCharArray();
      char[] str2Chrs = str2.toCharArray();
      
      int pos2 = 0;
      
      for (; (pos2 < str2Chrs.length); pos2++) {
        // for each character in second string, find the appropirate that character in the 
        // first string then replaced the found character with space character (remove the found character).
        int pos1 = 0;
        for (; pos1 < str1Chrs.length; pos1++) {
          if (str2Chrs[pos2] == str1Chrs[pos1]) {
            str1Chrs[pos1] = ' ';
            break;
          }
        }
        
        // could not found the character in first string, so the second string is not scramble from first string.
        if (pos1 == str1Chrs.length) return false;
      }
      
      // the second string is scramble.
      return (pos2 == str2Chrs.length);
    }
```

K
```java
public static boolean scramble(String str1, String str2) {
    
        if (str1 == null || str2 == null || str1.length() == 0 || str2.length() == 0) {
            return false;
        }

        // loop through str2 to build the map that reflects number of each char inside
        Map<Character, Integer> charMap = new HashMap();
        for (int i=0; i<str2.length(); i++) {
            char c = str2.charAt(i);

            if (!charMap.containsKey(c)) {
                charMap.put(c, 0);
            }

            charMap.put(c, charMap.get(c) + 1);
        }

        // loop through str1 to see if it is affordable to be partially reorganized to str2
        for (int i=0; i<str1.length(); i++) {
            char c = str1.charAt(i);

            if (charMap.containsKey(c)) {
                int remainChar = charMap.get(c) - 1;
                if (remainChar <= 0) {
                    charMap.remove(c);
                }
                else {
                    charMap.put(c, remainChar);
                }
            }
        }
        

        return charMap.isEmpty();   
    }
```

```java
import java.util.*;
import java.util.stream.*;
import java.util.function.*;

public class Scramblies {
    
    public static boolean scramble(String str1, String str2) {
        Map<Character, Long> map1 = buildOccurrenceMap(str1);
        Map<Character, Long> map2 = buildOccurrenceMap(str2);
        for (Character ch : map2.keySet()) {
          Long firstValue = map1.get(ch);
          if (firstValue == null) {
              return false;
          }
          Long secondValue = map2.get(ch);
          if (secondValue > firstValue) {
              return false;
          }
        }
        return true;
    }
    
    public static Map<Character, Long> buildOccurrenceMap(String input) {
        return input.chars().mapToObj(c -> (char) c)
          .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
    }
  
    public static void println(Object obj) {
        System.out.println(obj);
    }
}
```
