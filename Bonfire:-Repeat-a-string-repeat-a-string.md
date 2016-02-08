# Bonfire Instruction
Repeat a given string (first argument) num times (second argument). Return an empty string if num is a negative number.

## Helpful Link(s)
[Global String Object on Mozilla Development Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
[String.prototype.repeat() on Mozilla Development Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)

## Initial Code
    function repeat(str, num) {
      // repeat after me
      return str;
    }

    repeat('abc', 3);

## Bonfire Requirements  
    repeat("*", 3) should return "***".  
    repeat("abc", 3) should return "abcabcabc".  
    repeat("abc", 4) should return "abcabcabcabc".  
    repeat("abc", 1) should return "abc".  
    repeat("*", 8) should return "********".  
    repeat("abc", -2) should return "".

## Bonfire Breakdown
This bonfire can be completed a number of different ways. The goal of FCC's Bonfires are for the user to start approaching projects like a coder would. The idea is to THINK like a coder and WRITE your own code. I urge you to try and understand a few different solutions, so that you can learn as much as possible.
### Objective One:
Return an empty string if our num function is less than zero.
### Objective Two:
In addition, return our str if our num function is greater than zero.
### Objective Three:
Return our str by the num in the inital string.

# My Bonfire Code
    function repeat(str, num) {
      if (num < 0) {
        return "";
      } else if (num > 0) {
        return str.repeat(num);
      }
    }

    repeat("abc", 3);
    repeat("*", 3);
    repeat("abc", 4);
    repeat("abc", 1);
    repeat("*", 8);
    repeat("abc", -2);

## My Code Explained
For this Bonfire, you could satisfy the solution using a few methods. Some of those include if & or statements, while statements, joining as an array, creating variables, and etc.

I decided to use if & else statements with the repeat() method. As described by Mozilla Development Network, repeat()
> constructs and returns a new string which contains the specified number of copies of the string on which it was called, concatenated together.

I believe this method is the most simple to understand and write.

## Let's dive into an explanation of the code top-to-bottom.
* Our first line will be the function that was provided.  
* We will start with out first if statement. Line 2 specifies a statement that will only include any num that is less than zero. Line 3 will return any num that is <0 with an empty string (" "), satisfying the last requirement of the Bonfire.  
* Now we must also specify what to do with the strings with num greater than zero. In Line 4, we create a statement for this. Line 5 will return our initial str, repeated by the num >0.  
* I like to include all of the strings at the end of my code, as this gives me a visual of what I need to satisfy with my code. Note that even without the last six lines, your code will start work in FCC because each string is stored in the background.

# Author Info
* Thank you for taking a look at this Wiki entry.  
* If it has helped you in any way, please "star" my repository or drop a line. We are all learning together, and by sharing our knowledge and resources we can pave the way for those after us.  
* If you find any errors or bugs, feel free to reach out so we can fix it together.
Find me on Free Code Camp at [http://www.freecodecamp.com/kieferl](http://www.freecodecamp.com/kieferl)  
Find me on LinkedIn at [https://www.linkedin.com/in/kieferlobb](https://www.linkedin.com/in/kieferlobb)