_Your task is to program a generator that creates many instances of a thing (you could use your self portrait as a starting point, or the drawing exercise from class or think of something totally new). Each instance should be unique, but produced by the same code. Your generator might produce floorplans, teacups, faces, bodies, a letter of the alphabet etc etc. Spend time considering properties and constraints that you want to program into your system following these steps._

![image](https://github.com/user-attachments/assets/9d6c0aa7-9e31-41fb-b01d-92bea50d6ad2)
![image](https://github.com/user-attachments/assets/7b536762-7592-4027-8109-c46badc257fa)



After going down a long rabbit hole on L-systems (the way in which one can recursively draw realistic plants using a procedure) and realizing it was too difficult at this stage, I started by wondering how I can generate something that is useful to me. I reflected on my art practice and realized that the majority of what I do is mess around on an iPad making aesthetic edits to whatever I want to build until it looks nice enough to justify building. This is something I could procedure-alize with code, so I decided to make a laser-cut+painted earring generator.  

![generated earring grid](https://github.com/user-attachments/assets/18e4e03e-b89f-406b-9131-e82727440d42)

I started with wanting a whole host of unpredictability, from shape (circle vs rectangle) to color, to line properties (straight line vs wavy line). This ended up being too much variability to pack into my very first generator, so instead I was forced to constrain things more and more as I went along. I did a lot more geometry than I was expecting to have to, in order to manage the control of the system, to keep the lines inside the bounds I wanted them to be in, etc. Managing unpredictability within these bounds was much easier - I used geometry to define the area I wanted the lines and colors to be, and then let randomness decide the Y points on each side of the line, to give it a defined width but a variable angle. The color was also completely random.

The biggest issue I ran into was coloring the geometric forms. I generated the lines before coloring anything in, and realized I cannot go back and press something akin to "fill" as I can in Illustrator programs. This led to me having to save the verticies of each shape as I made it, and later go back and color it all in piece-meal. 