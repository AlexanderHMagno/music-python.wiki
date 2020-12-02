### Context:
Sommer: Music is dear to my heart. I enjoy playing music, composing music, and listening to music. I was initially drawn to this project through trying to describe the harmonic overtone series, mathematically. Upon looking more closely at common musical structures, I began to see how we can use concepts from this class, such set theory and graph theory, to better understand musical keys; to understand what notes go well together and what notes don’t. The idea to look at automating composition is an exploration into how we can translate musical ‘rules’ into an automatic process.

Alex: On one hand, my whole life I have been intrigued with patterns, always looking for those connections that are not visible for most people. On the other hand, music is a key part of my life and I have noticed when I need to do specific activities some rhythms are more helpful than others. For this reason, I would like to explore this connection between music and math, and how, if in any melody there must be at least one pattern that repeats through the whole composition, hence, a pattern could create a melody. In discrete math we have seen that if something happens more than once it is a causality and it can be explained using different techniques.

### Question:
How can we automate composition?

### Scope:
What will we examine:
Mathematically, we will look at modular arithmetic, set theory, graph theory, and combinations.
The goal of the automation will start off with an easy melody. We will create a python program to compose this melody based on simple rules. Once we have successfully accomplished that, we can add in harmonies. Ultimately, our ideal goal would be to have a method for some composition rule that draws from every ‘module’ in discrete structures.


### What we will not examine:
Mathematically...
Musically, our project will focus on composition within the 12 tone equal temperament scale. We will look at these notes in relation to each other, and the keys they compose. In this project we will not explore the nuances of the harmonic overtone series. Neither will we parce apart the distinctions such as A# vs Bb. We aim to start this project off simply, with the capacity to add more later on if it runs successfully.

### Description:
Concepts from course: Modular arithmetic, set theory, combinations. 

A big part of this will be creating very clear explanations that make the musical concepts, as well as the mathematical ones, clear to our audience.

Let us start with the process for constructing a melody. There are 12 major keys and 12 minor keys in equal temperament-- a major and minor scale for each of the 12 tones. Each tone can be thought of as in its own pitch class, or equivalence class (Brown, Hoshino).We can explore the nature of how these keys relate to each other by looking at them as equivalence classes. We will represent all of the tones in a circle:


The highlighted section on the piano shows the notes that we have represented on the circle on the right. When we start at the low C and move right on the piano (to higher notes), we move clockwise around our circle. If we move to the right past the second C on the piano, then we also move clockwise past C on our circle. There are 7 octaves on a piano, so just using piano tones, we can move 7 times around our tone circle. If we number our notes, we can use modular arithmetic to move from octave to octave.

Each key is composed of a combination of whole steps (W) and half steps (H). The formula for a major scale is WWHWWWH. We can look at all these various keys as sets. When we use this formula around our circle, starting with C we get: {C, D, E, F, G, A, B}

If we want to get another key, we simply shift this WWHWWWH pattern so that it starts on that note. For example, if we want to get the key of D# our new set would look like this: {D#, F, G, G#, A#, C, D}



We could generate an algorithm that only plays notes within the key, and searches for the number of different possible single tone combinations. So for example, in the set for the key of C, {C, D, E, F, G, A, B}, we can count how many unique orders the set appears in. We could then transpose a given melody (set combination) into any of the other keys using modular arithmetic. We could add in rules that transpose certain melodic shapes to other keys.

In addition to creating a simple melody, we can also explore some of the math behind tone production and harmony. We can explore the geometric and arithmetic sequences that are formed both by octaves and the harmonic series (Peterson), and let that tell us how we might make rules for harmony creation. We can begin with an exploration of dissonance, and the idea to avoid two notes that are too close together. We can use graph coloring theory to guide our pursuit of harmony, and selecting which notes we will allow to sound together in our program.

Finally, we would like to create a python file (We will use some libraries like numpy, scipy, matplotlib among others to implement this approach) capable of creating a melody based on the conclusions that we could obtain on this investigation. The ideal goal is to create a set of rules that could be read by python and output a composition. 

### References

Brown, Jason, Hoshino, Richard; 2008; “Independents Polynomials of circulants with an application to music” http://tantalus.questu.ca/~rhoshino/papers/gt5

Peterson, Mark; “Mathematical Harmonies” https://amath.colorado.edu/pub/matlab/music/MathMusic.pdf
Nishu Jain, “How to Play Music Using Mathematics in Python”
https://towardsdatascience.com/mathematics-of-music-in-python-b7d838c84f72


