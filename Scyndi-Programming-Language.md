Scyndi is an advancement to Lua, but different on many crucial fronts.
Now a more dedicated Scyndi manual is not for this repo, but  a few things could be noted.

# Variables
Must be declared. Scyndi was made for large projects and you do NOT want typos to ruin your project.

~~~BlitzMax
Int a = 1
String s = "Hello World"
Var v = "Anything"
PLua p=100
~~~
Var = variant, could be any type, and PLua is "Pure Lua". Normally Scyndi uses its own variable system, but with PLua it won't and translate into pure Lua. This can be faster, but lacks safety.

# Functions
~~~BlitzMax
Int DoubleMe(Int v)
    Return v*2
End

Void Hello()
   Print("Hello world!")
End
~~~

# Class
Well just an example
~~~Pascal
Class MyClass
    // Fields
    Int A
    String B

    // Method
    Void Show()
       PrintF("%s -> %d\n",B,A)
    End

    Constructor(Int _A,String _B)
       A,B=_A,_B
    End

    Destructor
      Print("Byebye")
    End
End

Void Test()
    Var I=New MyClass(1975,"Jeroen P. Broks")
    I.Show()
End
~~~


# Groups
No real example needed. A group is a class with only static members

# QuickMeta
A nifty system for simple metatables
~~~Pascal
QuickMeta MyQM
    Index
      PrintF("Hi! Key: %s",key)
      Return 1
    End

    NewIndex
      PrintF("I got %x from you for key %s!\n",value,key)
    End
End
~~~


# The #use clause
Meant for importing modules. Directory "Libs/SCI" is reserved for modules activating internal SCI APIs. 

~~~Pascal
#use "Libs/SCI/Sys"
Void Test()
   CSay("Test!") // Function from Sys. Puts "Test" on console but only during debugging.
End
~~~


# MainFlow callback
Required for general  flow in SCI projects, however there are some tricks to go outside that when needed, but only recommendable  when you know what you are doing.
~~~BlitzMax
Script
#use "Libs/SCI/Graphics"
Var I=LoadImage("Welcome.png","Welcome")

// 'Global' is required or this will NOT work!
Global Void MainFlow()
     I.Draw(0,0)
End
~~~

