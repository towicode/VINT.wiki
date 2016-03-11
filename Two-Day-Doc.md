# Defining Characters
In VNT characters are defined in `core/src/text/name.java`
These characters are hard-compiled to the game upon run-time.

The names can/should be a shortened version of the characters full name for easy typing and easy reading.
for example: Mason -> mas

At the bottom of the file is a function called full, this function represents the full name displayed on the textbox when the character is speaking.

An example Name.java file might look like this


```
package text;

public enum Name {

    MAS,
    JAD;


    public String full(){
        switch (this){
            case MAS:
                return "Mason";
            case JAD:
                return "Jade";
        }

        return "MissingNo";

    }
}
```


# A Simple Game

    "I consider my options"
    mas "Yes...Yes I will"
    jad "Good"

This is an example of a very simple script written for Vint Novel. It's a conversation between two characters and also features the 'narrator'. The Narrator is the default voice of the novel, it doesn't have any name associated with it. 


# Adding Images

    # b for background
    b(show,forest)
    # c for character
    c(jad,jade_spring,show)
    

There are two important parts above. On line 2 we both load and show the forest background. This replaces any previous background image. On line 4 we show associate the sprite "jade_spring" with the character jade and then show it. This will replace any character previously associated with jade.


# Transitions

    b(forest)
    a(forest,dissolve)
    c(jad,jade_spring,disolve)

The lines above explain transitions. By default, any loading command (b,c,x, etc...) only loads the image into memory and doesn't actually draw the image. The animation or a keyword function is important for animating existing drawable objects. 

line 1 loads the forest background into memory
line 2 applies the dissolve animation to the forest background, since the background is currently not visible this will apply the 'dissolve in' animation'
line 3 shows a short hand way of applying an animation to a new character or sprite.


# Positions

By default images are show centered horizontally, and their bottom edge touching the bottom of the screen.
This can be modified to show character movement or simply to place characters at a certain position.
positions can be altered by either the (a) function or the (c) function for characters.

Here are a few examples of valid transitions


    c(jad,jade_spring,fade,right)
    jad "Hi, I've just faded in the right side of the screen
    a(jad,move,left)
    jad "Woah, I was just moved to the left side of the screen"
    c(jad,right)
    jad "No animation was applied to me, but I still popped into the right side of the screen"


Positions are left, right, center. More customization to come later.


# Music and Sound