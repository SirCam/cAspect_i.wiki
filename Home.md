# **Welcome to the cAspect_i wiki!**


## Getting Started

 **>/**
 **What is the cAspect_i project?**
 
The project is based around the ability to set values to Properties of VB Form Control Object through Text, or a String. And being able to do this simply, without a lot of commands and work from the actual user. All the work to be done by the cAspect_i files.
Now, of course, you will need some know-how to be able to use, and execute correctly, the commands and have them do what you intended them to. And to help with that, please check the References Page before using to save you the hassle.


 **>/**
 **What are the intended & potential uses of cAspect_i?**

The project was intended to create a sure-fire way to be able to execute code from a String of text. Now, this executing is the assigning of values to Properties of Form Controls, at least the first intended use of this was. But now, rather than just that, the implementation of 'IF Then' statements are being added, giving a great range of possibilities of future uses! Potential, and working uses, of cAspect_i are creating and then setting / assigning 'themes' to Controls, Forms, Ect.


 **>/**
 **How does all of this work?**

The project is successful, in it's executing, through the CallByName function. 

        CallByName(Form1, "x", CallType.Set, {1}) 'sets variable 'x' in Form1 to 1

In which, if you're not already familiar with this function, you are able to reference a class and then specify a string with which it will interpret at a 'Set', 'Get', or 'Method' (second parameter you must set). If 'set' then it will use the string to set a variable defined in the class that was referenced, if 'get' then it will retrieve the value of a variable in the class. If 'Method' then it find and executes that method with the specified parameters (third parameter, as an array of objects).
Each of the files contains vital functions to be able to carryout the tasks it does.
- Attributes_i      
(Contains the base methods for cAspect_i) 
    * SetBase       
(Sets the 'base' form to find the Form Control)                  
     `SetBase(Form1)`

    * SetObj        
(Sets the 'obj' that is going to be used)                 
     `SetObj(Button1)`

    * Push          
('Pushes' a property and value through and applies it to the Obj)                  
     `Push("Text_ByString",{"Text"})`

    * Pull          
('Pulls' lines of text from a textfile and then 'Pushes' each String)                  
     `Pull("C:\file.txt")`


The base file, using the Push() method, will reference the oBase_i file that contains each property for each type. It will determine if you are assigning the Method (property) type or String. If it is of String Type, then it will reference the conversion base, vBase_i, and the specified function will return the converted object and the the property will be set to the given value.
Simple enough.
