This wiki will contain explanations and commentary of various parts of this assignment. It has been broken up into pages relating to different parts of the code base.

# Debrief
This assignment was really fun, I enjoyed being able to apply my knowledge and skills I have acquired from my career and from my various personal projects, while learning some new ones like using Jest for testing and Figma for UI/UX designing. 

Overall the assignment was not too difficult, I have had a lot of experience in designing front-end and back-end code and could switch between both easily. Having this understanding of both aspects of the application allowed me to separate certain tasks to be handled by the most appropriate end. For example, the sorting and pagination could have been handled from the front-end; because the UI library provided this functionality to its table items but only if they are in memory. However, due to the size of the dataset, it would be unreasonable to store that completely in the browser. So I used query parameters to sort and paginate the data through Mongoose's `skip()`, `limit()`, `sort()`, which are functions designed to handle this exact problem. This helped me to create effective and efficient solutions to the requirements of the assignment.

More explanation of my decisions and challenges I faced are described further in the wiki.