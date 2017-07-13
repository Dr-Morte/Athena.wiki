**Changes we had to make to the design and why**

Neural Network:

GUI: Overall, the GUI that we were left with at the end of the project is pretty much how I envisioned it from the start. I made some small changes such as instead of having two screens, one for the input and one for the results, I kept the input and results on one screen. I also had to tweak some things to make the input and output work with the other parts of the project my partners were creating.

Back Propagation:
Originally we had thought of implementing the neural network using arrays but this was changed to vectors since they were 
a little easier to work with logically. 
We originally had everything computing once in one for loop but we found it was easier to work on individual errors and deltas 
for debugging purposes and to understand the concept better.





**Difficulties**

Neural Network:

GUI: The biggest difficulty I had to overcome was due to the fact I had no experience with java. I picked up java fairly quickly though due to its similarity to c++ in syntax. After this, the real difficulty came with learning the ins and outs of javafx and familiarizing myself with CSS. After I learned how to properly design with javafx the whole GUI came together fairly quickly. 

Back Propagation:
Since this was a new concept it was difficult to understand the concept behind back propagation and neural networks being that we only had one lecture in class about this concept. 
It was also also quit challenges picking up a new language since I had no experience working with java. 
 


**Solutions**

Neural Network:

GUI: I overcame all of the difficulties in working with a new and unfamiliar language by reading the documentation and trial and error. Oracle actually had surprisingly good documentation for javafx which made everything easier. The biggest solution I had to come up with was to make the toggle buttons switch colors when pressed. I accomplished this using CSS. 

Back Propagation:
To fix this problem, we watched several videos about neural networks and and read some stuff about it online which was helpful in given us a general understanding of what was required. For the back propagation part I reached out to people who had understood the concept to help understand that. 
I then wrote the back propagation algorithm in a language that I was familiar with and met with my partner Rick and I then translated it to Java with the correct syntax so that it works with our project since he was better with the language than I was.


**Lessons Learned**

Neural Network:

GUI: I learned throughout this project many very important lessons. First and foremost I learned how to design a decent looking and functional GUI using javafx. Along with that I learned how to program in java. Other lessons I have learned are how to function with a programming team and some of the principles about neural networks and artificial intelligence.

Back Propagation:
In the processing of findout out how Neural networks work, this introuduced me to Artifical Intelligence and its capabilities in the future with computers being able to learn complex taks making this something I would look into for the future.

**Approach**

Neural Network:

GUI: The approach for the GUI was to be simple, but usable. I accomplished this by looking at oracles javafx documentation and finding a way to make a GUI with several separate sections. I used these different sections to hold different parts such as the input grid, the instructions, the buttons to evaluate and reset, and the results.

Back Propagation:
Inorder, to work with our neural network, instead of taking one big matrix with the weights, we used the we the forward propagation we already had and calculated the errors on each layer and delta individually. We then updated the weights at each layer following the following the calculations provided in the pseudocode. So we didn’t use the forward propagation pseudocode provided in the algorithm.

---

Sources:

-https://docs.oracle.com/javase/tutorial/getStarted/cupojava/netbeans.html

-http://download.java.net/jdk8/jfxdocs/javafx/scene/doc-files/cssref.html

-http://docs.oracle.com/javase/8/javase-clienttechnologies.htm

**Adendum 7/6/2017*
https://www.youtube.com/watch?v=h3l4qz76JhQ This is the link we used to understand what was happening with back propagation and we had to make necessary changes to accomodate the different layers we were. But used the same approach to calculate the errors and deltas at the different layers. 

**Adendum 7/6/2017*
These links are to a video series used to help understand forward propagation, and how neural networks work overall. The logic for our Neural Network was based off of this video series.

- https://www.youtube.com/watch?v=bxe2T-V8XRs
- https://www.youtube.com/watch?v=UJwK6jAStmg
- https://www.youtube.com/watch?v=5u0jaA3qAGk
- https://www.youtube.com/watch?v=GlcnxUlrtek
- https://www.youtube.com/watch?v=pHMzNW8Agq4
- https://www.youtube.com/watch?v=9KM9Td6RVgQ
- https://www.youtube.com/watch?v=S4ZUwgesjS8